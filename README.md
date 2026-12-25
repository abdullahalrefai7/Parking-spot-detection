# Parking Spot Detection

## Project Description

This project uses Computer Vision and Machine Learning to detect available and occupied parking spaces in video streams.

The system analyzes parking spots, classifies their occupancy status, and displays the results using colored bounding boxes and a live available-space counter.

## Technologies Used

- Python
- OpenCV
- NumPy
- Machine Learning
- Computer Vision

## Project Structure

```text
Parking-spot-detection/
│
├── main.py
├── model.p
├── mask_1920_1080.png
├── parking_1920_1080.mp4
└── README.md
```

## How It Works

1. Load the parking spot mask.
2. Extract parking space coordinates using connected component analysis.
3. Read the input video frame by frame.
4. Crop individual parking spaces.
5. Classify each parking spot as available or occupied.
6. Compare consecutive frames to identify changes.
7. Draw colored bounding boxes around parking spaces.
8. Display the number of available parking spots in real time.

## Detection Results

- 🟢 **Green:** Available parking spot.
- 🔴 **Red:** Occupied parking spot.

## Prediction Demo

Watch the parking spot detection results:

https://github.com/user-attachments/assets/52b8c153-5195-46db-b2d2-8afc251752d2

## Model

The project uses a trained classification model stored in `model.p` to determine parking spot occupancy.

## Installation

Install the required libraries:

```bash
pip install opencv-python numpy matplotlib
```

## Run the Project

```bash
python main.py
```

Press `q` to exit the video window.

## Requirements

- Python 3.x
- OpenCV
- NumPy
- Matplotlib

## Future Improvements

- Real-time CCTV integration.
- Interactive parking dashboard.
- Automatic parking space detection.
- Improved classification accuracy.
- Support for multiple parking cameras.
- Smart parking system integration.

## Author

**Abdullah Alrefai**

AI Student | Computer Vision & Artificial Intelligence

[GitHub Profile](https://github.com/abdullahalrefai7)

---

⭐ If you find this project useful, consider giving it a star.
