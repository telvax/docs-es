<a id="the-transitional-static-build"></a>

> Traducido de [telvax/telvax@a8d67dd](https://github.com/telvax/telvax/commit/a8d67ddec0cf22a982a658a00e3e4b5bbb1198b3) (`docs/guide/models.md`).

# Cómo ejecutar modelos preentrenados (ONNX)

Telvax ejecuta un modelo exportado al formato [ONNX](https://onnx.ai) con `std.onnx` y convierte el texto en los ids que el modelo lee con `std.tokenize`. Un modelo entrenado con PyTorch o Hugging Face Transformers se exporta una sola vez, con Optimum, y después no necesita Python: el programa, el modelo y un archivo de tokenizer son todo lo que hace falta. La traducción (MarianMT) y el reconocimiento de entidades nombradas (BERT, DistilBERT) son paquetes escritos en Telvax sobre estos dos módulos.

## La compilación

`std.onnx` y `std.tokenize` vinculan ONNX Runtime al binario, por lo que las compilaciones predeterminada y `lite` los dejan fuera: en ellas, cada función de los dos módulos es un error que lo indica. Están en la compilación `telvax-onnx`, que se ejecuta en la CPU. Cada versión la incluye para Linux (x86_64 y arm64), macOS (Apple silicon) y Windows (x86_64), como `telvax-onnx-<target>.tar.gz` con su `.sha256`, y como la imagen `ghcr.io/telvax/telvax:<version>-onnx` (o `latest-onnx`):

```sh
# the release assets: telvax-onnx-x86_64-unknown-linux-gnu, telvax-onnx-aarch64-unknown-linux-gnu,
# telvax-onnx-aarch64-apple-darwin, telvax-onnx-x86_64-pc-windows-msvc
curl -fsSLO https://github.com/telvax/telvax/releases/latest/download/telvax-onnx-x86_64-unknown-linux-gnu.tar.gz
tar -xzf telvax-onnx-x86_64-unknown-linux-gnu.tar.gz        # telvax and tvpm

docker run --rm ghcr.io/telvax/telvax:latest-onnx --version
```

En Windows, el archivo contiene `telvax.exe` y `tvpm.exe`. Las compilaciones x86-64 requieren una CPU con el conjunto de instrucciones [x86-64-v3](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels) (Haswell/Excavator o posterior): es la base de los binarios precompilados de ONNX Runtime que usa `ort`.

Los Mac con Intel no están en la versión: `ort` eliminó su biblioteca precompilada `x86_64-apple-darwin` en 2.0.0-rc.11 y sigue sin tenerla en rc.15. En un Mac con Intel, compila desde el código fuente con la feature `onnx` (o proporciona tu propia dylib de Intel de ONNX Runtime y usa el modo `load-dynamic` de ort):

```sh
cargo install telvax_cli --features onnx
```

## Exportar un modelo

```sh
pip install "optimum[onnxruntime]" transformers sentencepiece torch
optimum-cli export onnx --model Helsinki-NLP/opus-mt-en-es --task text2text-generation-with-past models/en-es
optimum-cli export onnx --model dslim/distilbert-NER --task token-classification models/ner
```

Esto se hace una sola vez, en Python, para crear los archivos; después no se ejecuta nada de Python.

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
* `model.run({name: value})` da las salidas por nombre. Un valor es un `OnnxValue`, un tensor mantenido como lo tiene ONNX Runtime, de modo que una salida puede volver a entrar como entrada (la caché clave-valor de un decodificador) sin pasar por listas de Telvax. `std.onnx.ints` y `std.onnx.floats` crean uno a partir de una lista y una forma; `floats()`, `ints()` y `shape()` lo leen.
* `top_k` y `take_rows` se ejecutan de forma nativa sobre un valor: los mejores tokens de un vocabulario de 60.000 en cada paso de una búsqueda por beam y la reordenación de los beams.
* `std.tokenize.load("tokenizer.json")` lee el archivo que incluyen los modelos de Hugging Face; `std.tokenize.sentencepiece(model, vocab)` lee un modelo SentencePiece, como tienen los MarianMT. `encode(text)` da los `ids()`, `tokens()`, `offsets()` y `words()`, y `decode(ids)` convierte los ids en texto.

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
