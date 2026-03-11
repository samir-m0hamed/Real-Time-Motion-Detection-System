# Burglar-Guard: Real-Time Motion Detection System

**Burglar-Guard** is a lightweight computer vision–based security system designed to detect unauthorized motion in real-time video streams. Built using **Python** and **OpenCV**, the system analyzes temporal frame differences to identify movement, highlight intruders with bounding boxes, and automatically capture evidence frames whenever suspicious activity is detected.

This project demonstrates an efficient implementation of **classical motion detection techniques in computer vision**, making it suitable for lightweight surveillance systems that do not require heavy deep learning models.

---

## 🚀 Key Features

### Motion Detection via Frame Differencing
The system detects movement by computing the **absolute difference between sequential frames**, allowing it to isolate dynamic regions in the video feed.

### Noise Reduction and Smart Filtering
To prevent false alarms caused by minor changes or noise, the system applies:

- **Binary Thresholding (`cv2.threshold`)**
- **Contour Area Filtering**

Only contours with an area greater than **250 pixels** are considered valid motion events.

### Real-Time Burglar Alerts
When significant motion is detected, the system overlays a **"Burglar Alert" notification** on the video stream to instantly indicate a potential intrusion.

### Intruder Visualization
Detected moving objects are highlighted using **green bounding boxes**, making it easier to track suspicious activity within the frame.

### Automated Evidence Capture
Whenever motion is detected, the system automatically **captures and saves the frame as a `.jpg` image**, providing visual evidence of the event.

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Programming Language | Python |
| Computer Vision Library | OpenCV (`cv2`) |
| Motion Detection Method | Frame Differencing |
| Object Localization | Contour Detection |

---

## 📖 System Workflow

1. **Frame Acquisition**  
   The system continuously captures frames from a video source (camera or video file).

2. **Preprocessing**  
   Each frame is converted to **grayscale**, reducing computational complexity and simplifying motion detection.

3. **Temporal Frame Comparison**  
   The current frame is compared with a previous frame (based on a defined temporal gap) using **absolute frame differencing**.

4. **Binary Thresholding**  
   The resulting difference image is converted into a **binary mask**, highlighting regions where significant changes occurred.

5. **Contour Detection**  
   Contours are extracted from the binary image. If a contour's area exceeds **250 pixels**, it is classified as motion.

6. **Alert and Visualization**  
   - A **"Burglar Alert"** message is displayed on the frame.  
   - **Bounding boxes** are drawn around detected moving objects.

7. **Evidence Storage**  
   Frames containing detected motion are automatically **saved as `.jpg` images** for later inspection.

---

👤 Author

**Samir Mohamed**
Computer Vision Enthusiast
