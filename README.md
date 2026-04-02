# 🖱️ Virtual Mouse — Hand Gesture Controlled Cursor

Control your computer's mouse cursor using just your hand — no physical mouse required. This project uses your webcam and real-time hand tracking to let you **move the cursor** and **perform clicks** with simple hand gestures.

Built with **OpenCV**, **MediaPipe**, and **PyAutoGUI**.

---

## 📸 How It Works

The application captures a live video feed from your webcam and uses Google's **MediaPipe Hands** model to detect and track 21 hand landmarks in real time. Three key landmarks are used to control the mouse:

| Landmark | ID | Role |
|---|---|---|
| **Index Finger Tip** | `8` | Primary tracking point for cursor reference |
| **Thumb Tip** | `4` | Controls cursor movement — cursor follows the thumb |
| **Middle Finger Tip** | `12` | Used together with index finger for click detection |

### Gestures

| Gesture | Action | How To Perform |
|---|---|---|
| **Move Cursor** | Moves the mouse pointer on screen | Bring your **index finger** and **thumb** close vertically (within ~400px in frame coordinates), and the cursor follows your **thumb tip** position |
| **Double Click** | Performs a double-click | Bring your **index finger** and **middle finger** tips close together horizontally (within ~30px in frame coordinates) |

### Visual Feedback

