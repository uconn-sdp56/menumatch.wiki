# Portion Size Estimation Solutions

Last Updated: 11/29/25

## Background

**As it stands, MenuMatch aims to estimate the portion sizes of a plate at any UConn dining hall using just the phone camera. The current pipeline is as follows:**

1. User opens the MenuMatch app and takes a photo of their plate
2. MenuMatch logs the date/time, and the user can input the meal time and the UConn dining hall location
3. Backend HuskyEats retrieves the dining hall menu for that dining hall at that meal time
4. CLIP model classifies and provides its ranking of the food names on the plate
5. An LLM model is used to retrieve the final food identification
6. Nutritional breakdown is displayed on the MenuMatch app

This pipeline works great for identifying the food on the plate, but calculating the nutritional breakdown is still a challenge until the pipeline is able to identify portion size estimations. 

## Problem Statement

**Given the current app functionality, it is difficult to estimate portion sizing from a single top-down RGB image as...**
- No depth information is given
- No reference object to be used as a scale for the items on the plate
- Lighting and camera angles may vary by image
- One top down image does not provide 3D depth for sizing of each food item on the plate

**In order to calculate the nutritional breakdown, we need an explicit solution to solve these problems and be able to...**
- Provide the LLM with some depth information in order for it to better make a decision on portion sizing
- Fit the solution within the scope of the MenuMatch app itself
- Not act as a huge hindrance to the user when using the MenuMatch app

## Requirements and Constraints

**Functional Requirements**
- Estimate portion sizing for each food item on the plate
- Integrate smoothly with the existing app and pipeline already in place
- Output human-friendly/readable quantities for the food sizing estimation

**Constraints**
- Low latency (ideally <15-20 seconds)
- No special hardware beyond basic phone camera (some cameras do not have LiDAR sensors)
- Should be able to work in reasonably dark environments or even awkward phone camera angles

## High Level Approaches

---

### Single Image Geometric Estimation

**Idea:** Since all the plates are the same size at any given UConn dining hall, the plate can be used as a basic geometric circular figure to section off the food into categories and estimate portion sizing based on the basic top-down picture

**This would ideally work by...**
1. First assuming the plate as an ellipse with a calculated known diameter value
2. Then using baseline technologies like SAM/Deeplab/U-Net which can segment the plate into different sections
3. Computing the food area per section of the plate
4. Using food thickness/densities to convert the area to volume and then to possibly grams

**Pros:**
- Relatively simple design that can build on existing basic technology
- Would keep the minimal user effort design for simplicity as only a top-down image would be required
- Would work great for keeping the app backend as fast as possible as geometry is a simple O(1) computation in most cases

**Cons:**
- Design does not truly capture depth, which will always lead to inaccuracies
- Error can be huge for food that is piled on top of each other
- Small food layout changes in similar food plates could lead to extreme ranges of outputs

---

### Two-Image "Advanced Mode" Design using Stereo Math

**Idea:** User would be asked to take two photos of their food plate from slightly different angles (ideally 30-60 degrees apart) and this would be used to calculate relative depth using stereo math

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

**Pros:**
- Realistic height calculation allows for more accurate portion sizing estimations
- Ceiling is how much extra detail the second image provides beyond the first image
- User given option to spend more user time to lead to higher accuracy; user does not always have to agree

**Cons:**
- More complex implementation needs geometric computation and stereo math as well as disparity tuning
- Sensitive to user error in pictures captured, if the appropriate second angle is not taken correctly, could lead to huge inaccuracies
- Disparity mapping takes additional time; makes app backend calculation slower
- Will take more user effort than a typical top-down approach

**Reference Images for Proposed Solution:**

![Stereo Math](https://pub.mdpi-res.com/sensors/sensors-22-09050/article_deploy/html/images/sensors-22-09050-g001-550.jpg?1669128869)
![Stereo Formulas](https://paulbourke.net/stereoscopy/stereorender/diagram.gif)

**More Technical Steps:**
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

---

### Short Video or 3D Reconstruction

**Idea:** User would be asked to record a 2-3 second video while moving the phone camera around the plate of food. Structure from motion could then be used to build a 3D point cloud structure. 

**This would ideally work by...**
1. User would select to use the advanced mode of the MenuMatch app
2. Frames would be extracted from the user's video
3. SfM would be run to reconstruct the camera poses and identified 3D points
4. Food would be segmented in multiple frames and then masked into 3D
5. Volume for each food blob is then computed

**Pros:**
- Ideally, would achieve the highest potential accuracy 
- Would have a great visualization for senior design

**Cons:**
- Computing time would be really heavy and possibly infeasible for the average user
- Would require more advanced techniques to achieve model

---

### User-Feedback Guided Model

**Idea:** User feedback would be used to generalize the portion sizes for each food type on the plate. This would guide the model into estimating the portion size using the user's eye as the computer vision model.

**Examples:**
- "Do the mashed potatoes seem more like 1/2 scoops, 1 scoop, or 2+ scoops?"
- "Is there <5 chicken nuggets on the plate or >5?"
- "Please choose small, medium, or large portion size for the pasta?"

**This would work by...**
- The LLM being able to phrase the questions to the user
- The LLM being able to interpret the responses and then make decisions on portion sizes

**Pros:**
- More basic method where the whole problem of image segmentation would not be an issue
- The human eyes are always the most accurate, and user answers can guide the user

**Cons:**
- Would require more user effort and energy
- Would be very general and not highly accurate as the LLM is in full control without any specific quantity measures for portion estimates

---

## Current Model Testing Plan

- Collect a dataset of plates from multiple UConn dining halls where the true weights of each food item on the plate are known by measuring on a scale
- Also need to make sure to take pictures of the food plate altogether and possibly of each item individually (this needs to be done using a single image approach as well as the dual image approach to test multiple model solutions)
- Then compare the model estimate of the image to the ground truth being what was recorded as the weights and the calculated nutritional value
- Metrics for capturing and testing error would be mean squared error or mean absolute percentage error
- Another testing method would be user clarity on the use of the app and UI

## Plans for the Future

- Should we consider the 3D reconstruction model solution for the best possible accuracy results?
- At what latency/computing time does accuracy return not become a factor
- Can we create our own learning regression model at some point when enough images/datasets are captured?

## References

- https://www.cs.auckland.ac.nz/courses/compsci773s1t/lectures/773-GG/topCS773.htm
- https://people.scs.carleton.ca/~c_shu/Courses/comp4900d/notes/simple-stereo.pdf
- https://pub.mdpi-res.com/sensors/sensors-22-09050/article_deploy/html/images/sensors-22-09050-g001-550.jpg?1669128869
- https://paulbourke.net/stereoscopy/stereorender/diagram.gif







