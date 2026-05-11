# Attention Tracker

Attention Tracker is a real-time computer vision system designed to monitor and quantify user engagement by combining gaze estimation and facial emotion recognition. It calculates a unified weighted attention score optimized for high framerate execution via multi-threading.

## Features

* [cite_start]**Gaze Estimation:** Utilizes MediaPipe Face Mesh with refined landmarks to create a 468-point 3D map of the face[cite: 269, 270]. [cite_start]It incorporates 10 extra landmarks specifically for the irises to pinpoint the center of the eye relative to the eyelids[cite: 271, 272].
* [cite_start]**Facial Emotion Recognition (FER):** Employs a pre-trained Convolutional Neural Network (CNN) using the Haar Cascade classifier for high-speed, real-time performance[cite: 274, 275, 277].
* [cite_start]**Weighted Attention Scoring:** Blends gaze direction and emotional state into a single engagement metric[cite: 289].
* [cite_start]**Multi-Threaded Architecture:** Runs emotion detection in a background Daemon thread (processing every 15 frames) to maintain a smooth 30+ FPS main camera loop[cite: 298, 300, 302].
* [cite_start]**Signal Smoothing:** Uses a rolling history (deque with maxlen=5) to stabilize gaze coordinates and prevent data flickering[cite: 309, 310].

## Technical Specifications

### The Mathematical Model
[cite_start]The core of the system is the **Total Attention Score**, which evaluates both where the user is looking and their emotional context[cite: 289]:

**Total Score = (W_g × S_g) + (W_e × S_e)**

* [cite_start]**Gaze Weight (W_g = 0.6):** Direct eye contact is prioritized as the primary indicator of attention[cite: 291].
* **Emotion Weight (W_e = 0.4):** Facial expressions provide qualitative context to the engagement level[cite: 292].
* **Gaze Score (S_g):** Assigned 1.0 if looking "Center-Center", otherwise 0.4[cite: 293].
* **Emotion Score (S_e):** Positive or neutral states yield 1.0, while negative states (Sad/Angry) yield 0.2 to 0.3[cite: 294, 295, 296].

### Performance Thresholds & Logic
| Feature | Value / Logic | Purpose |
| :--- | :--- | :--- |
| **Resolution** | 640x480 | [cite_start]Reduces pixel count for faster CNN inference[cite: 312]. |
| **Emotion Freq** | Every 15 frames | [cite_start]Conserves CPU by checking emotions ~2 times per second[cite: 312]. |
| **Gaze Weights** | 60% Gaze / 40% Emotion | [cite_start]Balances physical focus with emotional state[cite: 312]. |
| **Refine Landmarks** | Indices 468-477 | [cite_start]Specific MediaPipe points for precision Iris tracking[cite: 312]. |

## Visual Feedback (HUD)
[cite_start]The system provides immediate status updates via a color-coded Head-Up Display[cite: 315]:
* **Green:** High Attention (Focused).
* **Orange:** Medium Attention (Distracted/Bored).
* **Red:** Low Attention (Unfocused/Disengaged).

