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

## Pose Estimation

Our Pose Estimation module takes computer vision to the next level by enabling the detection and tracking of human body poses. It's a powerful tool for applications in augmented reality, fitness tracking, and gesture-based interaction.
```python
import cv2
from sightvision.module.pose_estimation import PoseDetector

cap = cv2.VideoCapture(0)
detector = PoseDetector()
while True:
    success, frame = cap.read()
    img = detector.find_pose(frame)
    lmList, bboxInfo = detector.find_position(img, bboxWithHands=False)
    if bboxInfo:
        center = bboxInfo["center"]
        cv2.circle(frame, center, 5, (255, 0, 255), cv2.FILLED)

    cv2.imshow("Image", frame)
    cv2.waitKey(1)

```
Parameters for `find_position`:
| Parameter | Type - Default values | Description |
|-----------|-----------------------|-------------|
| circle_size | int: 2 | Set circle size |



## Face Mesh

The Face Mesh module opens up a world of possibilities for facial analysis and animation. By detecting and tracking facial landmarks in real-time, you can create interactive experiences, avatars, or even fun filters.
```python
import cv2
from sightvision.module.face_mesh import FaceMeshDetector


def main():
    cap = cv2.VideoCapture(0)
    detector = FaceMeshDetector(max_faces=2)

    while True:
        success, frame = cap.read()
        img, faces = detector.findface_mesh(frame)

        if faces:
            print(faces[0])
        cv2.imshow("Image", frame)
        cv2.waitKey(1)


if __name__ == "__main__":
    main()
```
Parameters for `FaceMeshDetector`:
| Parameter | Type - Default values | Description |
|-----------|-----------------------|-------------|
| static_mode | bool: False or True | Set detection mode, False for stream or True for static image |
| max_faces | int: 2 | Set the maximum number of faces |
| min_detection_confidence | float: 0.5 | Set the minimum detection confidence |
| min_track_confidence | float: 0.5 | Set the minimum tracking confidence |
| color | Optional[Tuple] | Set your favorite color in BGR format|


## Hand Tracking

Our Hand Tracking module empowers you to detect and track hand movements in real-time. This is particularly useful for applications in gesture recognition, virtual reality, or sign language translation.
```python
import cv2
from sightvision.module.hand_tracking import HandDetector


cap = cv2.VideoCapture(0)
detector = HandDetector(detection_confidence=0.8, max_hands=2)

while True:
    success, img = cap.read()
    hands, img = detector.find_hands(img)

    if hands:
        # Hand 1
        hand1 = hands[0]
        lmList1 = hand1["lmList"]
        bbox1 = hand1["bbox"]
        centerPoint1 = hand1['center']
        handType1 = hand1["type"]

        fingers1 = detector.fingersUp(hand1)

        if len(hands) == 2:
            # Hand 2
            hand2 = hands[1]
            lmList2 = hand2["lmList"]
            bbox2 = hand2["bbox"]
            centerPoint2 = hand2['center']
            handType2 = hand2["type"]

            fingers2 = detector.fingersUp(hand2)

            # Find distance
            length, info, img = detector.find_distance(lmList1[8][0:2], lmList2[8][0:2], img)

    cv2.imshow("Image", img)
    cv2.waitKey(1)
```


We hope this Modules Documentation will be a valuable resource for you as you explore and leverage the capabilities of our computer vision toolkit. Each module comes with detailed instructions, examples, and API references to help you integrate them seamlessly into your projects. Happy coding and experimenting with computer vision!