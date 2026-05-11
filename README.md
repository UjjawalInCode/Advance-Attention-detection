Attention Tracker is a real-time computer vision system designed to monitor and quantify user engagement by combining gaze estimation and facial emotion recognition. It calculates a unified weighted attention score optimized for high framerate execution via multi-threading.

## Features

* **Gaze Estimation:** Utilizes MediaPipe Face Mesh with refined landmarks to create a 468-point 3D map of the face. It incorporates 10 extra landmarks specifically for the irises to pinpoint the center of the eye relative to the eyelids.
* **Facial Emotion Recognition (FER):** Employs a pre-trained Convolutional Neural Network (CNN) using the Haar Cascade classifier for high-speed, real-time performance.
* **Weighted Attention Scoring:** Blends gaze direction and emotional state into a single engagement metric.
* **Multi-Threaded Architecture:** Runs emotion detection in a background Daemon thread (processing every 15 frames) to maintain a smooth 30+ FPS main camera loop.
* **Signal Smoothing:** Uses a rolling history (deque with maxlen=5) to stabilize gaze coordinates and prevent data flickering.

## Applications & Use Cases

* **Online Class Monitoring:** Tracks student engagement and focus levels during virtual learning sessions, providing real-time feedback on classroom participation.
* **ADHD Detection & Monitoring:** Acts as a supplementary tool to observe and quantify attention spans in small children, aiding in the behavioral tracking and early detection of ADHD.
* **ADAS Integration:** Can be adapted for Advanced Driver Assistance Systems (ADAS) to continuously monitor driver alertness, fatigue, and road focus.

## Technical Specifications

### The Mathematical Model
The core of the system is the **Total Attention Score**, which evaluates both where the user is looking and their emotional context:

**Total Score = (W_g × S_g) + (W_e × S_e)**

* **Gaze Weight (W_g = 0.6):** Direct eye contact is prioritized as the primary indicator of attention.
* **Emotion Weight (W_e = 0.4):** Facial expressions provide qualitative context to the engagement level.
* **Gaze Score (S_g):** Assigned 1.0 if looking "Center-Center", otherwise 0.4.
* **Emotion Score (S_e):** Positive or neutral states yield 1.0, while negative states (Sad/Angry) yield 0.2 to 0.3.

### Performance Thresholds & Logic
| Feature | Value / Logic | Purpose |
| :--- | :--- | :--- |
| **Resolution** | 640x480 | Reduces pixel count for faster CNN inference. |
| **Emotion Freq** | Every 15 frames | Conserves CPU by checking emotions ~2 times per second. |
| **Gaze Weights** | 60% Gaze / 40% Emotion | Balances physical focus with emotional state. |
| **Refine Landmarks** | Indices 468-477 | Specific MediaPipe points for precision Iris tracking. |

## Visual Feedback (HUD)
The system provides immediate status updates via a color-coded Head-Up Display:
* **Green:** High Attention (Focused).
* **Orange:** Medium Attention (Distracted/Bored).
* **Red:** Low Attention (Unfocused/Disengaged).
