> Traducido de [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02) (`docs/guide/deploy.md`).

# Desplegar un servicio

`telvax build --serve` crea un único binario con el programa y el servidor, y `--dockerfile` escribe la imagen para
él. Esta página lleva esa imagen a los lugares donde suelen ejecutarse los servicios: Docker y Compose, AWS Lambda,
Google Cloud Run y Kubernetes. Los comandos de cada plataforma son suyos; lo que Telvax les ofrece es el mismo en
todas partes.

## Lo que el servicio ofrece a una plataforma

| Lo que pide una plataforma | Lo que tiene un servicio Telvax |
|---|---|
| Un puerto desde el entorno | Escucha en `0.0.0.0` y en `PORT` cuando está definida (`--port` gana). |
| Una comprobación de salud | `GET /healthz` responde `200`, y `503` una vez que se ha pedido al servidor que se detenga. `/service --healthcheck` la consulta y sale con 0 o 1, para un contenedor sin `curl`. |
| Detenerse limpiamente | Ante `SIGTERM` deja de aceptar conexiones, espera a las peticiones y tareas en segundo plano en curso (`TELVAX_SHUTDOWN_WAIT` segundos, 30 por defecto) y luego sale. |
| Configuración desde el entorno | `env("NAME", "default")` en el bloque `serve:`, variables `TELVAX_*` para las opciones del servidor y `std.env` en el programa. |
| Logs que una plataforma puede leer | `TELVAX_LOG_FORMAT=json`: una línea JSON por petición en la salida de error estándar, con los ids de petición y de traza. |
| Métricas y trazas | `TELVAX_METRICS=1` sirve métricas Prometheus en `/metrics`; `OTEL_EXPORTER_OTLP_ENDPOINT` envía spans por OTLP. |
| Una imagen pequeña | Una imagen distroless, ejecutada como el usuario `nonroot` (65532), no como root. |

La imagen que escribe `telvax build --serve app.tvx -o app --dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1
ARG TELVAX_IMAGE=ghcr.io/telvax/telvax:latest
FROM ${TELVAX_IMAGE} AS builder
WORKDIR /app
COPY . .
RUN mkdir -p /out && telvax build --serve app.tvx -o /out/service

# The tests, for CI: `docker build --target test .`. A plain `docker build` skips this stage.
FROM builder AS test
RUN telvax test .

FROM gcr.io/distroless/base-nossl-debian12:nonroot
# Without OpenSSL, which the binary does not use (the libssl3 of cc-debian12 keeps CVEs that scanners flag); only
# libgcc_s comes from the build.
COPY --from=builder /lib/*-linux-gnu/libgcc_s.so.1 /usr/lib/
# The version of the build (`--build-arg APP_VERSION=1.4.2`), for the program to read with `std.env`.
ARG APP_VERSION=0.0.0-dev
ENV APP_VERSION=${APP_VERSION}
COPY --from=builder /out/service /service
ENV PORT=8080
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=4s --start-period=10s CMD ["/service", "--healthcheck"]
# `nonroot` as a number, so Kubernetes can check `runAsNonRoot` (it refuses a user given by name).
USER 65532:65532
ENTRYPOINT ["/service"]
```

En CI, `docker build --target test .` ejecuta los tests del programa (`telvax test .`, todos los `*_test.tvx` y
`test_*.tvx`) en la imagen de construcción; un `docker build` normal omite esa etapa.
`--build-arg APP_VERSION=<versión>` pone la versión de la compilación en el entorno del servicio, para que su propio
endpoint de salud pueda responderla (`std.env.get("APP_VERSION")`); `/healthz` en sí solo responde el estado del
servidor.

Fija la versión de la imagen de construcción (`--build-arg TELVAX_IMAGE=ghcr.io/telvax/telvax:<versión>`) para que una
reconstrucción no cambie el compilador. Los pasos de abajo parten de esta imagen.

## Docker y Compose

```sh
docker build -t my-service .
docker run --rm -p 8080:8080 -e TELVAX_LOG_FORMAT=json my-service
```

`docker ps` muestra el servicio como `healthy` cuando `/healthz` responde, y `docker stop` envía `SIGTERM`: las
peticiones en curso terminan antes de que salga. Docker espera 10 segundos antes de matar un contenedor, así que
mantén `TELVAX_SHUTDOWN_WAIT` por debajo de ese tiempo, o da más tiempo a `docker stop --time`.

Con Compose, la comprobación de salud de la imagen permite que otro servicio espere a este:

```yaml
services:
  api:
    build: .
    ports: ["8080:8080"]
    environment:
      TELVAX_LOG_FORMAT: json
      TELVAX_SHUTDOWN_WAIT: "8"
      DATABASE_URL: postgres://app:app@db:5432/app
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:17
    environment: { POSTGRES_USER: app, POSTGRES_PASSWORD: app, POSTGRES_DB: app }
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "app"]
      interval: 5s
```

## AWS Lambda

