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

At this point, we build the plate mask and the cropped ROI. This creates a black mask and draws a filled circle for the plate region. It uses the mask to extract a plate only image, and everything outside the plate is set to black. It also crops a square ROI around the plate, which is what would be fed into segmentation models and/or monocular depth pipelines. 

```
#initialize an empty mask (same height/width as image)
plate_mask = np.zeros(gray.shape, dtype=np.uint8)

if plate_center is not None:
    #draws a filled circle on the mask at the detected plate location
    cv2.circle(plate_mask, plate_center, plate_radius, 255, thickness=-1)

    #creates an RGB version of the mask for visualization
    mask_rgb = cv2.cvtColor(plate_mask, cv2.COLOR_GRAY2RGB)

    #applies a mask to the original image (using bitwise AND)
    plate_only = cv2.bitwise_and(img, mask_rgb)

    #crop a bounding box around the plate to use as ROI
    x, y = plate_center
    r = plate_radius
    x_min, x_max = max(x - r, 0), min(x + r, img.shape[1])
    y_min, y_max = max(y - r, 0), min(y + r, img.shape[0])
    plate_roi = img[y_min:y_max, x_min:x_max]
else:
    #if no plate is found
    plate_only = img.copy()
    plate_roi = img.copy()
```

This last section is just the visualization. It shows 3 images side by side, one being the resized original, the other one being the binary plate mask,  and the last one being the cropped plate ROI. It prints the plate area and radius in pixels which can then be mapped to cm when we calculate the actual plate dimensions. 

```
plt.figure(figsize=(12, 4))

plt.subplot(1, 3, 1)
plt.imshow(img)
plt.title("Original (resized)")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(plate_mask, cmap="gray")
plt.title("Detected Plate Mask")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(plate_roi)
plt.title("Cropped Plate ROI")
plt.axis("off")

plt.tight_layout()
plt.show()

# If we want to know plate area in pixels (for scaling later):
plate_area_pixels = np.sum(plate_mask > 0)
print(f"Estimated plate area (pixels): {plate_area_pixels}")
print(f"Detected plate radius (pixels): {plate_radius}")
```
