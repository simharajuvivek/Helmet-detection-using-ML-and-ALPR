# Helmet-detection-using-ML-and-ALPR
Helmet detection using Machine Learning and Automatic License Plate Recognition



---

# 🚦 Helmet Detection using ML and ALPR 🏍️

## 📌 Overview

This project is a **Helmet Detection System** that uses **Machine Learning and Deep Learning** techniques to identify whether a motorcycle rider is wearing a helmet.

If a rider is not wearing a helmet, the system automatically detects the **license plate** and extracts the number using **OCR (Optical Character Recognition)**.

This system helps in **automating traffic rule enforcement** and improving road safety.

---

## ❗ Problem Statement

Manual monitoring of helmet violations is inefficient and time-consuming. Traffic authorities cannot continuously monitor all roads effectively.

This project automates helmet detection and license plate recognition using AI, reducing human effort and improving enforcement accuracy.

---

## 🎯 Features

* 🛡️ Detects whether a rider is wearing a helmet
* 📸 Detects motorbike and rider using object detection
* 🔢 Extracts license plate number using OCR
* ⚡ Works on both images and videos
* 🖥️ Simple GUI interface using Tkinter
* 🚦 Can be extended for real-time traffic monitoring

---

## 🧠 Tech Stack

* **Programming Language:** Python
* **Computer Vision:** OpenCV
* **Deep Learning:** YOLOv3, CNN
* **OCR:** pytesseract
* **Libraries:** NumPy, Pandas
* **GUI:** Tkinter

---

## ⚙️ How it Works

1. Input image or video is provided
2. YOLO model detects motorbike and rider
3. CNN model checks helmet presence
4. If helmet is not detected:
   → License plate is extracted
   → OCR is applied to read text
5. Output is displayed with detection results

---

## 📂 Project Structure

```bash
Helmet-detection-using-ML-and-ALPR/
│
├── Models/                # Trained models (YOLO + CNN)
├── bikes/                 # Sample images
│
├── HelmetDetection.py     # Main GUI application
├── yolo.py                # YOLO detection script
├── yoloDetection.py       # Helper functions
│
├── run.bat                # Run project quickly
├── SCREENS.docx           # Output screenshots
├── README.md              # Documentation
```

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/simharajuvivek/Helmet-detection-using-ML-and-ALPR.git
cd Helmet-detection-using-ML-and-ALPR
```

---

### 2️⃣ Install dependencies

```bash
pip install numpy opencv-python pandas pytesseract keras tensorflow
```

---

### 3️⃣ Install Tesseract OCR

* Download from official website
* Add it to system PATH

Example (Windows):

```bash
C:\Program Files\Tesseract-OCR\tesseract.exe
```

---

## ▶️ How to Run

### 🔹 Run GUI

```bash
python HelmetDetection.py
```

---

### 🔹 Run using YOLO

For image:

```bash
python yolo.py image input.jpg
```

For video:

```bash
python yolo.py video input.mp4
```

---

### 🔹 Run using batch file

```bash
run.bat
```

---

## 📊 Performance

* Helmet detection accuracy: ~85–90%
* OCR accuracy: ~80–85%
* Works in real-time conditions

---

## 📊 Output

* Detects bike and rider
* Identifies helmet presence
* If helmet not detected:

  * Extracts number plate
  * Displays recognized text

---

## 📸 Screenshots

Refer to:

```
SCREENS.docx
```

---

## 🏆 Use Cases

* Traffic monitoring systems
* Smart city surveillance
* Law enforcement automation
* Road safety improvement

---

## ⚠️ Limitations

* Limited dataset
* Accuracy may decrease in low lighting
* Multiple riders may affect detection

---

## 🔮 Future Enhancements

* Upgrade to **YOLOv8**
* Real-time CCTV integration
* Cloud storage for violation data
* Mobile app (Flutter) integration

---

## 🌟 Benefits

* Improves road safety
* Reduces manual monitoring
* Automates traffic enforcement
* Saves time and effort

---

## 👨‍💻 Author

**Vivek Simharaju**
GitHub: [https://github.com/simharajuvivek](https://github.com/simharajuvivek)

---

