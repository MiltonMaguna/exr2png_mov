# EXR2PNG_MOV

[English](README.md) · **Español**

Una herramienta chica de escritorio para Windows que convierte secuencias de imágenes en archivos para revisión:

- **EXR (ACES) → PNG + MOV**: convierte el color de secuencias EXR con OpenColorIO (vía OpenImageIO, la misma librería de `oiiotool`) a PNG de 8 bits, y después los codifica a MOV ProRes 4444 con ffmpeg.
- **PNG → MOV**: codifica secuencias PNG existentes directo a MOV ProRes 4444, sin conversión de color.

Es **portable**: no instala nada. Python, Qt, OpenImageIO, ffmpeg y los configs OCIO vienen dentro de la carpeta.

![Ventana de EXR2PNG_MOV](screenshot.png)

## Qué se puede hacer

- **Arrastrar y soltar** carpetas, EXRs o PNGs sobre la ventana (o sobre el `.bat`), o usar *Choose files…* / *Choose folder…*. Si arrastrás un solo frame, se toma toda la secuencia. Si en una carpeta están los EXR y sus PNG ya convertidos, se toma sólo el EXR.
- **Dos configs ACES incluidos**, a elegir arriba de la ventana:
  - **ACES 1.3** (CG Config v2.2.0, OCIO v2.4): la salida es un par *Display / View* (por defecto `sRGB - Display` / `ACES 1.0 - SDR Video`), equivalente a `oiiotool --iscolorspace … --ociodisplay …`.
  - **ACES 1.2**: la salida es un colorspace *Output* (`Output - sRGB`, `Output - Rec.709`, `Output - P3-D65`), equivalente a `oiiotool --colorconvert …`.
  - Al cambiar de config, los espacios de color de la tabla se re-mapean solos (ej. `ACEScg` ↔ `ACES - ACEScg`).
- **Lee el espacio de color de entrada de la metadata del EXR** (`arnold/color_space`, `colorSpace`, `oiio:ColorSpace`…). Se puede cambiar por secuencia (la celda se pone naranja), copiar el de una fila a todas, o volver todo a la metadata.
- **Rango de frames y FPS por secuencia** (columnas First / Last / FPS).
- **Varios formatos de MOV en una pasada.** Siempre se genera un MOV del mismo tamaño que el input; además se pueden marcar 16:9 (1920×1080), 1:1 (2048×2048), 9:16 (1080×1920) y 4:5 (1000×1250). Los reformateos escalan hasta cubrir el cuadro y recortan al centro, con píxeles cuadrados (SAR 1:1).
- **Opciones:** agregar el config OCIO al nombre de los archivos (`_ACES13` / `_ACES12`), saltear PNGs que ya existen y son más nuevos que el EXR, borrar los PNG al terminar. Una vista previa muestra cómo van a quedar los nombres.
- **Conversión en paralelo** de los frames EXR (configurable en ⚙ Settings), con barra de progreso, botón para cancelar y log.
- **PNG → MOV robusto:** si ffmpeg no puede decodificar algunos PNG, la app escribe en el log cómo es el archivo y reintenta leyendo los frames con OpenImageIO y pasándoselos a ffmpeg. Los MOV fallidos no quedan como archivos vacíos.
- La conversión de EXR corre **dentro de la app** (módulo de Python de OpenImageIO), sin lanzar ningún `.exe`, así el antivirus no la bloquea. El resultado es igual al de `oiiotool`, píxel por píxel.

## Instalación

