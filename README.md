# 😊 Smile Detection using OpenCV

A real-time smile detection project built with Python and OpenCV using Haar Cascade classifiers.

This project detects:
- Faces
- Smiles

using your webcam in real time.

---

# 📸 Features

- Real-time webcam detection
- Face detection with blue rectangle
- Smile detection with green rectangle
- Lightweight and beginner-friendly
- Built using OpenCV Haar Cascades

---

# 🛠️ Technologies Used

- Python
- OpenCV

---

# 📂 Project Structure

```bash
SmileDetection/
│
├── smile_detect.py
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

## 1. Clone the repository

```bash
git clone https://github.com/theintnaychi71/SmileDetection.git
```

## 2. Navigate into the project folder

```bash
cd SmileDetection
```

## 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Project

```bash
python smile_detect.py
```

Press:

```text
q
```

to quit the application.

---

# 🧠 How It Works

The project uses Haar Cascade classifiers provided by OpenCV.

### Detection Flow

1. Access webcam
2. Capture video frames
3. Convert frame to grayscale
4. Detect faces
5. Detect smiles inside face region
6. Draw rectangles around detections
7. Display real-time output

---

# 📌 Output

- Blue rectangle → Face detected
- Green rectangle → Smile detected

---

# 📦 Requirements

- Python 3.x
- Webcam
- OpenCV

---

# 🚀 Future Improvements

- Emotion detection using Deep Learning
- Eye detection
- Face recognition
- Smile percentage confidence
- GUI interface

---

# 📄 License

This project is open-source and free to use.