- White circles are drawn on the index finger tip, thumb tip, and middle finger tip so you can see which landmarks are being tracked.
- The webcam feed is displayed in a window titled **"Virtual Mouse"**.
- Console output prints `"Click"` or `"Moving"` with distance values for debugging.

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| [OpenCV](https://opencv.org/) (`cv2`) | Webcam capture, image processing, and display |
| [MediaPipe](https://mediapipe.dev/) (`mediapipe`) | Real-time hand landmark detection (21 points per hand) |
| [PyAutoGUI](https://pyautogui.readthedocs.io/) (`pyautogui`) | Programmatic mouse movement and click simulation |

---

## 📋 Prerequisites

Before you begin, make sure you have the following:

- **Python 3.8 – 3.11** installed (Python 3.12+ may have compatibility issues with MediaPipe)
- **A working webcam** (built-in or external USB webcam)
- **PyCharm IDE** (recommended — see [IDE Note](#-ide-note-pycharm-recommended) below)
- **Windows OS** (tested on Windows; macOS/Linux may require additional permissions for `pyautogui`)

---

## 🚀 Setup & Installation Guide

### Step 1 — Clone or Download the Project

```bash
git clone https://github.com/your-username/virtual-mouse.git
```

Or download the ZIP and extract it to a folder of your choice.

### Step 2 — Open in PyCharm

1. Open **PyCharm**.
2. Go to **File → Open** and select the `virtual-mouse` folder.
3. PyCharm will detect the project and set up the workspace.

### Step 3 — Set Up a Python Interpreter

1. Go to **File → Settings → Project: virtual-mouse → Python Interpreter**.
2. Click the ⚙️ gear icon → **Add Interpreter → Add Local Interpreter**.
3. Select **Virtualenv Environment** → **New Environment**.
4. Choose a base interpreter (Python 3.8–3.11).
5. Click **OK** to create the virtual environment.

### Step 4 — Install Dependencies

**Option A — Using PyCharm Terminal:**

1. Open PyCharm's built-in terminal (**View → Tool Windows → Terminal**, or press `` Alt+F12 ``).
2. Run:

```bash
pip install -r requirements.txt
```

**Option B — Using PyCharm's Package Manager UI:**

1. Go to **File → Settings → Project → Python Interpreter**.
2. Click the **+** button.
3. Search and install each package one by one:
   - `opencv-python`
   - `mediapipe`
   - `pyautogui`

### Step 5 — Run the Script

1. Open `Virtual Mouse.py` in the editor.
2. Right-click inside the editor → **Run 'Virtual Mouse'**.
3. Or press **Shift+F10** (default run shortcut).
4. A window titled **"Virtual Mouse"** will open showing your webcam feed.

### Step 6 — Use Your Hand!

1. Hold your hand in front of the webcam.
2. Use the gestures described above to move the cursor and click.
3. To **stop** the program, click on the "Virtual Mouse" OpenCV window and press **any key**, or close the window, or press **Ctrl+C** in the terminal.

---

## ⚠️ IDE Note: PyCharm Recommended

This project is **recommended to be run via PyCharm IDE** for the best experience. Here's why:

- **Virtual environment management**: PyCharm automatically creates and manages virtual environments, avoiding dependency conflicts.
- **Integrated terminal**: Easily install packages from within the IDE.
- **Run configurations**: PyCharm handles the run configuration for `.py` files with spaces in the filename (`Virtual Mouse.py`) seamlessly.
- **Camera permissions**: On some systems, running the script from PyCharm ensures proper webcam access permissions.

> **Running without PyCharm?** You can still run it from the command line, but note:
> - The filename has a space (`Virtual Mouse.py`), so you need to wrap it in quotes:
>   ```bash
>   python "Virtual Mouse.py"
>   ```
> - Make sure your terminal's working directory is the project folder.
> - Ensure your Python environment has all dependencies installed.

---

## 📁 Project Structure

```
virtual-mouse/
├── Virtual Mouse.py      # Main application script
├── requirements.txt      # Python dependencies
└── README.md             # This file
```

---

## 🔧 Troubleshooting

| Problem | Solution |
|---|---|
| **Webcam not detected** | Make sure no other app is using the camera. Try changing `cv2.VideoCapture(0)` to `cv2.VideoCapture(1)` if you have multiple cameras. |
| **`ModuleNotFoundError`** | Run `pip install -r requirements.txt` in your active Python environment. |
| **MediaPipe installation fails** | Use Python 3.8–3.11. MediaPipe may not support Python 3.12+. |
| **Mouse moves erratically** | Ensure good lighting and keep your hand clearly visible to the camera. |
| **`pyautogui.FailSafeException`** | PyAutoGUI has a fail-safe: moving the real mouse to the top-left corner of the screen triggers this. Avoid that corner, or add `pyautogui.FAILSAFE = False` (not recommended). |
| **Cursor doesn't move** | Make sure your index finger and thumb are both visible and relatively close vertically (within the threshold). |
| **Script runs but no window appears** | Make sure OpenCV is installed correctly (`pip install opencv-python`). Try running from PyCharm instead of the system terminal. |

---

## 🧠 How the Code Works (Technical Breakdown)

```
1. Webcam Capture
   └── cv2.VideoCapture(0) captures frames from the default camera.

2. Frame Processing
   ├── Frame is flipped horizontally (mirror effect for natural interaction).
   └── Converted from BGR to RGB for MediaPipe processing.

3. Hand Detection
   ├── MediaPipe Hands model detects hand landmarks.
   └── 21 landmarks per hand are returned with (x, y, z) coordinates.

4. Landmark Tracking
   ├── Landmark 8 (Index Finger Tip) → tracked for click reference
   ├── Landmark 4 (Thumb Tip) → tracked for cursor movement
   └── Landmark 12 (Middle Finger Tip) → tracked for click detection

5. Gesture Recognition
   ├── Click: |index_x - middle_x| < 30 → double-click triggered
   └── Move:  |index_y - thumb_y| < 400 → cursor moves to thumb position

6. Coordinate Mapping
   └── Landmark pixel positions are scaled from webcam resolution
       to screen resolution using (screen_size / frame_size * position).

7. Display
   └── Annotated frame with landmark circles is displayed in an OpenCV window.
```

---

## 🔮 Extending the Project

The code includes a comment (`#more functions can be added here according to user's needs`) indicating it's designed to be extended. Some ideas:

- **Right-click gesture** — e.g., pinch thumb and ring finger.
- **Scroll gesture** — e.g., move hand up/down with a fist.
- **Drag and drop** — hold a gesture to start dragging, release to drop.
- **Volume / brightness control** — map finger distance to system controls.
- **Multi-hand support** — use one hand for movement, the other for gestures.

---

## 📜 License

This project is open source. Feel free to use, modify, and distribute it.

---

## 🙏 Acknowledgements

- [Google MediaPipe](https://mediapipe.dev/) for the hand tracking model.
- [OpenCV](https://opencv.org/) for real-time computer vision.
- [PyAutoGUI](https://pyautogui.readthedocs.io/) for mouse automation.
