# 🚨 Real-Time Motion Detection System

Lightweight computer vision–based security system designed to detect unauthorized motion in real-time video streams.  
The system leverages **classical OpenCV techniques** to analyze temporal frame differences, detect movement, highlight intruders with bounding boxes, and automatically capture evidence frames whenever suspicious activity occurs.

This project demonstrates an efficient **motion detection pipeline** suitable for lightweight surveillance systems without requiring deep learning models.

---

# 🚀 Features

- ### Motion Detection
      Detects motion by computing the **absolute difference between consecutive frames**, allowing the system to isolate dynamic regions in the video stream.

- ### Noise Reduction
      Reduces false positives by applying:

  - **Binary Thresholding (`cv2.threshold`)**
  - **Contour Area Filtering**

      Only contours with an area greater than **250 pixels** are considered valid motion events.

- ### Real-Time Alerts
      Displays a **"Burglar Alert" notification** directly on the video feed whenever significant motion is detected.

- ### Intruder Visualization
      Highlights moving objects using **green bounding boxes**, enabling clear visualization and tracking.

- ### Evidence Capture
      Automatically **saves frames as `.jpg` images** whenever motion is detected to preserve visual evidence.

---

# 🛠️ Tech Stack

| Component | Technology |
|----------|-------------|
| Programming Language | Python |
| Computer Vision Library | OpenCV (`cv2`) |
| Motion Detection Technique | Frame Differencing |
| Object Detection Method | Contour Detection |

---

# ⚙️ System Workflow

### 1️⃣ Frame Acquisition
The system continuously captures frames from a **camera or video stream**.

### 2️⃣ Preprocessing
Each frame is converted to **grayscale** to simplify processing and reduce computational cost.

### 3️⃣ Temporal Frame Comparison
The current frame is compared with a previous frame using **absolute frame differencing**.

### 4️⃣ Thresholding
The difference image is converted into a **binary mask** that highlights areas of change.

### 5️⃣ Contour Detection
Contours are extracted from the binary mask.  
If a contour area **exceeds 250 pixels**, it is considered motion.

### 6️⃣ Alert & Visualization
When motion is detected:

- A **Burglar Alert message** appears on the frame.
- **Bounding boxes** are drawn around the detected object.

### 7️⃣ Evidence Storage
Frames containing motion are automatically **saved as `.jpg` images** for later review.

---

👤 Author

**Samir Mohamed**
Computer Vision Enthusiast
