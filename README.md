# 🔍 Smart Occupancy Monitoring System (SOMS)

A Python-based real-time **people detection, tracking, and occupancy monitoring** system.  
This project uses **YOLOv8** for person detection and utilities like **cvzone** for line-crossing–based entry/exit counting.  
The system maintains live occupancy, logs data, and supports emergency monitoring.

---

## 🚀 Features
- Real-time **person detection** (YOLOv8)  
- Entry/Exit **line crossing detection**  
- Live **inside count** tracking  
- CSV-based logging  
- Time-based tracking using datetime  
- Graph plotting using matplotlib  
- Works with webcam/IP camera  

## ▶️ How It Works

1. **Frame Capture**  
   The system captures video frames using **OpenCV** from a webcam or IP camera.

2. **Person Detection (YOLOv8)**  
   Each frame is passed through the **YOLOv8 model**, which detects all persons in real time.

3. **Line Crossing Check (cvzone)**  
   The detected bounding boxes are checked against a predefined **entry/exit line** using cvzone utilities.

4. **Occupancy Counting**  
   - If a person crosses the line in one direction → **Entry count increases**  
   - If they cross in the opposite direction → **Exit count increases**  
   - The system updates the **live inside occupancy** accordingly.

5. **Logging**  
   All events, counts, and timestamps are saved into a **CSV log file** for future analysis.

6. **Graph Generation (Matplotlib)**  
   Logged data can be visualized as **daily or weekly charts** using matplotlib.
