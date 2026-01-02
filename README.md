# 🔫 AI-Based Weapon Detection System

An **AI-powered weapon detection system** that uses computer vision and deep learning to detect weapons (guns) in real-time from video feeds. The system processes camera or video input, identifies weapons using a trained YOLO model, and highlights detected threats with bounding boxes while saving the output video.

---

## ✨ Features

- 🎥 Camera / video-based weapon detection
- 🧠 **YOLO-based deep learning model** for gun detection
- 🚨 Real-time threat highlighting with bounding boxes
- 🎯 Confidence-based detection filtering
- 📹 Output video generation with detections
- ⚡ Lightweight and easy to deploy

---

## 🗂️ Project Structure

```
AI-Based-Weapon-Detection-System/
│
├── gun.py                     # Main weapon detection script
├── gun.pt                     # Trained YOLO model for gun detection
├── gun.mp4                    # Input video file
├── outputs/                   # Folder containing output videos
└── README.md                  # Project documentation
```

---

## 🛠️ Technologies Used

- **Python 3.x**
- **OpenCV** – video processing & visualization
- **Ultralytics YOLO** – object detection
- **NumPy** – numerical operations

---

## ⚙️ Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/AI-Based-Weapon-Detection-System.git
cd AI-Based-Weapon-Detection-System
```

### 2️⃣ Create Virtual Environment (Recommended)
```bash
python -m venv venv
source venv/binactivate   # Linux / Mac
venv\Scripts\activate     # Windows
```

### 3️⃣ Install Dependencies
```bash
pip install opencv-python ultralytics numpy
```

> ⚠️ Ensure the trained model file **`gun.pt`** is present in the project directory.

---

## ▶️ How to Run

```bash
python gun.py
```

### Notes:
- Update `gun.mp4` path to use a webcam (`0`) if required
- Detection results are displayed live
- Output video is saved automatically

---

## 🖼️ Detection Workflow

```
Video Feed → YOLO Weapon Detection → Bounding Box Drawing → Output Video Generation
```

---

## 🚀 Future Enhancements

- Multi-weapon detection (knife, rifle, etc.)
- Real-time alert notifications (email / SMS / app)
- CCTV & IP camera integration
- Cloud-based monitoring dashboard
- Face + weapon correlation for threat assessment

---

## 👩‍💻 Author

**Sangareshwari A**  
AI Engineer | Computer Vision | Surveillance & Security Systems

---

## ⭐ Support

If you like this project, please ⭐ star the repository!

---

## 📜 License

This project is intended for **educational, research, and safety-focused prototyping**.
