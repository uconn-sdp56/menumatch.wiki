## Goal

Detect the circular/elliptical dining hall plate in a photo so we can...
- Crop the region of interest (food) from the plate background
- Use the plate as a scale reference for possible segmentation

## Assumptions
In this code, we will assume a roughly top-down view where the plate appears close to circular.

## Detection Code

First we will be loading and preprocessing the image. This is done by inputting the image path and using the path to read the image in BGR format, which works for OpenCV. We then convert the plate image to RGB and resize to a smaller width to speed up the process before we convert it to grayscale to properly use HoughCircles, which searches for circles in the blurred greyscale image and returns a list of candidate circles (x_center, y_center, radius).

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

As mentioned before, we then try to find circular shapes in the greyscale image. The parameters were arbitrarily chosen as they really depend on the camera itself. This could be a potential problem later on. We then pick the largest circle in the image since that is most likely the plate circle. 

```
circles = cv2.HoughCircles(
    gray_blur,
    cv2.HOUGH_GRADIENT,
    dp=1.2,          #inverse ratio of accumulator resolution
    minDist=gray.shape[0]//4,  #this is the min distance between circle centers
    param1=100,      #canny high threshold
    param2=30,       #accumulator threshold (smaller means more circles)
    minRadius=gray.shape[0]//6,   #min radius in pixels (tune)
    maxRadius=gray.shape[0]//2    #max radius in pixels (tune)
)

#if at least one circle is found, pick the largest one as the plate
plate_center=None
plate_radius=None

if circles is not None:
    circles = np.round(circles[0, :]).astype("int")  #(x, y, r) for each circle

    #choosing the circle with the largest radius
    circles = sorted(circles, key=lambda c: c[2], reverse=True)
    plate_center = (circles[0][0], circles[0][1])
    plate_radius = circles[0][2]
else:
    print("No plate like circle found.")
```
