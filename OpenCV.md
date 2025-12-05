## Goal

Detect the circular/elliptical dining hall plate in a photo so we can...
- Crop the region of interest (food) from the plate background
- Use the plate as a scale reference for possible segmentation

## Assumptions
In this code, we will assume a roughly top-down view where the plate appears close to circular.

## Detection Code

First we will be loading and preprocessing the image. This is done by inputting the image path and using the path to read the image in BGR format, which works for OpenCV. We then convert the plate image to RGB and resize to a smaller width to speed up the process before we convert it to grayscale to properly use HoughCircles which searches for circles in the blurred greyscale image and returns a list of candidate circles (x_center, y_center, radius).

```
import cv2
import numpy as np
import matplotlib.pyplot as plt


#this is the default image path (for the plate)
img_path = "plate_example.jpg"

#reading image in BGR format (for OpenCV)
bgr = cv2.imread(img_path)
if bgr is None:
    raise FileNotFoundError(f"Cannot find file.")

#convert to RGB for plotting with matplotlib later on
img = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB)

#resize to a smaller width to speed the whoel process up
max_width = 800
scale = max_width / img.shape[1] if img.shape[1] > max_width else 1.0
if scale<1.0:
    new_size = (int(img.shape[1]*scale), int(img.shape[0]*scale))
    img = cv2.resize(img, new_size, interpolation=cv2.INTER_AREA)

#convert to grayscale for circle detection
gray = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)

#need to apply a slight blur to reduce noise before HoughCircles
gray_blur = cv2.GaussianBlur(gray, (9, 9), 2)
```
