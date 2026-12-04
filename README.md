# EXR2PNG_MOV

**English** · [Español](README.es.md)

A small Windows desktop tool to turn image sequences into review files:

- **EXR (ACES) → PNG + MOV**: color-converts EXR sequences with OpenColorIO (via OpenImageIO, the same library behind `oiiotool`) into 8-bit PNGs, then encodes them to ProRes 4444 MOVs with ffmpeg.
- **PNG → MOV**: encodes existing PNG sequences straight to ProRes 4444 MOVs, with no color conversion.

It is **portable**: nothing gets installed. Python, Qt, OpenImageIO, ffmpeg and the OCIO configs all ship inside the folder.

![EXR2PNG_MOV window](screenshot.png)

## What it can do

- **Drag and drop** folders, EXRs or PNGs onto the window (or onto the `.bat`), or use *Choose files…* / *Choose folder…*. Dropping a single frame picks up the whole sequence. If a folder holds both the EXRs and their already-converted PNGs, only the EXR sequence is taken.
- **Two ACES configs included**, selectable at the top of the window:
  - **ACES 1.3** (CG Config v2.2.0, OCIO v2.4): output is a *Display / View* pair (default `sRGB - Display` / `ACES 1.0 - SDR Video`), equivalent to `oiiotool --iscolorspace … --ociodisplay …`.
  - **ACES 1.2**: output is an *Output* colorspace (`Output - sRGB`, `Output - Rec.709`, `Output - P3-D65`), equivalent to `oiiotool --colorconvert …`.
  - Switching config re-maps the colorspaces in the table automatically (e.g. `ACEScg` ↔ `ACES - ACEScg`).
- **Reads the input colorspace from EXR metadata** (`arnold/color_space`, `colorSpace`, `oiio:ColorSpace`…). You can override it per sequence (overridden cells turn orange), copy one row's colorspace to all rows, or reset everything back to metadata.
- **Per-sequence frame range and FPS** (First / Last / FPS columns).
- **Several MOV formats in one pass.** A MOV at the input's own size is always made; you can also tick 16:9 (1920×1080), 1:1 (2048×2048), 9:16 (1080×1920) and 4:5 (1000×1250). Reformats scale to cover the frame and center-crop, with square pixels (SAR 1:1).
- **Options:** add the OCIO config to the file names (`_ACES13` / `_ACES12`), skip PNGs that already exist and are newer than the EXR, delete the PNGs when done. A live preview shows how the output files will be named.
- **Parallel conversion** of EXR frames (configurable in ⚙ Settings), with progress bar, cancel button and a log.
- **Robust PNG → MOV:** if ffmpeg can't decode some PNGs, the app logs details about the file and retries by decoding the frames with OpenImageIO and piping them to ffmpeg. Failed MOVs are not left behind as empty files.
- EXR conversion runs **inside the app** (OpenImageIO Python module), without launching any `.exe`, so antivirus software doesn't block it. The result matches `oiiotool` pixel for pixel.

## Install

1. Go to the **[Releases](https://github.com/MiltonMaguna/exr2png_mov/releases/tag/v1.3.1)** page and download `EXR2PNG_MOV_vX.Y.Z_win64.zip`.
2. Unzip it anywhere (for example, on your Desktop).
3. Double-click **`EXR2PNG_MOV.bat`**.
   - You can also drag folders, EXRs or PNGs onto the `.bat`.
   - If something fails, `EXR2PNG_MOV_debug.bat` opens the same app with a console so you can see the error.

> GitHub's green **Code → Download ZIP** button downloads **only the source code**, without Python or the tools. To use the app, download the zip from **Releases**.

Requirements: Windows 10/11, 64-bit.

## Usage

1. **OCIO (top bar):** choose **ACES 1.3** or **ACES 1.2**. The config name is shown next to it; its file path is in **⚙ Settings**.
2. **Add sequences:** drag folders / EXRs / PNGs into the window, or use **Choose files…** / **Choose folder…**.
3. **Check the table:** for each sequence, adjust **First / Last**, **FPS** and **EXR colorspace** if needed. PNG rows have no colorspace: they go straight to MOV.
4. **Output:** pick the PNG transform (Display/View for ACES 1.3, Output colorspace for ACES 1.2) and the extra **MOV formats** you want.
5. Click **Convert**. Use **Show log** to follow the details.

### Output files

Everything is written next to the source sequence:

| File | Format |
|---|---|
| `name.0001.png` | PNG, RGB 8-bit |
| `name_<width>x<height>.mov` | Same size as the input (always created) |
| `name_16_9.mov`, `name_1_1.mov`, `name_9_16.mov`, `name_4_5.mov` | Optional reformats |

MOVs are ProRes 4444 (`prores_ks`, `yuv444p10le`). With **Add OCIO to file name** the files become `name_ACES13.0001.png`, `name_ACES13_16_9.mov`, etc. PNG → MOV sequences get no suffix, since they don't go through OCIO.

### Settings (⚙)

- Path of each OCIO config (**Bundled** goes back to the one shipped in the folder). You can point the ACES 1.2 preset to the original LUT-based ACES 1.2 config if you prefer.
- Number of parallel jobs.
- Everything is saved in `settings.ini` next to the `.bat` (no Windows registry).

About the bundled ACES 1.2 config: `ocio/aces_1.2/config.ocio` is a small config compatible with the ACES 1.2 names, built with OCIO 2 BuiltinTransforms (the same ACES 1.0 RRT+ODT, without LUTs). `Output - sRGB` gives exactly the same result as `sRGB - Display / ACES 1.0 - SDR Video` in ACES 1.3.

## For developers

```
app/                  exr2png_mov.py = UI (PySide6), core.py = engine (no Qt)
ocio/                 bundled OCIO configs (ACES 1.3 and ACES 1.2)
build/                build_portable.py, make_ocio_configs.py
.github/workflows/    release.yml
```

- `python build/build_portable.py` builds `dist/EXR2PNG_MOV_vX.Y.Z_win64.zip`. It runs on Windows or Linux and downloads everything it needs from nuget.org and PyPI (Python 3.12, PySide6-Essentials, OpenImageIO, imageio-ffmpeg).
- Pushing a `vX.Y.Z` tag runs `.github/workflows/release.yml`, which builds the zip and publishes it to Releases.
- `python build/make_ocio_configs.py` regenerates the configs in `ocio/` (needs `pip install opencolorio`).
- To run from source: install `PySide6-Essentials` and `OpenImageIO` with pip, place `ffmpeg.exe` in `tools/ffmpeg/`, and run `python app/exr2png_mov.py`.

## Third-party software

The portable build redistributes Python, Qt/PySide6, OpenImageIO, FFmpeg and the ACES OCIO configs under their own licenses. See [LICENSES/README.txt](LICENSES/README.txt).

## Author

Milton Maguna - milton.maguna@gmail.com
