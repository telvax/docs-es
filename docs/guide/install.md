> Traducido de [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02) (`docs/guide/install.md`).

# Instalar Telvax

Telvax es una herramienta de línea de comandos: dos programas, `telvax` y `tvpm` (el gestor de paquetes), con
`telvaxup` como gestor de versiones opcional. No necesita ningún otro software y no se abre nada al terminar la
instalación.

## macOS y Linux

Abre una terminal y ejecuta:

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | sh
```

Después abre una terminal nueva y comprueba:

```sh
telvax --version
```

El script descarga la última release estable, comprueba su checksum, coloca los programas en `~/.telvax/bin` y
añade esa carpeta a tu `PATH` en el archivo de inicio de tu shell. También instala `telvaxup` cuando el archivo
de la release lo incluye.

> **macOS y Gatekeeper:** los programas no están firmados con un Apple Developer ID, así que macOS puede detener la
> primera ejecución con «Apple could not verify that this app is free of malware». Abre **Configuración del Sistema →
> Privacidad y seguridad**, busca el mensaje sobre `telvax` y elige **Abrir de todos modos**. Desde una terminal se
> hace lo mismo con `xattr -d com.apple.quarantine ~/.telvax/bin/telvax ~/.telvax/bin/tvpm` (usa la ruta de los
> programas que instalaste). Esta es la comprobación de firma de Apple; el checksum que verifica el script de
> instalación es lo que garantiza que la descarga es la publicada en la release.

## Windows

En PowerShell:

```powershell
irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.ps1 | iex
```

Abre una terminal nueva y ejecuta `telvax --version`. La compilación para Windows es nueva: la compilan y prueban
los workflows de CI, no a mano, y no tiene backend nativo.

## En qué sistemas funciona

| Sistema | Procesador | Necesita |
|---|---|---|
| macOS | Apple silicon | macOS 11 o posterior |
| macOS | Intel | macOS 10.12 o posterior |
| Linux | x86_64, arm64 | glibc 2.35 o posterior (Ubuntu 22.04, Debian 12+) |
| Windows | x86_64 | |

En otro sistema, el script de macOS y Linux compila desde el código fuente, lo que necesita [Rust](https://rustup.rs).

## Opciones

Defínelas antes de que se ejecute el script:

| Variable | Efecto |
|---|---|
| `TELVAX_LITE=1` | la compilación de unos 10 MB, sin SQL ni Parquet (la completa es de unos 50 MB) |
| `TELVAX_HOME=dir` | instala en `dir/bin` |
| `TELVAX_NO_MODIFY_PATH=1` | deja tu `PATH` sin tocar |

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | TELVAX_LITE=1 sh
```

Una versión concreta: `curl -fsSL .../install.sh | sh -s -- 1.0.0`, o `$env:TELVAX_VERSION = "1.0.0"` antes del
comando de PowerShell.

## Elegir un canal con el instalador

`scripts/install.sh` y `scripts/install.ps1` son el único punto de entrada para todos los canales. Por defecto
instalan el archivo autónomo de la release (sin configurar ningún repositorio, funciona en todas las releases).
Define `TELVAX_METHOD` para delegar en un gestor de paquetes nativo:

