# Drowsiness Detection System
An AI-based drowsiness detection system built using Python and OpenCV. It uses a webcam feed to monitor eye closure duration and head position in real time, triggering an audio alert when signs of drowsiness are detected — helping prevent accidents caused by driver fatigue.
## How It Works

- Captures live video input from a webcam
- Tracks eye movement and detects eye closure using OpenCV
- Monitors head position for additional fatigue cues
- If eyes remain closed beyond a set threshold, an alert sound is triggered to wake the user

## Key Results

- **95% detection accuracy** across a test set of 7,000 images at 24 fps
- Reduced false alerts by **15–20%** through iterative threshold tuning

## Tech Stack

- Python
- OpenCV

## My Contribution

This was a collaborative project; my specific role involved:
- Integrating the video input pipeline
- Implementing the eye-closed-duration detection logic and alert threshold tuning

## Future Improvements

- Improve robustness in low-light conditions
- Add support for detecting yawning as an additional fatigue signal
- Optimize for lower-latency real-time performance
