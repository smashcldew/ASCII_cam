# ASCII_cam

[繁體中文](README.md) | English

Turn your camera stream into ASCII art

Current version: **v1.0.0**

Converts webcam video into ASCII characters in real time. Watch it in a preview window, or send it to a **virtual camera** and use it in Discord, Google Meet, OBS and other video apps.

## How it works

```
Camera → shrink and convert to greyscale → brightness to character → draw characters as an image → preview / virtual camera
```

1. Each frame is shrunk to `columns × rows`, where one pixel stands for one character cell.
2. It is converted to greyscale, and brightness picks a character from ` .:-=+*#%@` (brighter means denser).
3. Every character is drawn once in advance as a small tile (glyph). NumPy then looks up the tiles and assembles the whole image in one pass, about 10 ms per 1280×720 frame.
4. In colour mode, greyscale only decides which character to use. The colour comes from the shrunken original frame.

## Quick start (Windows, recommended)

No need to deal with Python, pip or PATH yourself:

1. Download or copy the whole `ASCII_cam` folder (an internet connection is required).
2. Double-click **`install.bat`**. It will:
   - Look for Python, and install Python 3.12 with winget if there is none (close the window afterwards and run `install.bat` again).
   - Create a separate environment, `.venv`, in the folder, leaving other Python installations untouched.
   - Install the packages in `requirements.txt`.
   - Check for OBS Studio and offer to install it (skip this if you only want the preview window).
3. Double-click **`run.bat`** and choose a mode: preview, preview with virtual camera, or preview with virtual camera in colour.
4. In Discord, Meet or another app, choose **OBS Virtual Camera** as the camera.

`run.bat` also accepts options directly:

```bat
run.bat --vcam --color --cam 1
```

### Troubleshooting

- **Packages fail to install, no matching version found**: usually Python is too new and opencv or pyvirtualcam has no build for it yet. Install Python 3.12, delete `.venv` in the folder and run `install.bat` again.
- **The window flashes and closes**: right-click an empty area in the folder, open a terminal and type `install.bat` to see the full error message.
- **No winget**: install Python from [python.org](https://www.python.org/downloads/) and make sure to tick `Add python.exe to PATH`.
- **Updating**: replace `ascii_cam.py` with the new version. If `requirements.txt` changed, run `install.bat` again.

## Manual installation

If you already know Python:

```bash
pip install -r requirements.txt
```

The virtual camera requires [OBS Studio](https://obsproject.com/). `pyvirtualcam` outputs through its built-in OBS Virtual Camera driver, and OBS itself does not need to be running.

## Usage

```bash
python ascii_cam.py                 # preview window only
python ascii_cam.py --vcam          # also output to the virtual camera
python ascii_cam.py --vcam --color  # coloured characters
python ascii_cam.py --cam 1         # use the second camera
```

| Option | Description |
| --- | --- |
| `--cam N` | Camera number, 0 by default |
| `--vcam` | Output to the virtual camera |
| `--color` | Coloured characters |
| `--invert` | Swap light and dark |
| `--no-preview` | Do not open the preview window |

Keys in the preview window: `q` quits, `c` toggles colour, `i` swaps light and dark.

Choose **OBS Virtual Camera** in your video app to see the ASCII picture.

## Adjustments

- Character size: change `CELL_W, CELL_H` (default `8, 12`). Smaller values give finer characters and a clearer picture.
- Character set: change `CHARS`, ordered from dark to light.
- Output resolution: change `OUT_W, OUT_H` (default 1280×720).

## Notes

- A physical camera can only be used by one program at a time, so choose the virtual camera in your video app, not the original one.
- If the camera does not open, try `--cam 1`.
