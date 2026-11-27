# 🌸 Pointillism Flower

A generative pointillist art experiment in Python that simulates the complete lifecycle of a blooming flower — sprouting from textured soil, opening in multi-layered petal arrangements, emitting glowing aura particles, and gradually wilting over time.

![Flower Stages](flower_stages.png)

## ✨ Features

- **Procedural Pointillism:** Renders soil, stem, leaves, and petals using tens of thousands of dynamic point particles rather than solid fills.
- **Keyframe-Driven Lifecycle:** Smoothly interpolates through distinct biological phases — soil disturbance → stem elongation → leaf unfurling → full blossom → gradual decay.
- **Bézier Curves & 3D Projections:** Uses parametric cubic Bézier curves for the stem and projects layered 3D petal geometries with depth sorting and wind sway.
- **Atmospheric FX & Aura:** Features orbital energy rings, pulsing stamens, soft halos, and fluttering petal particles that detach upon wilting.
- **Interactive GUI & Batch Exporters:** Interactive Tkinter window with keyboard controls, plus headless flags to export PNG stage strips, animated GIF, or MP4 video.

---

## 🚀 How to Run (Step-by-Step)

### Step 1: Install Python

You need **Python 3.8 or higher** installed on your system.

| OS | How to Install |
|----|---------------|
| **Windows** | Download from [python.org/downloads](https://www.python.org/downloads/). During installation, **check the box** ✅ that says **"Add Python to PATH"**. |
| **macOS** | Open Terminal and run: `brew install python3` (requires [Homebrew](https://brew.sh)). Or download from [python.org](https://www.python.org/downloads/). |
| **Linux (Ubuntu/Debian)** | Open Terminal and run: `sudo apt update && sudo apt install python3 python3-pip python3-tk` |
| **Linux (Fedora)** | Open Terminal and run: `sudo dnf install python3 python3-pip python3-tkinter` |

**Verify Python is installed:**
```bash
python --version
```
> If this shows "not found", try `python3 --version` instead. Use `python3` in place of `python` for all commands below.

---

### Step 2: Download This Project

**Option A — Download ZIP (easiest):**
1. Click the green **"< > Code"** button at the top of this page.
2. Click **"Download ZIP"**.
3. Extract the ZIP file to any folder on your computer (e.g., your Desktop).

**Option B — Clone with Git (if you have Git installed):**
```bash
git clone https://github.com/dipanr705-12/pointillism-flower.git
cd pointillism-flower
```

---

### Step 3: Open a Terminal in the Project Folder

| OS | How to Open |
|----|------------|
| **Windows** | Open the extracted folder in File Explorer → click the address bar → type `cmd` and press Enter. |
| **macOS** | Open Terminal → type `cd ` (with a space) → drag-and-drop the project folder into Terminal → press Enter. |
| **Linux** | Right-click inside the project folder → "Open Terminal Here". |

---

### Step 4: Install Required Libraries

Run this command in the terminal:

```bash
pip install numpy pillow
```

> **Note:** If `pip` is not found, try `pip3 install numpy pillow` instead.

> **Linux users:** If you get a Tkinter error later, make sure `python3-tk` is installed (see Step 1).

---

### Step 5: Run the Flower!

#### 🖥️ Interactive Live Viewer (Recommended)

```bash
python flow.py
```

This opens a window showing the flower blooming in real-time!

**Keyboard Controls:**
| Key | Action |
|-----|--------|
| `Space` | Pause / Resume the animation |
| `R` | Restart from the beginning |
| `S` | Save current frame as `flower_frame.png` |
| `Esc` | Close the window |

---

#### 📸 Save as PNG Images

```bash
python flow.py --png
```

This saves 5 stage images (`flower_1.png` to `flower_5.png`) and a combined strip (`flower_stages.png`) in the same folder.

---

#### 🎞️ Save as Animated GIF

```bash
python flow.py --gif
```

This creates `flower.gif` — an animated GIF of the full bloom cycle.

---

#### 🎬 Save as MP4 Video (1080×1920, 9:16 Reel)

```bash
pip install imageio imageio-ffmpeg
python flow.py --video
```

This creates `flower_reel.mp4` — a vertical video perfect for Instagram/YouTube Reels.

---

#### 🔁 Save as Seamless Looping Video

```bash
pip install imageio imageio-ffmpeg
python flow.py --loop
```

This creates `flower_reel_loop.mp4` — a 20-second seamless loop (bloom → wilt → regrow → bloom).

---

## 🛠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| `python` is not recognized | Use `python3` instead of `python`. On Windows, reinstall Python and check **"Add to PATH"**. |
| `pip` is not recognized | Use `pip3` instead, or run `python -m pip install numpy pillow`. |
| `ModuleNotFoundError: No module named 'numpy'` | Run `pip install numpy pillow` again. |
| `ModuleNotFoundError: No module named 'tkinter'` | **Linux:** `sudo apt install python3-tk`. **macOS/Windows:** Reinstall Python (Tkinter is included by default). |
| `ModuleNotFoundError: No module named 'imageio'` | Run `pip install imageio imageio-ffmpeg` (only needed for `--video` and `--loop`). |
| Window opens but is blank/black | Wait a few seconds — the first frame takes a moment to render. |
| Video export is very slow | This is normal. It renders each frame at 1080×1920. A progress counter is shown in the terminal. |

---

## 📋 Requirements Summary

| Library | Required For | Install Command |
|---------|-------------|-----------------|
| `numpy` | All modes | `pip install numpy` |
| `pillow` | All modes | `pip install pillow` |
| `tkinter` | Interactive viewer (default) | Comes with Python (Linux: `apt install python3-tk`) |
| `imageio` + `imageio-ffmpeg` | `--video` and `--loop` only | `pip install imageio imageio-ffmpeg` |

---

## 🎨 Theme

- **Color Palette:** Cosmic Blue
- **Aspect Ratio:** 9:16 (vertical/portrait)
- **Art Style:** Pointillism / Generative Art

---

Made with ❤️ Dipan Roy
