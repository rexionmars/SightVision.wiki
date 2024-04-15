# Modules Documentation Introduction

Welcome to the Modules Documentation for our project! Here, you will find detailed information about the various modules that make up our powerful real-time computer vision toolkit. These modules are designed to help you with a wide range of tasks, from face detection and pose estimation to color detection and hand tracking.

## Real-time Face Detection

Our Real-time Face Detection module utilizes cutting-edge algorithms to detect and track faces in images and videos with impressive speed and accuracy. Whether you're building a face recognition system or analyzing facial expressions, this module provides the foundation you need.
```python
import cv2

from sightvision.module.face_detection import FaceDetector

cap = cv2.VideoCapture(0)
detector = FaceDetector()

while True:
    success, frame = cap.read()
    frame, bboxs = detector.find_faces(frame, view_mode=1, external_info=True, debug=False)

    # Exit the application if the `q` key is pressed
    if cv2.waitKey(1) & 0xFF == ord('q'):
        print("Exiting...")
        break

    cv2.imshow("Face detector", frame)
    cv2.waitKey(1)
```
Parameters for `find_faces`:
| Parameter | Type - Default values | Description |
|-----------|-----------------------|-------------|
| view_mode | int: 1 or 2 | Display detection form, 1 for rectangle or 2 for circle|
| external_info | bool: False or True | Display an external detection resume |
| internal_info | bool: False or True | Display the detection information in the bouding box |
| debug | bool: False or True | Display all detection information in the terminal console|
| color | Optional[Tuple] | Set your favorite color in BGR format|


## FaceMash

With our FaceMash module, you can go beyond face detection and delve into facial feature analysis. This module provides functionalities to identify facial landmarks and perform tasks like facial expression recognition or gaze tracking.


## Pose Estimation

Our Pose Estimation module takes computer vision to the next level by enabling the detection and tracking of human body poses. It's a powerful tool for applications in augmented reality, fitness tracking, and gesture-based interaction.



## Face Mesh

The Face Mesh module opens up a world of possibilities for facial analysis and animation. By detecting and tracking facial landmarks in real-time, you can create interactive experiences, avatars, or even fun filters.


## Hand Tracking

Our Hand Tracking module empowers you to detect and track hand movements in real-time. This is particularly useful for applications in gesture recognition, virtual reality, or sign language translation.


We hope this Modules Documentation will be a valuable resource for you as you explore and leverage the capabilities of our computer vision toolkit. Each module comes with detailed instructions, examples, and API references to help you integrate them seamlessly into your projects. Happy coding and experimenting with computer vision!