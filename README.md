# CCTV Face Detection and Recognition System

This project is an AI based surveillance system developed to detect, recognize, and track missing persons using facial recognition techniques. The system combines MTCNN for face detection, FaceNet for feature extraction, and Euclidean distance based similarity matching for person identification. It supports real time webcam recognition as well as multi camera tracking using CCTV style video feeds.

In addition to face recognition, the system captures detection snapshots, maintains missing-person profile information, and displays recovery-related details when a missing individual is detected at designated surveillance checkpoints.

---

## Technologies Used

* Python
* OpenCV
* PyTorch
* FaceNet
* MTCNN
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* JSON-based Metadata Storage

---

## Project Structure

```plaintext
faces_clustered/
│
├── person_1
├── person_2
├── person_3
└── ...

build_dataset.py
build_embeddings.py
cluster_faces.py
extract_faces.py
recognize.py
dual_cam_recognize.py
multi_cam_recognize.py
test_images.py
webcam_capture.py

person_details.json

lowlight1.mp4
lowlight2.mp4
lowlight3.mp4
```

---

## Missing Person Profile Management

The system supports storing metadata associated with registered missing individuals.

Example information includes:

* Name
* Age
* Address
* Guardian / Parent Name
* Contact Number
* Missing Person ID

Profile information is stored separately from facial embeddings using:

```plaintext
person_details.json
```

This allows identification information to be retrieved after successful face recognition.

---

## Detection Snapshot Capture

Whenever a missing person is detected for the first time in a camera feed, the system automatically captures and stores the corresponding frame.

Generated snapshots are stored in:

```plaintext
dual_cam_recognize_frames/
multi_cam_recognize_frames/
```

The saved image includes:

* Person name
* Camera identifier
* Timestamp

Example:

```plaintext
Anirudh_CAM_3_20260614_164207.jpg
```

This provides visual evidence of the detection event.

---

## Running Multi-Camera Tracking

The project includes three CCTV-style video feeds:

```plaintext
lowlight1.mp4
lowlight2.mp4
lowlight3.mp4
```

Run:

```bash
python multi_cam_recognize.py
```

Features:

* Multi-camera support
* Person tracking across cameras
* Detection timestamps
* Camera movement logging
* Audio alerts
* Automatic detected frame captures
* Missing person profile retrieval

Example Output:

```plaintext
[ALERT] MISSING PERSON DETECTED: Anirudh at CAM 1

[MOVE] Anirudh moved from CAM 1 → CAM 2

[MOVE] Anirudh moved from CAM 2 → CAM 3

===== PERSON DETAILS =====
Name     : Anirudh
Age      : 22
Address  : Bangalore
Guardian : Ramesh
Phone    : 9876543210
==========================
```
---
