> Traducido de [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02) (`docs/guide/compatibility.md`).

# Lo que promete 1.0

[La estabilidad de la sintaxis](stability.md) promete el lenguaje: un programa de la edición 2026 es aceptado por todo
Telvax posterior. Esta página es el resto de lo que significa «1.0»: qué sigue funcionando en una release 1.x, qué es
experimental y qué no se promete en absoluto. Cada promesa de aquí tiene un test detrás; lo que no lo tiene se lista
como no prometido.

## Estable en 1.x

| Área | Lo que se conserva | Lo que puede cambiar |
|---|---|---|
| El lenguaje | La sintaxis de las ediciones que lee el compilador, como dice [estabilidad](stability.md). | Los mensajes de error y los avisos del lint. |
| La biblioteca estándar | Toda función y método conserva su nombre, sus parámetros y lo que hace. Pueden llegar funciones, métodos y sobrecargas nuevas. | Quitar o cambiar uno necesita una nueva edición. El texto de la referencia. |
| La línea de comandos | Los comandos de `telvax` y `tvpm`, sus opciones y su estado de salida (en la [referencia de la línea de comandos](../reference/cli.md)): 0 hecho, 1 falló, 2 llamado mal. | Comandos y opciones nuevos. El texto dirigido a personas (mensajes, `--help`, tablas, progreso). |
| `telvax check --json` | Un array de registros con `file`, `line`, `column`, `end_line`, `end_column`, `severity` y `message`, y `notes`. | Pueden añadirse campos nuevos; quien lee ignora los que no conoce. |
| Las líneas de log de `serve` (`--log-format json`) | Un objeto JSON por línea con `ts`, `level`, `request_id`, `method`, `path`, `status`, `duration_ms` y `trace_id`. | Campos nuevos; el orden de los campos. |
| Lo que responde un servicio | `/healthz` (`200`, y `503` mientras se detiene), `/metrics` en formato Prometheus, las cabeceras de petición y de traza (`x-request-id`, `traceparent`) y el significado de las opciones de `serve` y de sus variables. | Los nombres de las métricas pueden ganar etiquetas. `/docs` es para personas. |
| Archivos del proyecto | `telvax.toml` y `telvax.lock`, y la estructura de un registro (`index/<nombre>.json`, `.nvpkg`). Quien lee ignora los campos que no conoce, así que un archivo más reciente sigue cargando. | Campos nuevos. |
| Archivos de modelos | Los archivos `std.model` de versión de formato 1 cargan en toda versión 1.x. Una versión más nueva se rechaza con un mensaje, nunca se lee mal. | Versiones de formato nuevas, que las releases antiguas rechazan. |
| Protocolos de editores | `telvax lsp` sigue el Language Server Protocol y `telvax dap` el Debug Adapter Protocol. | Qué características opcionales de los protocolos se ofrecen. |

Una forma que vaya a desaparecer se declara primero obsoleta: `telvax check` avisa de ella diciendo qué escribir en su
lugar, durante al menos una release minor, y solo se elimina con una nueva edición (véase «Formas obsoletas» en
[estabilidad](stability.md)).

## Plataformas

| Nivel | Plataformas | Qué significa |
|---|---|---|
| 1 | Linux x86_64 y arm64, macOS arm64 | Compiladas y probadas en cada cambio, binarios en cada release, y la release los comprueba tras publicarse. Un fallo ahí bloquea la release. |
| 2 | macOS x86_64 | Binarios en cada release, compilados en un Mac arm64 y comprobados bajo Rosetta. No probados en un Mac Intel. |
| Experimental | Windows x86_64 | Compilada y probada en CI; la release añade sus binarios si se compilan, sin esperar por ellos. No se ha probado en una máquina Windows física. |

El backend nativo no está disponible en Windows.

## Experimental

Esto funciona y está probado, pero una release 1.x puede cambiarlo o eliminarlo, y se nombra como experimental donde
se documenta:

* **El backend nativo** (`telvax build` con `--emit exe`, `obj`, `llvm-ir`, `mlir`): compila un subconjunto del
  lenguaje (números, tensores `f32` y `f64`, bucles, f-strings), necesita una compilación con LLVM que los binarios
  publicados no traen, y no libera las cadenas ni los vectores que asigna. El intérprete ejecuta todos los programas.
* **Aceleradores**: `--device gpu` corre en hardware real sobre Metal; `--emit ptx` y `--emit stablehlo` producen
  salida que nunca se ha ejecutado en una GPU NVIDIA ni en una TPU. `--quantize` forma parte de esto.
* **La edición preview** `2027-preview` (véase «La edición preview» en [estabilidad](stability.md)).
* **El módulo de Python** y la compilación con Arrow Flight.

## No prometido

* **Velocidad.** El intérprete recorre el árbol: es suficientemente rápido para servir y para unir un pipeline, no
  para bucles numéricos pesados, que deben ir en las operaciones nativas de `std` (tensores, matrices dispersas,
  tablas). Una release puede ser más lenta en algún programa; una ralentización grande es un bug.
* **Salida para personas**: mensajes, ayuda, `telvax doc`, `telvax profile` y sus archivos, `telvax schema`,
  `/openapi.json` más allá de lo que declara el programa, y el formato de código que el formateador rechazaba antes.
* **Los internos**: los crates del workspace como bibliotecas Rust, el HIR y los archivos bajo `target/`.

## Compilar desde el código fuente

Telvax se compila con una versión nightly de Rust indicada en `rust-toolchain.toml`. Una release 1.x nombra la
nightly con la que se compiló, y compilar esa release necesita esa; una nightly más nueva puede funcionar. Una
toolchain estable no es una promesa de 1.0.

## Lanzamientos

1.0.0 y las releases posteriores se publican como releases, no como pre-releases. Una pre-release es una versión con
sufijo (`1.1.0-rc.1`), para probar antes de la release que nombra; tiene binarios y una imagen, pero no extensión de
VS Code, porque Marketplace no admite sufijos. Los cambios de cada release están en [novedades](../../CHANGELOG.md),
con una nota de **cambio** para todo lo que un programa o un script pueda notar.
