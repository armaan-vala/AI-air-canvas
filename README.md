# 🎨 AI Air Canvas with MediaPipe 🎨

![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-Power!-blueviolet)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Google-orange.svg)

A Python application that uses Google's MediaPipe to track your hand and turn it into a virtual drawing tool. Draw in the air with just your index finger!

---

## 🎥 Project Demo

This demo shows the hand tracking in action. The app tracks the index finger to draw, and pinching your index finger and thumb together lets you move the cursor without drawing.

<p align="center">
  <img src="assets/hand_tracking_output.gif">
</p>

---

## ✨ Key Features

- **Real-Time Hand Tracking**: Uses MediaPipe to find 21 landmarks on your hand.
- **Gesture Control**:
    - **Draw Mode**: Hold your index finger up to draw.
    - **Move Mode**: Pinch your index finger and thumb together to move the cursor without drawing.
- **Interactive UI**: On-screen buttons (drawn with OpenCV) to:
    - `CLEAR` the canvas.
    - `SAVE` the drawing as a PNG.
    - `COLOR` pick a new brush color.
- **Brush Size**: Use the `+` and `-` keys to change your brush thickness.
- **Output Video**: Automatically saves the "Tracking" window as an `.avi` file for review.

## 🛠️ Tech Stack

- **Language**: Python
- **Computer Vision**: OpenCV
- **Hand Tracking**: MediaPipe
- **GUI (for Color Picker)**: Tkinter

## ⚙️ How It Works

1.  **Get Frame**: The script reads a video file frame by frame (and loops it).
2.  **Find Hand**: MediaPipe processes the frame and finds the hand landmarks.
3.  **Check Gesture**: The script calculates the distance between the index finger tip and the thumb tip.
    - If the distance is **large** (`drawing_enabled = True`), it adds the finger's (x, y) coordinates to a list.
    - If the distance is **small** (pinched), it stops drawing, allowing you to move the cursor.
4.  **Draw UI**: OpenCV is used to draw the `CLEAR`, `COLOR`, and `SAVE` buttons on the frame.
5.  **Draw Lines**: The script draws lines on two canvases:
    - A `temp_canvas` (what you see)
    - A `persistent_canvas` (which stores the final drawing to be saved).
6.  **Display & Save**: The final annotated frame is shown in the "Tracking" window and written to an output video file.



