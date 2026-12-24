> Traducido de [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02) (`docs/guide/models.md`).

# Cómo ejecutar modelos preentrenados (ONNX)

Telvax ejecuta un modelo exportado al formato [ONNX](https://onnx.ai) con `std.onnx` y convierte el texto en los ids que el modelo lee con `std.tokenize`. Un modelo entrenado con PyTorch o Hugging Face Transformers se exporta una sola vez, con Optimum, y después no necesita Python: el programa, el modelo y un archivo de tokenizer son todo lo que hace falta. La traducción (MarianMT) y el reconocimiento de entidades nombradas (BERT, DistilBERT) son paquetes escritos en Telvax sobre estos dos módulos.

## El runtime y la capacidad

`std.onnx` y `std.tokenize` forman parte del binario normal de `telvax`: las firmas están siempre presentes y el
programa se comprueba como de costumbre. ONNX Runtime en sí no está vinculado al binario. La primera vez que se usa
un modelo, Telvax carga la biblioteca compartida desde `TELVAX_CAP_PATH` (un archivo o una carpeta) o, por defecto,
desde

```sh
~/.telvax/caps/<target>/onnx-runtime-<version>/
```

Instálala con `tvpm`:

```sh
tvpm install onnx-runtime            # el artefacto compatible más reciente para este destino
tvpm install onnx-runtime@1.32.0     # una versión concreta
tvpm caps                            # lista las capacidades instaladas y sus versiones
tvpm remove onnx-runtime
```

Si no hay ninguna biblioteca instalada, o la que se encontró no es compatible, `std.onnx.load` devuelve un error que
dice:

```text
std.onnx: ONNX Runtime is not installed; run `tvpm install onnx-runtime`
```

El error lista además todas las rutas que se buscaron y el motivo por el que falló la última. `std.tokenize` no
necesita ninguna biblioteca: tokenizers está escrito en Rust puro y permanece en el núcleo, así que funciona en el
binario normal incluso antes de instalar nada.

La carpeta `<target>` es el triple de destino de Rust de tu binario (por ejemplo `aarch64-unknown-linux-gnu`), y
`<version>` es la versión menor de ONNX Runtime para la que se compiló `ort` (`1.32.0` en esta release); también se
prueba una versión instalada distinta, y `ort` comprueba la versión de la propia biblioteca antes de aceptarla.

<a id="the-transitional-static-build"></a>

### La compilación estática transitoria

> **Obsoleto:** la compilación separada `telvax-onnx` es un recurso transitorio. Permanece una release y luego se
> eliminará. Cambia al binario normal más `tvpm install onnx-runtime`: evita la antigua vinculación estática, con sus
> problemas de compatibilidad de glibc y libstdc++, y descarga el runtime solo para las plataformas que lo usan. La
> imagen `ghcr.io/telvax/telvax:<version>-onnx` permanece durante la transición.

Hasta que se elimine `telvax-onnx`, la característica de Cargo `onnx` sigue vinculando ONNX Runtime al binario en
tiempo de compilación. Compílala con la capacidad dinámica desactivada para que las dos no entren en conflicto:

```sh
cargo build -p telvax_cli --no-default-features --features live,tables,onnx
```

Los artefactos `telvax-onnx-*` y la imagen `ghcr.io/telvax/telvax:<version>-onnx` siguen saliendo de esa compilación;
están obsoletos. Los programas nuevos deben usar el binario normal más `tvpm install onnx-runtime`. Las imágenes de
Docker reciben la capacidad mediante un build arg, y Colab instala el binario normal y luego ejecuta
`tvpm install onnx-runtime`.

En Windows, el archivo estático contiene `telvax.exe` y `tvpm.exe`. Las compilaciones x86-64 requieren una CPU con el conjunto de instrucciones [x86-64-v3](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels) (Haswell/Excavator o posterior): es la base de los binarios precompilados de ONNX Runtime que usa `ort`.

Los Mac con Intel no están en la versión: `ort` eliminó su biblioteca precompilada `x86_64-apple-darwin` en 2.0.0-rc.11 y sigue sin tenerla en rc.15. Con el binario normal, aporta tu propia dylib de Intel de ONNX Runtime y apunta `TELVAX_CAP_PATH` hacia ella; ya no hace falta la compilación estática de arriba para eso:

```sh
TELVAX_CAP_PATH=/path/to/libonnxruntime.dylib telvax run app.tvx main
```

## Exportar un modelo

```sh
pip install "optimum[onnxruntime]" transformers sentencepiece torch
optimum-cli export onnx --model Helsinki-NLP/opus-mt-en-es --task text2text-generation-with-past models/en-es
optimum-cli export onnx --model dslim/distilbert-NER --task token-classification models/ner
```

Esto se hace una sola vez, en Python, para crear los archivos; después no se ejecuta nada de Python.

## Paridad del preprocesado de imágenes con Python

Un pipeline de imágenes migrado suele preprocesar con Pillow o `tf.image` antes de alimentar un modelo ONNX. `std.image`
produce el mismo tensor que `tf.image.resize` con su `antialias=False` por defecto, y su `normalize` usa la misma
aritmética. La tabla siguiente es la comparación medida en el benchmark de frutas de Kaggle (fuentes JPEG/PNG reales
de 200x200 y no cuadradas redimensionadas a 160x160, media/desviación de ImageNet, NHWC `f32`); las diferencias son
las mayores diferencias absolutas por píxel observadas en 12 imágenes, en niveles de 8 bits salvo que se indique lo
contrario.

| Paso | Telvax | Referencia en Python | Diferencia medida |
|---|---|---|---|
| decode | RGB `f32`, byte/255 | Pillow `convert("RGB")`, `np.asarray / 255` | exacta para PNG; a nivel de decodificador JPEG (unos pocos /255) |
| `normalize` | `(t - mean) / std` en `f64`, un solo cast a `f32` | lo mismo en `float32` | un ulp de `f32`: 2.4e-7 en unidades normalizadas |
| `resize`, ampliación | bilinear centrado en `f64`, un solo cast | Pillow BILINEAR | como máximo 1/255 (Pillow redondea su salida a 8 bits) |
| `resize`, reducción | bilinear centrado en `f64`, un solo cast | Pillow BILINEAR | hasta ~80/255 en las imágenes de frutas |

La última fila explica la pequeña diferencia de precisión entre los dos pipelines de clasificación de frutas.
`std.image.resize` coincide con `tf.image.resize(..., method="bilinear", antialias=False)` hasta 0.0025/255
(redondeo de `f32` puro), mientras que el BILINEAR de Pillow **ensancha el filtro por el factor de reducción al
encoger**, es decir, aplica antialiasing: la salida de Pillow coincide con
`tf.image.resize(..., antialias=True)` hasta 1/255. Así que Telvax y la referencia de Pillow usan dos remuestreadores
distintos pero igualmente válidos, y la diferencia en la reducción se propaga por el backbone congelado y el head
ajustado hasta una pequeña diferencia de precisión. El orden de canales (RGB, NHWC) y `normalize` no son la causa.

Para alinear los números de los dos pipelines:

* Para reproducir Telvax en Python, redimensiona con
  `tf.image.resize(x, (160, 160), method="bilinear", antialias=False)`. Normaliza en `float32`; la diferencia de
  un ulp en `normalize` es despreciable.
* Para reproducir una referencia de Pillow en Telvax, redimensiona con Pillow en el lado de Python antes de exportar
  las imágenes y trata los píxeles resultantes como el fixture. El kernel de `resize` en sí es determinista: un
  tensor 4x4 cuyos valores de canal planos son `j/48` redimensionado a 2x2 da
  `[[0.15625, 0.177083, 0.197917], [0.28125, 0.302083, 0.322917]], [[0.65625, 0.677083, 0.697917], [0.78125,
  0.802083, 0.822917]]`; un test de regresión en `runtime/tests/image.rs` comprueba este tensor, y
  `docs/guide/images.md` documenta la convención de interpolación.

## `std.onnx` y `std.tokenize`

```telvax
from std.onnx import OnnxModel

fn main() -> Result[Text, Text]:
    let model = std.onnx.load("models/classifier.onnx")?
    std.io.println(std.json.stringify(model.inputs()))    # [["input", "float32", [1, 16, 96]]]
    let x = std.onnx.floats(values, [1, 16, 96])
    let out = model.run({"input": x})?
    Ok(f"{out["scores"].floats()}")
```

* `std.onnx.load(path)` da un modelo; `inputs()` y `outputs()` enumeran cada nombre, tipo de elemento y forma.
* `model.run({name: value})` da las salidas por nombre. Un valor es un `OnnxValue`, un tensor mantenido como lo tiene ONNX Runtime, de modo que una salida puede volver a entrar como entrada (la caché clave-valor de un decodificador) sin pasar por listas de Telvax. `std.onnx.ints` y `std.onnx.floats` crean uno a partir de una lista y una forma; `std.onnx.from_tensor(t)` envuelve un `Tensor` f32 del host sin copiar su buffer; `floats()`, `ints()` y `shape()` lo leen.
* Para varias imágenes, `std.tensor.stack(images)` crea un tensor de lote y `model.run_batch(t, chunk?)` lo clasifica en llamadas a ONNX Runtime de `chunk` filas, devolviendo la primera salida con una fila por imagen en orden de lista. Omitir `chunk` elige uno a partir de la forma del tensor (unos 16 MB de entrada por llamada, limitado a 32-128 filas); `0` significa una sola llamada sobre todo el lote. Menos llamadas ahorran despacho pero cuestan más apilar y dividir, así que 32-128 es el rango por donde empezar a ajustar: en la división de frutas de Kaggle una sola llamada sobre 5000 imágenes fue 2 veces más lenta que lotes de 64 (#581). `out.rows(width)` divide el buffer contiguous de `f32` en filas de características de forma nativa, sin un bucle `floats()` + `slice` en el intérprete (#580).
* `top_k` y `take_rows` se ejecutan de forma nativa sobre un valor: los mejores tokens de un vocabulario de 60.000 en cada paso de una búsqueda por beam y la reordenación de los beams.
* `std.tokenize.load("tokenizer.json")` lee el archivo que incluyen los modelos de Hugging Face; `std.tokenize.sentencepiece(model, vocab)` lee un modelo SentencePiece, como tienen los MarianMT. `encode(text)` da los `ids()`, `tokens()`, `offsets()` y `words()`, y `decode(ids)` convierte los ids en texto.

## Tensores residentes en el dispositivo y los kernels propios de Telvax

`std.onnx` ejecuta un modelo completo mediante un proveedor (RFC 0038). Para la aritmética escrita en el propio
Telvax, un tensor también puede permanecer en la GPU de una operación a la siguiente. Esto necesita una compilación
con la característica `gpu` (`wgpu`: Vulkan en Linux y Windows, Metal en macOS, DirectX donde esté disponible):

```telvax
fn forward(a: Tensor[f32, 4, 4], b: Tensor[f32, 4, 4]) -> Tensor[f32, 4, 4]:
    let x = std.tensor.to_device(a)          # the one host-to-device copy
    let y = std.tensor.to_device(b)
    std.tensor.matmul(std.tensor.scale(std.tensor.add(x, y), 0.5), y)
```

`to_device` da un tensor cuyos elementos viven en un buffer del dispositivo. El valor nativo registra su forma, el
dispositivo que posee el buffer y una dirección de dispositivo (un handle opaco para un buffer asignado por Telvax,
o un puntero CUDA/DLPack real adoptado). Clonar comparte el buffer. Los kernels de abajo mantienen operandos y
resultados en ese buffer; una expresión encadenada mantiene también sus resultados intermedios allí:

| Operación | Kernel |
|---|---|
| `std.tensor.add`, `std.tensor.mul` | un `f32` por elemento de salida, elemento a elemento |
| `std.tensor.scale` | cada elemento multiplicado por un escalar |
| `std.tensor.matmul` | `[M, K] x [K, N]` (o `[K]`) en orden por filas, producto `f32` por bloques |
| `std.tensor.sub`, `div`, `relu`, `sigmoid`, `softmax` | también disponibles sobre buffers de dispositivo |

El intérprete sobre buffers del host es la referencia de corrección: para la misma semilla, el resultado en el
dispositivo coincide con él hasta la tolerancia de precisión simple (la vía CPU acumula en `f64`, los kernels de
dispositivo en `f32`). Ejecuta los tests con `cargo test -p telvax_runtime --features gpu --test device_tensor`.

### Reglas de copia de dispositivo

* **`to_device` y `to_host` son las únicas transferencias.** Un kernel nunca copia un operando ni un resultado
  intermedio por el host. `telvax build --emit device` imprime los kernels y las transferencias que necesita un
  programa, y nombra la llamada a `std.tensor` que hizo que una función no sea compatible.
* **No hay copia implícita a otra API.** Un tensor de dispositivo es un objeto nativo, no un `Tensor` del host.
  Pásalo a un modelo, una tabla o JSON solo tras `std.tensor.to_host(t)`, que es la única copia explícita de
  dispositivo a host. `std.onnx.from_tensor` envuelve un tensor `f32` del host sin copiar; no adopta un tensor de
  dispositivo.
* **Los punteros externos se transportan, no se modifican.** El puente de Python adopta buffers
  `__cuda_array_interface__` y cápsulas DLPack de CUDA como tensores nativos de dispositivo: el puntero, el ordinal
  del dispositivo y la forma sobreviven intactos a un viaje de ida y vuelta por un programa Telvax (los tests de
  igualdad de punteros cubren cápsulas de host de NumPy, PyTorch y JAX y un tensor CUDA real de PyTorch). Telvax no
  ejecuta kernels sobre un buffer que no asignó y no lo copia silenciosamente al host: súbelo explícitamente primero
  con `telvax.to_device`. Un buffer wgpu gestionado por Telvax tiene un handle opaco, no una dirección CUDA, así que
  sus `__cuda_array_interface__` y `__dlpack__` se rechazan en lugar de entregar a un framework un puntero
  inutilizable. Ejecutar kernels directamente sobre un buffer CUDA asignado por el driver necesita un lanzador CUDA
  desde el host, que este cambio no añade; los kernels wgpu Vulkan/DX12 son la vía de dispositivo en Windows. Esta
  es la misma regla de no copia silenciosa que ya siguen las importaciones de DLPack en CPU.
* **Vulkan cubre NVIDIA y AMD.** En Windows y Linux, el backend Vulkan de wgpu ejecuta los kernels en las GPU de
  ambos fabricantes. `cuda_array_interface` es solo de NVIDIA; la interoperabilidad con AMD pasa por DLPack o
  Vulkan. No hay vía de kernels ROCm hasta que se elija una GPU y una distribución AMD soportadas (la Radeon RX
  5600 XT / gfx1010 queda fuera de la lista soportada por MIGraphX). Los proveedores de modelos de RFC 0038 siguen
  en `std.onnx`: esta sección trata de los propios kernels de tensores de Telvax, no de la inferencia de modelos.

### Comparación con `std.onnx`

`std.onnx` es una vía aparte: ejecuta un modelo exportado completo mediante los proveedores de ejecución de ONNX
Runtime (`cpu`, `cuda`, `tensorrt`, `directml`, `coreml`, RFC 0038), mientras que estos son los kernels propios de
tensores `f32` de Telvax. Para compararlos sobre los mismos datos, exporta un modelo mínimo cuya única entrada `x`
`[256, 256]` `f32` produzca `MatMul(x, x)`:

```sh
python -c "import onnx; from onnx import helper, TensorProto; x=helper.make_tensor_value_info('x',TensorProto.FLOAT,[256,256]); y=helper.make_tensor_value_info('y',TensorProto.FLOAT,[256,256]); g=helper.make_graph([helper.make_node('MatMul',['x','x'],['y'])],'mm',[x],[y]); m=helper.make_model(g,opset_imports=[helper.make_opsetid('',17)]); onnx.save(m,'mm.onnx')"
tvpm install onnx-runtime
TELVAX_ONNX_MODEL=mm.onnx TELVAX_CAP_PATH=/path/to/libonnxruntime.so.1.32.0 \
  cargo run -p telvax_bench --features gpu --bin device_kernels --release
```

El benchmark imprime el intérprete, la vía de kernels de dispositivo y `std.onnx` sobre el mismo lote con semilla,
con la mayor diferencia absoluta frente a `std.onnx`. `TELVAX_ONNX_PROVIDER=cuda` requiere
`tvpm install onnx-runtime-cuda` y una GPU NVIDIA; en Windows el proveedor puede ser `directml`. Un tensor
PyTorch/CUDA puede pasarse a los kernels de dispositivo sin copia por el host mediante `telvax.from_dlpack` y un
programa que retorne su entrada sin cambios (ida y vuelta con igualdad de punteros), o subirse una sola vez con
`telvax.to_device` para hacer aritmética.

`telvax build --emit ptx` (con LLVM) emite los kernels PTX equivalentes para la API del driver CUDA, e informa de
toda operación de `std.tensor` para la que no tiene kernel. El backend nativo de CPU no puede poseer un buffer de
dispositivo, así que una función que usa `to_device`/`to_host` informa de esa construcción como no soportada y sigue
por la vía del intérprete; véase `docs/design/open-issues.md`.

## Los paquetes

| Paquete | Qué hace | Comprobado con |
|---|---|---|
| [`marian`](https://github.com/telvax/marian) | `load(dir)` y `translate(translator, text)` para los modelos `opus-mt`, con la búsqueda por beam de `generate` | `transformers`: 50 de 50 frases idénticas, de inglés a español |
| [`ner`](https://github.com/telvax/ner) | `load(dir, rename)` y `entities(recognizer, text)`, la agregación `simple` del pipeline de clasificación de tokens | `transformers`: los mismos fragmentos, etiquetas y puntuaciones (cuatro decimales) |

Los dos leen una carpeta escrita por `optimum-cli export onnx`, no descargan nada y están hechos solo con la biblioteca estándar de Telvax. Son los que usan los ports de `model-multilingual-translator` y `personal-data-pseudonymizer`.

## Velocidad

Medido de extremo a extremo en 2 núcleos, mediana de 5, con la carga del modelo incluida, frente al mismo programa en Python (`transformers` sobre PyTorch, CPU):

| Programa | Python | Telvax |
|---|---|---|
| Traducir 50 frases, de inglés a español | 29,8 s | 14,1 s |
| Seudonimizar un texto (un modelo BERT para nombres y lugares) | 5,21 s | 0,68 s |

Los números dependen de la máquina y del modelo; los scripts están en `benchmarks/ports/` del repositorio.

## Gradient checkpointing (rematerialización de activaciones)

`std.autograd.checkpoint(tape, segment)` vincula un segmento de un paso de entrenamiento a una cinta local temporal:
solo los tensores que el segmento lee desde fuera (sus entradas capturadas) y la closure del segmento se guardan en
la cinta exterior. Durante `backward`, el segmento se vuelve a ejecutar en una cinta local nueva, sus adjuntos se
propagan allí y la cinta local se descarta antes de continuar el recorrido inverso. Los gradientes son idénticos bit
a bit a los de la vía sin checkpointing porque se ejecutan los mismos kernels y adjuntos en el mismo orden;
`no_grad` y `freeze` se componen con él.

El compromiso es memoria de activaciones por tiempo de recomputación. En un fixture CPU de 4 bloques `[4 -> 4]`
(`autograd::tests::checkpoint_reduces_retained_activations_with_bit_parity`, 2 vCPU aarch64, compilación debug,
mejor de 3):

| Registro | Nodos del grafo | Bytes de activaciones retenidas | Forward + backward |
|---|---:|---:|---:|
| normal | 14 | 3688 | 736 us |
| los 4 bloques con checkpointing | 9 | 2408 (-35%) | 1056 us (+43%) |

El ahorro crece con el número de bloques con checkpointing y con el tamaño de las activaciones de cada bloque,
porque los resultados intermedios nunca se retienen en la cinta exterior; el coste es una pasada forward adicional
sobre cada segmento con checkpointing durante `backward`. Para un decodificador real con secuencias largas, aplica
checkpointing a bloques de transformer alternados en lugar de a cada capa lineal, para equilibrar VRAM y tiempo de
paso.

La reducción máxima de VRAM en un decodificador con GPU y el lowering nativo a MLIR de los segmentos con
checkpointing todavía no se han medido: el autograd residente en dispositivo está pospuesto a RFC 0049 / #622, y el
backend nativo todavía diagnostica las llamadas a `std.autograd` / `std.optim` como no soportadas. Véase
`docs/design/status.md`.
