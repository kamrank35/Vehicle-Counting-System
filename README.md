# Vehicle Counting System

An AI-powered vehicle detection and counting system using **YOLO object detection** and **object tracking** to identify vehicles and count directional movements in traffic footage.

## Project Overview

This project focuses on vehicle detection and directional vehicle counting under different lighting conditions.

It contains two separate workflows:

- **Daytime Vehicle Detection & Counting**
- **Nighttime Vehicle Detection with Low-Light Enhancement**

## Project Structure

```text
Vehicle-Counting-System/
│
├── detect_daytime/
│   ├── runs/
│   │   └── detect/
│   │       └── vehicle_training-5/
│   │           └── weights/
│   │               ├── best.pt
│   │               └── last.pt
│   ├── weights/
│   │   └── yolo26n.pt
│   ├── crossing_events2.csv
│   └── detection.ipynb
│
├── detect_nighttime/
│   ├── yolo11m.pt
│   ├── yolo11n.pt
│   └── detect_night.ipynb
│
└── .gitignore
```

## 1. Daytime Vehicle Detection & Counting

The daytime workflow uses a custom-trained YOLO model to detect and track different vehicle categories.

### Vehicle Classes

1. Ambulance
2. Animal Cart
3. Auto Rickshaw
4. Bicycle
5. Bus
6. Car
7. Cycle Rickshaw
8. Hand Cart
9. Heavy Earth Moving
10. Motor Cycle
11. Scooter
12. Tempo
13. Tractor with Trolly
14. Truck 2-Axle
15. Truck 3-Axle
16. Truck Multi-Axle

### Features

- Custom YOLO model training.
- Vehicle detection and tracking.
- Directional vehicle counting.
- Two-line crossing detection.
- Left-to-right and right-to-left counting.
- Vehicle class stabilization.
- Track ID recovery for handling temporary tracking interruptions.
- CSV-based crossing event logging.
- Live vehicle counters.

## 2. Nighttime Vehicle Detection

The nighttime workflow focuses on vehicle detection in low-light traffic footage.

It uses low-light image enhancement with **Zero-DCE++** before vehicle detection.

### Workflow

1. Load nighttime traffic footage.
2. Apply low-light image enhancement.
3. Process enhanced frames using YOLO.
4. Detect vehicles in nighttime conditions.

The Zero-DCE++ implementation is downloaded separately through the project setup code rather than included in this repository.

## Technologies Used

- Python
- PyTorch
- Ultralytics YOLO
- OpenCV
- NumPy
- ByteTrack
- Zero-DCE++
- Jupyter Notebook

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/kamrank35/Vehicle-Counting-System.git
```

### 2. Open the Project

```bash
cd Vehicle-Counting-System
```

### 3. Install Dependencies

Install the required Python packages according to the notebooks' setup cells.

Common dependencies include:

```bash
pip install ultralytics opencv-python numpy pandas matplotlib
```

Install a compatible PyTorch version for your system and GPU.

### 4. Run the Notebooks

Open the notebooks using Jupyter Notebook or VS Code:

- `detect_daytime/detection.ipynb`
- `detect_nighttime/detect_night.ipynb`

Make sure the required video files and model weights are available at the paths configured in each notebook.

## Model Weights

The repository includes:

- Custom daytime vehicle detection model (`best.pt`).
- Final daytime training checkpoint (`last.pt`).
- YOLO model weights used in the daytime and nighttime workflows.

## Output

The daytime workflow records vehicle crossing events in CSV format, including directional movement and vehicle categories.

## Author

**Shaikh Mohammed Kamran**

## License

This project is shared for educational and demonstration purposes. Check the licenses of the included pretrained models and third-party dependencies before redistribution or commercial use.
