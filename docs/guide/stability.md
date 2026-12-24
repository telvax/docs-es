> Traducido de [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02) (`docs/guide/stability.md`).

## Ramas y lanzamientos

Telvax usa tres ramas de larga duración, con una barrera de CI progresivamente más exigente para que el trabajo
cotidiano sea rápido:

| Rama | Barrera | Propósito |
|---|---|---|
| `develop` | formato + `cargo check` (unos minutos) | trabajo diario; fusiona aquí PR pequeños |
| `pre-release` | la barrera rápida completa, más jobs lentos en cada push | integración y pre-releases `-rc.N` |
| `main` | cola de fusión (CI completo sobre el resultado fusionado) | solo lanzamientos estables |

Promueve de `develop` a `pre-release` con un PR cuando un grupo de cambios esté listo para pruebas reales. Corta
una pre-release desde `pre-release` con `scripts/cut-prerelease.sh 1.1.0-rc.1` (o **Actions → Pre-release → Run
workflow** una vez que ese workflow esté en la rama por defecto). Eso compila y publica binarios de prueba;
`releases/latest` sigue en el lanzamiento estable. Instala uno con:

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | sh -s -- 1.1.0-rc.1
```

Cada domingo a las 23:00 de Brasília (lunes 02:00 UTC), un workflow abre un PR de `pre-release` → `main` si hay
cambios y lo pone en la cola de fusión. No hace nada cuando las ramas son iguales, para no usar la cola sin
necesidad. El lanzamiento estable semanal se ejecuta el lunes a las 07:00 UTC (04:00 en Brasília), tras esa
fusión. También se puede promover un PR a mano en cualquier momento abriendo el mismo PR y encolándolo.

# Estabilidad de la sintaxis

Esta página trata del lenguaje. Lo que más conserva 1.0 (la línea de comandos, las salidas JSON, los archivos, las
plataformas) está en [lo que promete 1.0](compatibility.md).

Un programa que funciona hoy sigue funcionando. La sintaxis se agrupa en **ediciones**. La única edición hasta ahora
es `2026`, y su sintaxis está congelada: a partir de la versión que contiene esta página, un programa escrito en la
edición 2026 es aceptado por todo Telvax posterior que lea la edición 2026.

## Qué se promete

* **Los programas no se rompen.** Todo programa en `tests/editions/2026/` debe seguir pasando
  `telvax check`, `telvax fmt --check` y, cuando tiene funciones `test_...`, `telvax test`. El test
  que los ejecuta es `cli/tests/editions.rs`.
* **Los archivos están congelados.** `tests/editions/2026/CHECKSUMS` guarda un hash de cada programa. Cambiar un
  programa, o añadir uno sin su línea, hace fallar el test. Un pull request que tiene que editar un programa
  congelado es un cambio incompatible y necesita una nueva edición (más abajo).
* **Se puede añadir sintaxis nueva.** Una palabra, una forma o una función de la biblioteca estándar que no hace que
  ningún programa antiguo deje de funcionar es un cambio `feat:` normal. Los programas nuevos también entran en el
  directorio congelado, así que la promesa crece.
* **Los mensajes de error no forman parte de ella.** El texto de un diagnóstico, los avisos del lint y la salida de
  `telvax fmt` para código que el formateador rechazaba antes pueden cambiar. El formateador no cambia el
  diseño de un programa que ya está formateado.
* **El formato es idempotente y los ajustes son locales a un paquete.** `telvax fmt` puede ajustar una línea que
  supere `[fmt] max-width` en `telvax.toml`, en una coma dentro de `()`, `[]` o `{}` donde un salto de línea no
  es sintaxis, y puede escribir literales de texto con el `quote` configurado. Ninguna de las dos cosas cambia el
  significado de un programa, y formatear un archivo ya formateado no hace nada: `fmt --check` sobre un programa
  congelado sigue pasando con los valores por defecto. Cambiar un ajuste de `[fmt]` reformatea el código a
  propósito, así que un paquete que quiera un ancho más estrecho ejecuta `telvax fmt` una vez y hace commit del
  resultado.

## Qué no se promete

* La biblioteca `std` puede ganar funciones, y una función puede ganar una nueva sobrecarga. Quitar o cambiar una
  sigue la misma regla que la sintaxis: una nueva edición.
* El backend nativo, la ejecución en GPU y las salidas para aceleradores están listados en
  `docs/design/status.md`; lo que corre ahí puede crecer, y un programa que no compilaba de forma nativa puede llegar a hacerlo.
* La corrección de un bug puede rechazar un programa que solo funcionaba por culpa del bug (un error de tipos que el verificador no detectó).
  El cambio lo dice en `CHANGELOG.md`.

## Elegir una edición

`telvax.toml` da el nombre de la edición de un paquete:

```toml
[package]
name = "app"
version = "0.1.0"
edition = "2026"
```

* Sin la línea, el paquete se lee como la edición estable más reciente (`2026`), nunca como una preview.
  `tvpm new` la escribe, así que un paquete nuevo queda fijado desde el principio.
* Una edición que el compilador no conoce es un error que lista las que sí conoce y dice que se actualice
  Telvax si el paquete es más nuevo.
* Un archivo suelto, sin `telvax.toml`, se lee como la edición estable más reciente.

## Una nueva edición

Un cambio que hace que un programa antiguo deje de compilar, o que cambia lo que significa, va en una nueva edición
y no en la existente:

1. La edición antigua sigue compilando como antes. El compilador lee las dos, elegidas por `edition`.
2. El nuevo directorio `tests/editions/<año>/` recibe sus propios programas congelados y su `CHECKSUMS`, y el
   año se añade a `EDITIONS` en `tools/package-manager/src/manifest.rs`.
3. `CHANGELOG.md` lista lo que cambió, y `telvax-migrate` (`tools/migrate`) recibe una regla que reescribe el
   código antiguo a la nueva edición donde eso se pueda hacer de forma mecánica.
4. Cuánto tiempo sigue soportada una edición antigua se decide cuando se propone la segunda edición; retirar
   una es un cambio `feat!:` aparte.

## Formas obsoletas

Una forma que una edición posterior elimina se declara primero **obsoleta** (deprecated): `telvax check` y el servidor
de lenguaje la informan como un aviso que dice qué escribir en su lugar y qué edición la elimina, y
`telvax check --deny-warnings` la convierte en un error. Una forma sigue obsoleta, con su aviso, al menos una
release minor antes de que una edición la elimine, y en la edición para la que se escribió sigue funcionando
mientras esa edición esté soportada.

## La edición preview

`2027-preview` es un ensayo de la siguiente edición, que solo lee un paquete que la pide
(`edition = "2027-preview"`): un archivo sin `telvax.toml` y un paquete sin la línea siguen leyéndose como 2026.
No es estable: puede cambiar, o desaparecer si no se quiere la siguiente edición, y entonces se borra su directorio
mientras el código y los tests que probaron el mecanismo permanecen. Su única diferencia respecto a 2026:
`std.string` desaparece, y sus funciones (`join`, `slice`, `repeat`) están en `std.text`, donde 2026 también las
tiene. En 2026 `std.string` sigue funcionando, con un aviso de obsolescencia.

`telvax migrate` reescribe un programa de 2026 a ella (véase la referencia de la línea de comandos), y
`tests/editions/2027-preview/` tiene sus programas congelados, con un `telvax.toml` que nombra la edición.

## Qué existe hoy

Hecho: la línea `edition` y su comprobación, las dos ediciones que lee el compilador, el servidor de lenguaje y el
formateador (`2026` y `2027-preview`, elegidas por el paquete), los programas congelados de cada una y el test
que los protege, los avisos de obsolescencia, `telvax migrate` en el binario, y esta página. La herramienta
`telvax-migrate` convierte la antigua sintaxis al estilo Rust y sigue siendo un programa aparte, que se eliminará.
