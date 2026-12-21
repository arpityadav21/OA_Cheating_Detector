# OA Cheating Detector

A webcam-based proctoring prototype that flags suspicious behaviour during online assessments.

## What it detects
- **Looking away:** sustained gaze or head turn (MediaPipe Face Landmarker)
- **Phone in frame:** YOLO11n object detection
- **Multiple faces:** a second face in view

## How it works
1. OpenCV reads webcam frames.
2. MediaPipe and YOLO extract face count, head pose, gaze ratios and phone presence.
3. Timers and rules turn these signals into events and a suspicion score: Normal, Suspicious or Highly Suspicious.
4. Three Random Forest classifiers also predict each behaviour. Their output is shown for comparison and does not change the score.

## Model results
Random Forest accuracy on five held-out recording sessions.
| Behaviour | Accuracy |
|---|---|
| Looking away | 65.9% |
| Phone | 63.9% |
| Multiple faces | 78.6% |

## Tech stack
Python, OpenCV, MediaPipe, Ultralytics YOLO, scikit-learn, pandas, Flask, Streamlit

## Setup
```bash
pip install -r requirements.txt
python app.py
```
Then open http://127.0.0.1:5000. The training dataset is not included, so the training and evaluation scripts will not run without it.

## Limitations
- Model accuracy is modest and needs more varied training data.
- A prototype for learning, not for judging real candidates.

## Team
Arpit Yadav, Sourabh Chhabra, Madhav Gupta, Kaushik Jindal