| `TELVAX_METHOD` | Canal | Necesita |
|---|---|---|
| `apt` | Debian / Ubuntu, mediante el repositorio APT de Telvax | root (`sudo`) |
| `dnf` | Fedora / RHEL, mediante el repositorio DNF de Telvax | root (`sudo`) |
| `pacman` | Arch Linux, mediante el repositorio de Telvax | root (`sudo`) |
| `brew` | Homebrew | `brew` |
| `scoop` | Scoop | `scoop` |
| `winget` | winget | PowerShell |

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | sudo TELVAX_METHOD=apt sh
```

En Windows, define `$env:TELVAX_METHOD = "winget"` (o `"scoop"`) antes de ejecutar `install.ps1`:

```powershell
$env:TELVAX_METHOD = "winget"; irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.ps1 | iex
```

Los métodos `apt` y `dnf` ejecutan primero `scripts/apt-setup.sh` y `scripts/dnf-setup.sh`. Esos scripts, y el
método `pacman`, requieren que esté publicado el repositorio de paquetes de Linux alojado que se describe más abajo.

## Paquetes nativos de Linux (APT, DNF, Arch)

Cada release construye paquetes nativos a partir de sus tarballs oficiales (tras comprobar cada `.sha256`), para
x86_64 y arm64:

| Paquete | Sistemas | Instala | Dependencia |
|---|---|---|---|
| `.deb` | Debian 12+, Ubuntu 22.04+ (`amd64`, `arm64`) | `/usr/bin/telvax`, `/usr/bin/tvpm`, `/usr/share/doc/telvax/copyright` | `libc6 >= 2.35` |
| `.rpm` | Fedora, RHEL y compatibles (`x86_64`, `aarch64`) | `/usr/bin/telvax`, `/usr/bin/tvpm` | `glibc >= 2.35` |
| `.pkg.tar.zst` | Arch Linux (`x86_64`, `aarch64`) | `/usr/bin/telvax`, `/usr/bin/tvpm` | `glibc>=2.35` |

Los archivos `.deb`, `.rpm`, `.pkg.tar.zst`, el `PKGBUILD` y el fragmento de configuración del repositorio se
adjuntan a cada release, así que pueden instalarse directamente con `dpkg -i`, `rpm -i` o `pacman -U` incluso antes
de que existan los repositorios alojados.

El workflow de release escribe también los metadatos del repositorio — APT `Packages.gz` y `Release`, DNF
`repodata` (`repomd.xml` y `primary.xml.gz`) y el `telvax.db.tar.gz` de Arch — para un repositorio estático servido
en `https://telvax.github.io/packages/` (la rama `gh-pages` de `telvax/packages`), siguiendo el mismo patrón que
[el registro](https://telvax.github.io/registry). **El repositorio `telvax/packages` con GitHub Pages en `gh-pages` existe, pero los paquetes
solo se publican allí una vez que se define el secreto `PACKAGES_TOKEN`** (un token con permiso para hacer push a
él). Entonces las releases estables publican el repositorio automáticamente; las pre-releases solo adjuntan los
archivos de paquete. Hasta que esté listo, los scripts de configuración de abajo se detienen con un mensaje claro y
no dejan ningún repositorio configurado.

**Debian / Ubuntu:**

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/apt-setup.sh | sudo sh
sudo apt-get install -y telvax
```

**Fedora / RHEL:**

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/dnf-setup.sh | sudo sh
sudo dnf install -y telvax
```

**Arch Linux:** añade el repositorio a `/etc/pacman.conf` e instala:

```ini
[telvax]
Server = https://telvax.github.io/packages/
SigLevel = Never
```

```sh
sudo pacman -Sy telvax
```

Como alternativa, `curl -fsSL https://telvax.github.io/packages/install-telvax.sh | sudo sh` configura cualquiera
de APT, DNF o pacman que esté presente. La estructura del repositorio estático es:

| Canal | Configuración | URL base |
|---|---|---|
| APT | `deb [signed-by=/usr/share/keyrings/telvax-archive-keyring.gpg] https://telvax.github.io/packages/ stable main` | `https://telvax.github.io/packages/` |
| DNF | `/etc/yum.repos.d/telvax.repo` con `baseurl=https://telvax.github.io/packages/`, `gpgcheck=1`, `gpgkey=https://telvax.github.io/packages/KEY.gpg` | `https://telvax.github.io/packages/` |
| Arch | `[telvax] Server = https://telvax.github.io/packages/` | `https://telvax.github.io/packages/` |

**Firma:** cuando se define el secreto del repositorio `PACKAGES_GPG_KEY` (una clave privada en formato ASCII
armor, con `PACKAGES_GPG_PASSPHRASE` opcional), el workflow exporta `KEY.gpg` y firma el `InRelease`/`Release.gpg`
de APT, el `repodata/repomd.xml.asc` de DNF y el `telvax.db.sig` de Arch. Los scripts de configuración descargan y
verifican la clave automáticamente (`signed-by=`, `gpgcheck=1`, `pacman-key` + `SigLevel = Required`). **Sin ese
secreto el repositorio no está firmado**: `apt-setup.sh` usa `[trusted=yes]`, `dnf-setup.sh` escribe `gpgcheck=0` y
el fragmento de Arch usa `SigLevel = Never`, así que la integridad depende solo de HTTPS. Configura
`PACKAGES_GPG_KEY` antes de publicar el repositorio si quieres verificación de firmas.

**Alpine:** todavía no se generan paquetes `.apk`; usa el archivo de la release o compila desde el código fuente en
Alpine.

## Gestor de versiones (`telvaxup`)

`telvaxup` instala y cambia entre releases de Telvax. Viene incluido en los archivos de release que instalan
`install.sh` y `install.ps1`, y también puede instalarse por separado:

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install-telvaxup.sh | sh
```

En Windows, en PowerShell:

```powershell
irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install-telvaxup.ps1 | iex
```

Estos comandos de una línea descargan `telvaxup-<target>.tar.gz` (o `.zip` en Windows) y comprueban su `.sha256`
de la última release, y recurren a `cargo install --locked --git https://github.com/telvax/telvax telvaxup` cuando no
hay archivo. Colocan `telvaxup` en `~/.telvaxup/bin` y `~/.telvaxup/shims` en tu `PATH` (cambia la raíz con
`TELVAXUP_HOME`, omite la modificación del `PATH` con `TELVAXUP_NO_MODIFY_PATH=1`).

```sh
telvaxup install 1.0.5         # descarga e instala una release (--use la activa, --no-use no)
telvaxup use 1.0.5             # selecciona una versión instalada
telvaxup list                  # lista las versiones instaladas (* marca la activa)
telvaxup uninstall 1.0.5       # quita una versión instalada
```

También están disponibles `telvaxup active`, `telvaxup current`, `telvaxup shims` y `telvaxup self update`; ejecuta
`telvaxup --help` para ver la lista completa. Se admiten pre-releases como `1.1.0-rc.2`.

## Atajos de la CLI

El comando `telvax` incluye atajos para las operaciones cotidianas del proyecto y del toolchain:

| Comando | Qué hace |
|---|---|
| `telvax new <name>` | crea un proyecto (`--lib`, `--template lib\|job\|service`), delega en `tvpm new` |
| `telvax init` | inicializa un proyecto en el directorio actual (`tvpm init`) |
| `telvax add <name>[@req]` | añade una dependencia (`tvpm add`) |
| `telvax publish` | publica este paquete (`tvpm publish`) |
| `telvax upgrade [version]` | actualiza el compilador (`telvaxup` o `telvax self`) |
| `telvax env [list\|use\|install\|uninstall\|active] [version]` | gestiona las versiones instaladas del compilador (`telvaxup`) |
| `telvax doctor` | informa de lo que puede hacer esta compilación y de cómo está configurada |

## Capacidades nativas opcionales

El binario normal de `telvax` es pequeño: no incluye ONNX Runtime. Si un programa usa `std.onnx`, instala la
capacidad una sola vez con `tvpm`:

```sh
tvpm install onnx-runtime          # la versión que coincide con tu binario de telvax, para tu plataforma
tvpm caps                          # lista las capacidades instaladas y sus versiones
tvpm remove onnx-runtime
```

La biblioteca va a `~/.telvax/caps/<target>/<name>-<version>/`. Define `TELVAX_CAP_PATH` para poner las capacidades
en otro sitio (el ejecutable busca allí primero). Cada artefacto se descarga por HTTPS desde la release oficial y
se comprueba con su `.sha256`; una capacidad para otra plataforma, o compilada para otra versión menor de ONNX
Runtime, se rechaza nombrando ambas versiones. Véase la [referencia de la línea de comandos](../reference/cli.md#native-capabilities) y
[ejecutar modelos](models.md).

> **Obsoleto:** la compilación estática separada `telvax-onnx` es un recurso transitorio, que se mantiene una
> release y luego se elimina. No la uses para instalaciones nuevas: instala el binario normal de `telvax` de arriba
> y ejecuta `tvpm install onnx-runtime`. Los artefactos `telvax-onnx-*` y la imagen `<version>-onnx` permanecen
> durante la transición. Véase [la compilación estática transitoria](models.md#the-transitional-static-build).

## Actualizar y desinstalar

```sh
telvax self update       # la última release estable
telvax self uninstall    # quita los programas y la línea del PATH
```

`telvax self` no está en 1.0.0: allí, vuelve a ejecutar el script de instalación para actualizar y borra
`~/.telvax` para quitarlo. Para un paquete nativo, usa tu gestor de paquetes (`apt upgrade`, `dnf upgrade`,
`pacman -Syu`) o `telvaxup` en su lugar.

## Otras formas

* **Homebrew**, en macOS y Linux:

  ```sh
  brew install telvax/tap/telvax
  ```

  La fórmula se genera a partir de cada release, con el checksum del archivo para tu sistema. Actualízala con
  `brew upgrade telvax`.

* **Scoop**, en Windows:

  ```powershell
  scoop bucket add telvax https://github.com/telvax/scoop-bucket
  scoop install telvax
  ```

* **winget**, en Windows:

  ```powershell
  winget install Telvax.Telvax
  ```

  Actualízalo con `winget upgrade Telvax.Telvax`.

Estos tres canales se publican desde la release: el workflow de release escribe la fórmula, el bucket y los
manifiestos de winget con esa versión y los checksums de sus archivos. El tap de Homebrew y el bucket de Scoop se
hacen push cuando el mantenedor activa `PACKAGES_TOKEN`; los manifiestos de winget se envían a
`microsoft/winget-pkgs` a mano. Hasta que un canal publique su primera versión, usa el script de instalación o el
archivo de arriba.

* **Docker**, `linux/amd64` y `linux/arm64`:

  ```sh
  docker run --rm -v "$PWD:/work" -w /work ghcr.io/telvax/telvax run app.tvx main
  ```
* **A mano:** descarga el archivo de tu sistema de los
  [releases](https://github.com/telvax/telvax/releases), comprueba su `.sha256` y coloca los dos programas en una
  carpeta de tu `PATH`.
* **Desde el código fuente:** `cargo install --locked --git https://github.com/telvax/telvax telvax_cli telvax_pkg`.
* **pip / uv**, en macOS, Linux y Windows. El paquete `telvax-cli` de PyPI contiene los programas nativos: no se
  ejecuta ningún código Python, y la wheel para tu sistema se construye a partir del archivo de release de ese
  sistema.

  ```sh
  uv tool install telvax-cli      # o: pipx install telvax-cli
  telvax --version
  ```

  Actualiza con `uv tool upgrade telvax-cli` y quita con `uv tool uninstall telvax-cli`. Para llamar a Telvax desde
  Python o usarlo en Jupyter, instala en su lugar el paquete `telvax`; véase [ejecutar modelos](models.md).

## Siguiente paso

Guarda esto como `hello.tvx` y ejecuta `telvax run hello.tvx`:

```telvax
fn main():
    print("hello")
```

Después lee [el recorrido](tour.md). Para VS Code, cada release trae la extensión como archivo `.vsix`.
