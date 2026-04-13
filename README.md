🚗 Automatic License Plate Recognition (ALPR) System
A computer vision system for detecting and reading vehicle license plates in real-time, built as part of my BCA in Data Science at Amrita Vishwa Vidyapeetham (2024).
The system uses YOLOv8 for vehicle and license plate detection, EasyOCR for character recognition, and includes a Flask web app for image-based inference. Three approaches were benchmarked - YOLO, SVM, and Random Forest - with YOLOv8 achieving the best overall performance.

📊 Model Comparison
MetricYOLOv8Random ForestSVMPrecision96.8%93.25%88%Recall93%85%90%F1 Score0.950.920.86
YOLOv8 outperforms both traditional ML approaches across all metrics.

🛠️ Tech Stack

Detection: YOLOv8 (Ultralytics)
OCR: EasyOCR
Tracking: SORT (Simple Online and Realtime Tracking)
Web App: Flask
Language: Python 3.8+


🔧 How It Works

Vehicle Detection — YOLOv8 (COCO-pretrained) detects vehicles in each frame
Plate Localization — A custom-trained YOLOv8 model detects license plates within vehicle bounding boxes
Preprocessing — Plate crops are converted to grayscale and thresholded
OCR — EasyOCR reads the alphanumeric text from the processed plate image
Output — Results written to CSV (for video) or displayed via Flask (for images)


📁 Project Structure
├── main.py               # Video inference pipeline
├── app.py                # Flask web application
├── util.py               # OCR helpers and CSV writer
├── visualize.py          # Result visualization
├── add_missing_data.py   # Interpolation for missed frames
├── requirements.txt      # Dependencies
├── models/
│   └── saved_model.pt    # Custom-trained license plate detector (not included — see below)
└── templates/
    ├── index.html
    └── result.html

⚙️ Setup & Installation
1. Clone the repository
bashgit clone https://github.com/YOUR_USERNAME/alpr-yolov8.git
cd alpr-yolov8
2. Install dependencies
bashpip install -r requirements.txt
3. Download required files
SORT module (required for vehicle tracking):
bashgit clone https://github.com/abewley/sort
Model weights — two .pt files are needed:

yolov8n.pt — download via from ultralytics import YOLO; YOLO('yolov8n.pt') (auto-downloads)
models/saved_model.pt — custom license plate detector, trained on the Roboflow LP dataset


🚀 Running the Project
Option A — Video inference
bashpython main.py
Processes sample.mp4 and writes results to test.csv.
Option B — Flask web app (image upload)
bashpython app.py
Visit http://127.0.0.1:5000 to upload an image and get the detected plate number.

📦 Dataset
Training data sourced from Roboflow Universe:

License Plate Recognition Dataset
22,245 training images | 1,019 test images | 2,108 validation images


📋 Requirements
ultralytics==8.0.114
easyocr==1.7.0
opencv-python==4.7.0.72
numpy==1.24.3
pandas==2.0.2
scipy==1.10.1
filterpy==1.4.5
flask

🎓 Academic Context
This project was submitted in partial fulfilment of the requirements for the Bachelor of Computer Applications in Data Science at Amrita Vishwa Vidyapeetham, Kochi Campus (May 2024), under the guidance of Anisha G.S, Faculty Associate, Department of Computer Science.

🙏 Acknowledgements

Ultralytics YOLOv8
EasyOCR
SORT by Alex Bewley
Roboflow Universe for the dataset