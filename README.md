# Hand Gesture-Based Desktop Control System Using Computer Vision

Control your mouse, scrolling, volume, slides, and zoom with hand gestures using nothing but a standard webcam. The system uses [MediaPipe Hands](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) to track 21 hand landmarks, classifies gestures from the finger geometry, and drives the desktop through PyAutoGUI.

> **Heads-up:** this program takes control of your mouse and keyboard. Read the [Stopping the program safely](#stopping-the-program-safely) section before the first run.

## Features

- Real-time hand tracking with MediaPipe + OpenCV
- Cursor movement with smoothing and an adjustable active area
- Click, right-click, and drag-and-drop with pinch gestures
- Scroll, volume control, slide/photo swipe, and two-hand zoom
- Lock/unlock gesture to prevent accidental actions
- Pinch detection normalized by hand size, with hysteresis (works at different distances, no flicker)

## Gestures

### One hand

| Gesture | Action |
|---|---|
| Index finger only | Move cursor |
| Pinch thumb + index (quick) | Left click |
| Pinch thumb + index (hold, then move hand) | Drag and drop |
| Pinch thumb + middle finger | Right click |
| Index + middle fingers up, move hand up/down | Scroll |
| Index + middle + ring fingers up, move hand up/down | Volume up/down |
| Open palm, swipe quickly left/right | Left/right arrow key (previous/next slide or photo) |
| Open palm, held still | Idle (no action) |
| Fist held for 1.5 s | Lock / unlock the system |

### Two hands

| Gesture | Action |
|---|---|
| Both index fingers up, move them apart/together | Zoom in/out (Ctrl + scroll) |

If two hands are visible but they are not in the zoom pose, the program does nothing. This prevents the cursor from jumping when a second hand enters the frame.

## Requirements

- Python 3.8 - 3.12 (the project uses the legacy `mp.solutions.hands` API of MediaPipe)
- A webcam
- Windows, Linux (X11), or macOS (see [Platform notes](#platform-notes))

## Installation

```bash
git clone <your-repository-url>
cd hand-gesture-desktop-control

python -m venv venv
# Windows:
venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

pip install -r requirements.txt
```

## Usage

```bash
python gesture_desktop_control_v2.py
```

| Key | Function |
|---|---|
| `q` | Quit (the camera window must be focused) |
| `h` | Show / hide the gesture legend on screen |

The purple rectangle in the camera view is the **active area**. Move your hand inside it to reach the whole screen. The HUD shows the current mode (`MOVE`, `LEFT CLICK`, `SCROLL`, `VOLUME`, `ZOOM`, `LOCKED`, ...) and the FPS.

## Optional: keep the preview window always on top (Windows)

While you control other applications, the camera preview window ends up hidden behind them. On Windows you can pin it above all other windows with the **Always On Top** utility from [Microsoft PowerToys](https://learn.microsoft.com/windows/powertoys/always-on-top). This is optional and does not change the program itself.

1. Install PowerToys (from the Microsoft Store or the PowerToys GitHub page).
2. Open **PowerToys Settings**, select **Always On Top**, and turn it on.
3. Start the program, click the camera preview window so it is the active window, then press **Win + Ctrl + T** (the default shortcut).
4. The window is now pinned above other windows, even when you select another one. By default PowerToys shows a colored border around it and plays a sound. Press the same shortcut again to unpin it.

Tips:

- **Resize the preview and move it to a screen corner.** A pinned window always stays on top, so a click made with your hand gestures can land on the preview itself if it covers the target.
- **Pin it again after every restart.** The preview is a new window each time the program starts.
- **To quit with `q`, click the preview window first** so it has focus. `Ctrl + C` in the terminal and the lock gesture work regardless of focus.
- The shortcut, the border, and the sound can be changed in the Always On Top settings of PowerToys.
- PowerToys is Windows-only.

## Stopping the program safely

PyAutoGUI's fail-safe (moving the mouse to a screen corner) is **disabled** in this program, so use one of these instead:

1. Make the lock gesture (fist held for 1.5 s) to stop all actions.
2. Press `q` while the camera window is focused.
3. Press `Ctrl + C` in the terminal that started the program.

Mouse buttons are released automatically when the hand is lost or the program exits, so a drag will not get stuck.

## Configuration

Tunable constants are at the top of `gesture_desktop_control_v2.py`:

| Parameter | Effect |
|---|---|
| `SMOOTHING` | Higher = smoother but slower cursor. Lower it (e.g. 3) if the cursor feels laggy. |
| `ACTIVE_X`, `ACTIVE_Y` | Active area of the camera frame (normalized 0-1). |
| `PINCH_ON`, `PINCH_OFF` | Pinch thresholds (hysteresis). Adjust if clicks are too hard or too easy to trigger. |
| `HOLD_TIME` | Pinch duration (seconds) after which a click becomes a drag. |
| `SCROLL_GAIN`, `SCROLL_DEADZONE` | Scroll sensitivity. Scroll units differ between Windows and macOS. |
| `VOLUME_STEP` | Hand movement per volume step. Smaller = faster volume change. |
| `SWIPE_DIST`, `SWIPE_WINDOW`, `SWIPE_COOLDOWN` | Swipe sensitivity and the delay between swipes. |
| `SWIPE_NEXT_KEY`, `SWIPE_PREV_KEY` | Keys sent on swipe (default: `right` / `left`). |
| `ZOOM_GAIN`, `ZOOM_STEP` | Zoom sensitivity. |
| `LOCK_HOLD_TIME` | How long to hold a fist to lock/unlock. |

## Tips for reliable tracking

- Use bright, even lighting. Avoid strong light (a window) behind you. Good light also reduces motion blur, which is a common cause of lost tracking.
- Keep your palm facing the camera and avoid overlapping fingers.
- Keep a moderate distance. A hand that is too close gets cropped by the frame; one that is too far gives coarse landmarks. As a reference, Sembiring et al. (2023) report that all tested gestures were detected from 20 cm to 290 cm with a webcam and MediaPipe, and none at 5 and 10 cm.
- If the FPS is stuck at about 30, the webcam or its driver is usually the limit (not the program). Better lighting often helps, because the camera shortens the exposure time and can raise its frame rate.
- Lowering `min_tracking_confidence` and using `model_complexity=0` in the `Hands(...)` call can keep tracking more stable during fast movements, at some cost in accuracy.

## Platform notes

- **Windows:** works out of the box. Volume gestures use the `volumeup` / `volumedown` keys. To keep the preview window on top, see [Optional: keep the preview window always on top](#optional-keep-the-preview-window-always-on-top-windows).
- **Linux:** use an X11 session. PyAutoGUI is often unreliable on Wayland. Volume keys generally work.
- **macOS:** grant Camera and Accessibility permissions to your terminal. Volume keys through PyAutoGUI often do not work, and scroll sensitivity needs retuning.
- Zoom uses Ctrl + scroll, so it only works in applications that support it (browsers, PDF viewers, image editors, ...).

## Known limitations

- Gestures are classified with geometric rules (finger up/down and pinch distance), not a trained model. Unusual hand rotations or heavily overlapping fingers can cause misclassification.
- A single hand is used for control; a second hand in view disables single-hand actions unless it forms the zoom pose.
- Performance depends heavily on the camera, lighting, and background.

## Project structure

```
hand-gesture-desktop-control/
├── gesture_desktop_control_v2.py   # main program
├── requirements.txt
├── README.md
└── .gitignore
```

## References

- Zhang, F., Bazarevsky, V., Vakunov, A., Tkachenka, A., Sung, G., Chang, C.-L., & Grundmann, M. (2020). *MediaPipe Hands: On-device real-time hand tracking*. arXiv:2006.10214.
- Sembiring, J., Susilowati, V., Reinard, V., & Wulandari, M. (2023). Evaluasi jarak deteksi antara gestur tangan dan kamera webcam dengan metode MediaPipe. *Jurnal INTRO (Informatika dan Teknik Elektro), 2*(2).
