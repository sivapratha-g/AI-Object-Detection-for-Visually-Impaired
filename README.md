# AI-Object-Detection-for-Visually-Impaired
AI-powered object detection and depth estimation with voice announcements using YOLOv8, ZoeDepth and Python.
# AI-Based Object Detection and Distance Estimation for Visually Impaired People

## 📌 Project Overview

This project is designed to assist visually impaired people by identifying nearby objects and providing audio announcements.

The system uses Artificial Intelligence and Deep Learning techniques to detect objects from uploaded images and webcam captures. It also estimates the depth of detected objects and provides voice feedback about the objects.

## 🎯 Objectives

- Detect objects from images using YOLOv8.
- Estimate object depth using ZoeDepth.
- Display detected objects with bounding boxes.
- Estimate the distance of detected objects.
- Convert object information into speech using Google Text-to-Speech.
- Capture images using a webcam.

## 🛠️ Technologies Used

- Python
- Google Colab
- YOLOv8
- ZoeDepth
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- gTTS (Google Text-to-Speech)
- PIL (Python Imaging Library)

## ⚙️ Project Features

1. **Image Upload:** Upload an image for object detection.
2. **Object Detection:** YOLOv8 identifies objects present in the image.
3. **Depth Estimation:** ZoeDepth generates a depth map.
4. **Distance Estimation:** Estimates depth values for detected objects.
5. **Visualisation:** Displays detected objects with bounding boxes and estimated depth values.
6. **Voice Announcement:** Announces detected object names and estimated distances.
7. **Webcam Capture:** Captures an image using the webcam and performs the same detection and announcement process.

## 🔄 Project Workflow

1. Upload an image or capture an image using the webcam.
2. Process the image using OpenCV.
3. Detect objects using YOLOv8.
4. Generate a depth map using ZoeDepth.
5. Estimate depth values for detected objects.
6. Display the detected objects and estimated depth.
7. Convert the results into speech using gTTS.
8. Play the audio announcement.

## 📚 Libraries Installation

```python
!pip install ultralytics gTTS
!pip install timm==0.6.12
```

## ▶️ How to Run the Project

1. Download or clone this GitHub repository.
2. Open Google Colab.
3. Upload the `blind.ipynb` notebook.
4. Run the installation and import cells.
5. Load the YOLOv8 and ZoeDepth models.
6. Upload an image or capture an image using the webcam.
7. Execute the remaining cells.
8. View the object detection results and listen to the audio announcement.

## 📊 Expected Output

- Detected object names.
- Object detection confidence scores.
- Depth map visualisation.
- Estimated depth values.
- Images with bounding boxes.
- Audio announcements describing detected objects.

## 🚀 Future Enhancements

- Develop a mobile application.
- Add multilingual voice announcements.
- Improve distance estimation accuracy.
- Integrate a wearable device.
- Explore continuous camera-based assistance.

## ⚠️ Limitations

The depth values are estimates and should not be treated as verified physical distances. This project is an experimental assistive technology prototype and should not be used as a replacement for a white cane, guide dog or other established mobility aids.

## 👩‍💻 Author

**Sivapratha**

BE – Electronics and Communication Engineering

**Project Domain:** Artificial Intelligence and Deep Learning

---

⭐ If you find this project interesting, feel free to explore the repository!
