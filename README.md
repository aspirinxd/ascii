# ASCII

Play any local video as colored ASCII art in your terminal.

## Linux

### Step 1: Install the requirements

Arch Linux:

```bash
sudo pacman -Syu --needed git python python-opencv python-numpy
```

Ubuntu / Debian:

```bash
sudo apt update
sudo apt install git python3 python3-opencv python3-numpy
```

### Step 2: Download the project

```bash
git clone https://github.com/asprinxd/ascii
cd ascii
```

### Step 3: Play a video

On Arch:

```bash
python ascii.py /path/to/video.mp4 --speed 1
```

On Ubuntu / Debian, use `python3` instead of `python`.

## Windows

### Step 1: Install the requirements

1. Install [Python](https://www.python.org/downloads/). Tick **Add Python to PATH** if the installer shows it.
2. Install [Git](https://git-scm.com/downloads).
3. Open **Windows Terminal** (close and reopen it if it was already open).

### Step 2: Download the project

```bat
git clone https://github.com/asprinxd/ascii
cd ascii
```

### Step 3: Install the libraries

```bat
py -m pip install opencv-python numpy
```

### Step 4: Play a video

```bat
py ascii.py "C:\path\to\video.mp4" --speed 1
```

## Tips

- Make the terminal full screen and reduce the font size for more detail.
- Press `Ctrl+C` to stop.
- If you give no path, the script plays `video.mp4` from its own folder.
- Audio is not played.

## Options

| Option | Description |
| --- | --- |
| `--speed 1` | Playback speed (default: 0.5) |
| `--width 120` | Maximum number of columns |
| `--fill` | Crop the video to fill the terminal |
| `--mono` | Disable colors |
| `--invert` | For light terminal backgrounds |
| `--chars " .:#@"` | Characters from dark to bright |
| `--aspect 2` | Font cell height divided by width |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Cannot read video` | Check the file path and name |
| `No module named 'cv2'` | Install the libraries again (see the steps above) |
| Picture looks broken on Windows | Use Windows Terminal |
