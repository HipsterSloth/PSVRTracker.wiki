# Color Calibration
## HSV Filtering
In order to track the a colored LED with a camera, we need to subtract the colored bulb from the rest of the background. This is done by:

  1. Fetching the source RGB image from the camera
  2. Converting the image into the Hue-Saturation-Value or "HSV" color space
  3. Throw out all pixels that don't fall within the HSV ranges that correspond to tracking color

  [[images/ColorFilter/HSVFilter.jpg]]


## Manual Color Calibration
## Histogram Backprojection
https://docs.opencv.org/master/dc/df6/tutorial_py_histogram_backprojection.html#gsc.tab=0
## Webcamera differences
Exposure, Gain, and effect on performance

# Camera Lens Calibration
## Computing Distortion and Focal Lengths
## Stereo Camera Calibration
## OpenCV Checker Board Calibration
Difficult to get an accurate focal length using the OpenCV calibration tools

# Monocular Pose Estimation

# Stereo Pose Estimation

# Multi-Camera Tracking

# Sensor Fusion
## Dealing with Yaw Drift
## Kalman Filter

# Performance Optimization
## GPU Acceleration
## Algorithm optimization

# USB Bandwidth