Lambda ejecuta imágenes de contenedor, pero llama a una función mediante su propia API, no por HTTP. El
[AWS Lambda Web Adapter](https://github.com/awslabs/aws-lambda-web-adapter), una extensión publicada por AWS, convierte
esas llamadas en peticiones HTTP al servidor de la imagen, así que el mismo servicio corre allí sin cambios. Añade el
adaptador a la imagen y dile dónde escucha el servicio y cómo saber que está listo:

```dockerfile
FROM gcr.io/distroless/base-nossl-debian12:nonroot
# Without OpenSSL, which the binary does not use (the libssl3 of cc-debian12 keeps CVEs that scanners flag); only
# libgcc_s comes from the build.
COPY --from=builder /lib/*-linux-gnu/libgcc_s.so.1 /usr/lib/
COPY --from=public.ecr.aws/awsguru/aws-lambda-adapter:0.8.4 /lambda-adapter /opt/extensions/lambda-adapter
COPY --from=builder /out/service /service
ENV PORT=8080 AWS_LWA_PORT=8080 AWS_LWA_READINESS_CHECK_PATH=/healthz
ENTRYPOINT ["/service"]
```

(La etapa `builder` es la de arriba; fija el adaptador a una release actual.) Sube la imagen a ECR y crea la función a
partir de ella:

```sh
aws ecr create-repository --repository-name my-service
docker build -t <account>.dkr.ecr.<region>.amazonaws.com/my-service:1 .
docker push <account>.dkr.ecr.<region>.amazonaws.com/my-service:1
aws lambda create-function --function-name my-service --package-type Image \
  --code ImageUri=<account>.dkr.ecr.<region>.amazonaws.com/my-service:1 --role <execution role ARN>
```

Después una URL de función, API Gateway o un Application Load Balancer envían las peticiones a los endpoints tal cual.
Un evento que no es HTTP (una programación de EventBridge, un mensaje de SQS) lo publica el adaptador en `/events`
como JSON, así que un job iniciado por una programación es un endpoint:

```telvax
type Run:
    year: Int

@endpoint(POST, "/events")
fn scheduled(run: Run) -> Result[Text, Text]:
    Ok(f"loaded {run.year}")
```

La programación envía `{"year": 2023}` como entrada. Lambda congela el proceso entre llamadas, así que el estado
guardado en memoria dura solo lo que dure la instancia, y `on_start` se ejecuta en cada arranque en frío. Los logs van
a CloudWatch con `TELVAX_LOG_FORMAT=json`.

## Google Cloud Run

Cloud Run construye la imagen desde el directorio y fija `PORT` por sí mismo:

```sh
gcloud run deploy my-service --source . --region <region> \
  --set-env-vars TELVAX_LOG_FORMAT=json,TELVAX_SHUTDOWN_WAIT=8
```

Envía `SIGTERM` antes de detener una instancia y la mata 10 segundos después, así que mantén
`TELVAX_SHUTDOWN_WAIT` por debajo de 10. Cloud Run lee las líneas JSON de la salida de error estándar como logs
estructurados. Para comprobar el arranque, apunta su sonda de arranque a `/healthz` (en el YAML del servicio,
`startupProbe: httpGet: path: /healthz`). Los secretos de Secret Manager llegan como variables
(`--set-secrets DATABASE_URL=db-url:latest`), que leen `env("DATABASE_URL")` en el bloque `serve:` o `std.env` en el
programa.

## Kubernetes

Las sondas y el tiempo de detención son lo que Kubernetes necesita para desplegar sin perder peticiones:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-service
spec:
  replicas: 2
  selector:
    matchLabels: { app: my-service }
  template:
    metadata:
      labels: { app: my-service }
    spec:
      terminationGracePeriodSeconds: 40
      securityContext: { runAsNonRoot: true }
      containers:
        - name: api
          image: registry.example.com/my-service:1
          ports: [{ containerPort: 8080 }]
          env:
            - { name: TELVAX_LOG_FORMAT, value: json }
            - { name: TELVAX_METRICS, value: "1" }
            - { name: TELVAX_SHUTDOWN_WAIT, value: "30" }
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: my-service, key: database-url } }
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 10
            failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector: { app: my-service }
  ports: [{ port: 80, targetPort: 8080 }]
```

Cuando se detiene un pod, `/healthz` responde `503`, así que la sonda de preparación lo saca del servicio mientras
termina lo que estaba haciendo. `terminationGracePeriodSeconds` debe ser mayor que `TELVAX_SHUTDOWN_WAIT`, o el pod se
mata antes de terminar. Con `TELVAX_METRICS=1`, un Prometheus que haga scrape de los pods lee `/metrics` en el mismo
puerto. El límite de peticiones de `--rate-limit` cuenta por proceso, así que con dos réplicas un cliente puede llegar
al doble del límite; pon el límite en el ingress cuando tenga que ser exacto.

## Un job, no un servicio

Un programa que se ejecuta y sale (una carga por lotes, un informe) se construye en cambio con
`telvax build --bundle app.tvx -o app --dockerfile`: la imagen ejecuta `main` con los argumentos dados a
`docker run`, y sale con estado 1 cuando `main` retorna un `Err`. Eso es lo que ejecutan un `CronJob` de Kubernetes,
un job de Cloud Run (`gcloud run jobs deploy`) o una tarea programada de ECS. En Lambda, un job es el endpoint
`/events` de arriba.