1. Andá a la página de **[Releases](https://github.com/MiltonMaguna/exr2png_mov/releases/tag/v1.3.1)** y bajá `EXR2PNG_MOV_vX.Y.Z_win64.zip`.
2. Descomprimilo donde quieras (por ejemplo, en el Escritorio).
3. Doble click en **`EXR2PNG_MOV.bat`**.
   - También podés arrastrar carpetas, EXRs o PNGs sobre el `.bat`.
   - Si algo falla, `EXR2PNG_MOV_debug.bat` abre la misma app con consola, para ver el error.

> El botón verde **Code → Download ZIP** de GitHub baja **sólo el código**, sin Python ni las herramientas. Para usar la app, bajá el zip de **Releases**.

Requisitos: Windows 10/11 de 64 bits.

## Uso

1. **OCIO (barra de arriba):** elegí **ACES 1.3** o **ACES 1.2**. Al lado se muestra qué config es; la ruta del archivo está en **⚙ Settings**.
2. **Agregá secuencias:** arrastrá carpetas / EXRs / PNGs a la ventana, o usá **Choose files…** / **Choose folder…**.
3. **Revisá la tabla:** en cada secuencia ajustá **First / Last**, **FPS** y **EXR colorspace** si hace falta. Las filas PNG no tienen espacio de color: van directo a MOV.
4. **Output:** elegí la transformación del PNG (Display/View en ACES 1.3, colorspace Output en ACES 1.2) y los **MOV formats** extra que quieras.
5. Click en **Convert**. Con **Show log** ves el detalle.

### Archivos de salida

Todo se guarda al lado de la secuencia original:

| Archivo | Formato |
|---|---|
| `nombre.0001.png` | PNG, RGB 8 bits |
| `nombre_<ancho>x<alto>.mov` | Mismo tamaño que el input (siempre) |
| `nombre_16_9.mov`, `nombre_1_1.mov`, `nombre_9_16.mov`, `nombre_4_5.mov` | Reformateos opcionales |

Los MOV son ProRes 4444 (`prores_ks`, `yuv444p10le`). Con **Add OCIO to file name** los archivos quedan `nombre_ACES13.0001.png`, `nombre_ACES13_16_9.mov`, etc. Las secuencias PNG → MOV no llevan sufijo, porque no pasan por OCIO.

### Configuración (⚙ Settings)

- Ruta de cada config OCIO (**Bundled** vuelve al que viene en la carpeta). Si preferís, podés apuntar el preset ACES 1.2 al config original de ACES 1.2 con LUTs.
- Cantidad de procesos en paralelo.
- Todo se guarda en `settings.ini`, al lado del `.bat` (no usa el registro de Windows).

Sobre el config ACES 1.2 incluido: `ocio/aces_1.2/config.ocio` es un config chico, compatible con los nombres de ACES 1.2, armado con las BuiltinTransforms de OCIO 2 (los mismos RRT+ODT de ACES 1.0, sin LUTs). `Output - sRGB` da exactamente igual que `sRGB - Display / ACES 1.0 - SDR Video` de ACES 1.3.

## Para desarrollo

```
app/                  exr2png_mov.py = interfaz (PySide6), core.py = motor (sin Qt)
ocio/                 configs OCIO incluidos (ACES 1.3 y ACES 1.2)
build/                build_portable.py, make_ocio_configs.py
.github/workflows/    release.yml
```

- `python build/build_portable.py` arma `dist/EXR2PNG_MOV_vX.Y.Z_win64.zip`. Funciona en Windows o Linux y baja todo lo necesario de nuget.org y PyPI (Python 3.12, PySide6-Essentials, OpenImageIO, imageio-ffmpeg).
- Si subís un tag `vX.Y.Z`, el workflow `.github/workflows/release.yml` arma el zip y lo publica en Releases.
- `python build/make_ocio_configs.py` regenera los configs de `ocio/` (necesita `pip install opencolorio`).
- Para correrlo desde el código: instalá `PySide6-Essentials` y `OpenImageIO` con pip, poné `ffmpeg.exe` en `tools/ffmpeg/` y corré `python app/exr2png_mov.py`.

## Software de terceros

La versión portable incluye Python, Qt/PySide6, OpenImageIO, FFmpeg y los configs OCIO de ACES, cada uno con su licencia. Ver [LICENSES/README.txt](LICENSES/README.txt).

## Autor

Milton Maguna - milton.maguna@gmail.com
