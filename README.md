# Smart-occupancy-Monitoring-system
A Python-based real-time people detection, tracking, and occupancy monitoring system.
This project uses YOLOv8 for person detection and utilities like cvzone for line-crossing–based entry/exit counting.
The system maintains live occupancy, logs data, and supports emergency monitoring.

🚀 Features
1-Real-time person detection (YOLOv8)
2-Entry/Exit line crossing detection
3-Live inside count tracking
4-CSV-based logging
5-Time-based tracking using datetime
6-Graph plotting using matplotlib
7-Works with webcam/IP camera

▶️ How It Works
1-Camera frame is captured using OpenCV
2-YOLOv8 detects all persons in the frame
3-System checks if a detected person crosses the entry/exit line
4-Uses internal counters to update the inside occupancy
5-Logs data into a CSV file
6-Matplotlib can be used to generate daily/weekly plots

