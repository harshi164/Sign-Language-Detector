# Sign-Language-Detector
Real-time hand gesture recognition system that converts ASL-inspired signs into text using MediaPipe, OpenCV, and Gradio.
# Hand Gesture → Text (Real-Time ASL Recognition)

A real-time hand gesture recognition system that converts ASL-inspired hand signs into text using your webcam.

Built using MediaPipe, OpenCV, and Gradio, this project detects hand landmarks and classifies gestures into letters with high responsiveness.

---

## Features

* Real-time hand tracking via webcam
* Converts gestures into text instantly
* Rule-based gesture classification
* Smooth predictions using temporal filtering
* Supports multiple ASL-inspired letters

---

## Supported Letters

A B C D E F G H I K L O R T U V W X Y

---

## Tech Stack

* Python
* MediaPipe (hand landmark detection)
* OpenCV (image processing)
* Gradio (UI + streaming)
* NumPy

---

## How to Run

### 1. Clone the repo

```bash
git clone https://github.com/harshi164/Movie-recommender-ai.git
cd Movie-recommender-ai
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the app

```bash
python app.py
```

---

## Demo

(Add screenshots or screen recordings here)

---

## How It Works

1. Webcam captures live frames
2. MediaPipe extracts 21 hand landmarks
3. Features like angles and distances are computed
4. A rule-based classifier maps gestures to letters
5. Temporal smoothing improves stability
6. Output text is displayed in real-time

---

## Future Improvements

* Add full ASL alphabet
* Train ML model for better accuracy
* Add word prediction / autocomplete
* Mobile app integration

---

## Contributing

Pull requests are welcome. Feel free to improve gesture accuracy or UI.

---

## If you like this project

Give it a star — it helps a lot.
