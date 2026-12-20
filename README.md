# Face Detection in Video Using OpenCV

## Project Overview
This project implements face detection in prerecorded videos using Python and OpenCV.

It uses the Haar Cascade Classifier to identify human faces in video frames and highlights detected faces using rectangular bounding boxes.

## Technologies Used
- Python
- OpenCV
- Haar Cascade Classifier
- Jupyter Notebook

## Key Features
- Face detection in prerecorded videos.
- Frame-by-frame video processing.
- Grayscale image conversion.
- Face detection using Haar Cascade.
- Highlights detected faces with bounding boxes.

## Project Workflow
1. Import OpenCV.
2. Load the Haar Cascade face detection model.
3. Read the input video.
4. Capture individual video frames.
5. Convert frames from BGR to grayscale.
6. Detect faces using detectMultiScale().
7. Draw rectangles around detected faces.
8. Display processed video frames.
9. Release video resources after processing.

## How to Run

Install OpenCV:

```bash
pip install opencv-python
```

Place the video file and Haar Cascade XML file in the project directory.

Run:

```bash
python face_detection_video.py
```

Press `q` to stop video processing.

## Learning Outcomes
- Understanding Computer Vision.
- Working with OpenCV.
- Video frame processing.
- Understanding Haar Cascade Classifiers.
- Face detection in prerecorded videos.

## Future Improvements
- Implement real-time face recognition.
- Detect and track multiple faces.
- Explore deep learning-based face detection.
