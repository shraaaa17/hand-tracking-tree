# 🎄 Gesture-Controlled Christmas Tree

An interactive web animation where you decorate a Christmas tree using only hand gestures in front of your webcam. Show an open palm and floating sparkles come together into a tree. Swirl your finger to switch on twinkling lights, pinch to hang ornaments, and make a fist to put a glowing star on top while snow falls.

Built with HTML, JavaScript and the Canvas API, with real-time hand tracking from [MediaPipe](https://developers.google.com/mediapipe).

---

## ✋ Gestures

| Gesture | What it does |
|---|---|
| 🖐️ Open palm (hold it up) | Gathers the sparkles into a Christmas tree |
| ☝️ Point with your index finger and swirl in circles | Switches on the lights (about 2 full circles lights the whole tree) |
| 🤏 Pinch (thumb + index finger together) | Hangs an ornament where your finger is |
| ✊ Fist | Adds the star on top, starts the snow and shows "Merry Christmas" |

Click **Start over** to reset the tree.

---

## 📋 Requirements

- A computer with a **webcam**
- A modern browser (**Google Chrome** or **Microsoft Edge** recommended)
- An **internet connection** (the hand-tracking model loads online)
- *(Optional)* **Python 3**, to run a small local server

---

## 🚀 How to run

### Option 1: Open the file directly (quickest)

1. Download `gesture-christmas-tree.html`.
2. Double-click it to open it in Chrome.
3. Click **Allow** when the browser asks for camera access.
4. Wait a few seconds for hand tracking to load, then raise your open palm.

### Option 2: Run a local server (use this if the camera doesn't start)

Some browsers block the camera on files opened directly. A local server fixes this.

1. Open a terminal (Command Prompt / PowerShell on Windows) in the folder that contains the file.
2. Run:
   ```bash
   python -m http.server 8000
   ```
   On some systems you may need `python3` instead of `python`.
3. Open your browser and go to:
   ```
   http://localhost:8000/gesture-christmas-tree.html
   ```
4. Allow camera access and start making gestures.

To stop the server, press `Ctrl + C` in the terminal.

---

## 🖱️ No webcam? Use the mouse

If the camera or hand tracking can't load, the project switches to mouse controls:

| Control | Action |
|---|---|
| Hold **F** | Grow the tree |
| Click and drag in circles | Turn on the lights |
| Click | Hang an ornament |
| Press **S** | Add the star and snow |

---

## 💡 Tips for best tracking

- Sit in a **well-lit room** with light falling on your hand.
- Keep your hand about **40–70 cm** from the camera.
- Use **one hand** at a time, with your palm facing the camera.
- Hold the open palm and fist gestures steady for a moment.
- Make slow, clear circles when swirling for the lights.

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Camera doesn't turn on | Use Option 2 (local server) and check that camera permission is allowed in the browser's address bar |
| "Hand tracking unavailable" message | Check your internet connection and refresh the page |
| Gestures not recognised | Improve the lighting, move your hand closer, and keep your fingers clearly spread or closed |
| Animation is slow | Close other tabs or apps that are using the camera or a lot of memory |

---

## 📁 Project structure

```
gesture-christmas-tree/
├── gesture-christmas-tree.html   # Everything: layout, styles, animation and hand tracking
└── README.md                     # This file
```

---

## 🧰 Built with

- **HTML5 Canvas** for the particle tree, lights, ornaments and snow
- **JavaScript** for animation and gesture logic
- **MediaPipe Hand Landmarker** for real-time hand tracking in the browser

---

🎅 Merry Christmas and happy coding!
