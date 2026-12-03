# BGR-to-HSV Webcam Stream

A Python script using **OpenCV** that captures real-time video from a webcam or video file, converts each BGR frame into **HSV** (`cv2.COLOR_BGR2HSV`), and displays the result in a window until exited.

## Features
- **HSV Conversion:** Converts incoming BGR frames into Hue, Saturation, and Value channels using `cv2.cvtColor(..., cv2.COLOR_BGR2HSV)` (for 8-bit images in OpenCV, Hue is scaled to `0..180`).
- **Configurable Video Source:** Supports a camera index (`0` by default) or a video file path via `VIDEO_SOURCE`.
- **Safe Cleanup:** Checks stream readiness and frame reads, and releases the camera and OpenCV windows when pressing `e` or reaching the end of a file.
## Result

<div align="center">
<img src="Result/input.jpg" width="175">
<img src="Result/input_h.png" width="175">
<img src="Result/input_hsv.png" width="175">
<img src="Result/input_s.png" width="175">
<img src="Result/input_v.png" width="175">
</div>

## Prerequisites
- **Python 3.8+**
- **OpenCV (`opencv-python`)**:
  ```bash
  pip install opencv-python
