Last Updated: 12/5/25

## Two-Image "Advanced Mode" Design using Stereo Math

### Proposed Idea:
User would be asked to take two photos of their food plate from slightly different angles (ideally 30-60 degrees apart) and this would be used to calculate relative depth using stereo math

**This would ideally work by...**
1. User would select to use the advanced mode of the MenuMatch app
2. User would then capture the two images as directed by the app to be 30-60 degrees apart to allow for a two angle approach (one angle being the basic top-down approach as discussed by the Single-Image Solution
3. Plate would be segmented into regions (similar to the Single-Image Solution)
4. An application like OpenCV would...
- Detect and match features from both images
- Estimate a possible fundamental matrix F
- Compute a disparity map using StereoSGBM
5. Use disparity (how far the pixels shift between the images) to identify the depth
- In this case, a bigger shift -> higher disparity -> the object/food is closer
6. Fit a straight plane for the plate surface at height = 0 for the baseline height
7. For each given food pixel, compute the height above the plate
8. Use the found height map and the pixel area (precomputed from the plate scale) to estimate the volume per region of food (as segmented in step 3)

### Pros:
- Realistic height calculation allows for more accurate portion sizing estimations
- Ceiling is how much extra detail the second image provides beyond the first image
- User given option to spend more user time to lead to higher accuracy; user does not always have to agree

### Cons:
- More complex implementation needs geometric computation and stereo math as well as disparity tuning
- Sensitive to user error in pictures captured, as the appropriate second angle is not taken correctly, could lead to huge inaccuracies
- Disparity mapping takes additional time and makes app backend calculation slower
- Will take more user effort than a typical top-down approach

### Reference Images for Proposed Solution:

![Stereo Math](https://pub.mdpi-res.com/sensors/sensors-22-09050/article_deploy/html/images/sensors-22-09050-g001-550.jpg?1669128869)
![Stereo Formulas](https://paulbourke.net/stereoscopy/stereorender/diagram.gif)

### More Technical Steps:
1. Use Hough circle or contour detection to find a large circular object (ie. the basic dining hall plate)
2. Use a segmentation model to find out which regions are the food vs the plate
3. Find corresponding points between the 2 images (stereo matching)
- Use OBS or SIFT to detect the same features in both images
- Match features in both images
- Filter matches using RANSAC to estimate a fundamental matrix F (keeps geometrically consistent matches)
4. Find disparity to find depth
- OpenCV can rectify the images based on matches (it can wrap the images so matching points lie on the same row)
5. Run a stereo algorithm to get disparity
- stereo = cv2.StereoSGBM_create(numDisparities=128, blockSize=5, p1=8*3*5**2, p2=32*3*5**2)
- disparity = stereo.compute(rectified1, rectified2).astype(np.float32)/16.0
- The output of this would be a disparity map which would tell you how close each pixel [x,y] is (This tells you relative depth (how tall something is), not the size in cm or actual measurement)
6. Turn the disparity into metric depth using a plate as a base
- Basic relationship is: depth = 1/disparity
- Now take some pixels on the plate surface (where the height is 0) and add a plane for z=0 for no height
- Height_rel = depth_relative_plate_plane - depth_relative_pixel
7. Compute volume for each food segment
- For each i, j in all pixels for a food group, we know h(i,j) for that food group
- Apixel = Aplate,real / Aplate,pixel where Aplate,real = pi*Rreal^2 and Aplate,pixel = number of pixels in plate
- Volume of food = sum of all (i, j) {(h(i,j) * Apixel)}

### Rough Code Mapping:
```
#inital setup and library imports
!pip install opencv-python-headless matplotlib --quiet

import cv2
import numpy as np
import matplotlib.pyplot as plt
```

### Current Model Testing Plan

- Collect a dataset of plates from multiple UConn dining halls where the true weights of each food item on the plate are known by measuring on a scale
- Also need to make sure to take pictures of the food plate altogether and possibly of each item individually (this needs to be done using a single image approach as well as the dual image approach to test multiple model solutions)
- Then compare the model estimate of the image to the ground truth being what was recorded as the weights and the calculated nutritional value
- Metrics for capturing and testing error would be mean squared error or mean absolute percentage error
- Another testing method would be user clarity on the use of the app and UI

### Plans for the Future

- Should we consider the 3D reconstruction model solution for the best possible accuracy results?
- At what latency/computing time does accuracy return not become a factor
- Can we create our own learning regression model at some point when enough images/datasets are captured?

### References

- https://www.cs.auckland.ac.nz/courses/compsci773s1t/lectures/773-GG/topCS773.htm
- https://people.scs.carleton.ca/~c_shu/Courses/comp4900d/notes/simple-stereo.pdf
- https://pub.mdpi-res.com/sensors/sensors-22-09050/article_deploy/html/images/sensors-22-09050-g001-550.jpg?1669128869
- https://paulbourke.net/stereoscopy/stereorender/diagram.gif







