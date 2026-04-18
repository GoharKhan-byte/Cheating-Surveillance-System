📽️ Project Overview
This system is designed to automate the monitoring of examinations to ensure a fair testing environment. Using YOLOv8, the system analyzes a live camera feed to detect common cheating behaviors and unauthorized objects in real-time.

✨ Core Detection Features
The system is built to flag the following specific behaviors:

Mobile Phone Detection: Real-time identification of mobile devices being used during the session.

Multi-Face Presence: Detects if more than one person is in the frame, preventing external assistance.

Face/Head Movement Tracking: Monitors significant head movements or gaze shifts away from the exam interface.

Prohibited Items: Scans for physical notes, books, or smartwatches.

Activity Logging: Automatically generates a timestamped report of all flagged incidents.

⚙️ Technical Specifications
Model Architecture: YOLOv8 (trained for 50 epochs on a custom dataset of 1,500 images).

Tracking: Integrated with DeepSORT / ByteTrack to maintain consistent ID tracking of the examinee.

Performance: Optimized for 15–30 FPS to ensure smooth real-time monitoring on standard hardware.

Interface: A dynamic Streamlit Dashboard for proctors to view live alerts and historical logs.

🚀 Getting Started
Clone the Repo:

Bash
git clone https://github.com/your-username/cheating-detection-system.git
Install Requirements:

Bash
pip install -r requirements.txt
Launch the System:

Bash
streamlit run main.py
🛠️ Folder Structure
Plaintext
├── data/               # Annotated dataset (Label Studio)
├── models/             # Exported .pt (YOLOv8) weights
├── src/
│   ├── detection.py    # Core YOLO inference logic
│   ├── tracking.py     # DeepSORT/ByteTrack implementation
│   └── logger.py       # Timestamped violation logging
├── app.py              # Streamlit dashboard interface
└── requirements.txt    # Project dependencies
