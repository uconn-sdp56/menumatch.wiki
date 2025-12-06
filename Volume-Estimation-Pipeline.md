<img height="80" alt="image" src="https://github.com/user-attachments/assets/c733309d-787e-4d31-8167-ea6fa382893e" />

## Problem Statement: Portion Size Estimation

**Given the current app functionality, it is difficult to estimate portion sizing from a single top-down RGB image as...**
- No depth information is given
- No reference object to be used as a scale for the items on the plate
- Lighting and camera angles may vary by image
- One top down image does not provide 3D depth for sizing of each food item on the plate

Because of this, the same picture could represent very different real-world amounts of food, even if the classification is fully correct.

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
- No special hardware beyond a basic phone camera (some cameras do not have LiDAR sensors)
- Should be able to work in reasonably dark environments or even awkward phone camera angles

## Current Pipeline
As the pipeline stands right now, we plan to use OpenCV to detect the plate first in order to first identify where the plate is even located in the image. This is roughly done by using HoughCircles and choosing the biggest circle found. We then plan to segment the plate using Mark R-CNN or SAM, both of which are segmentation models. This will allow the plate to be sectioned off into segments, where each segment represents a different category of food. We will lastly then calculate the volume of each food segment on the plate, which later gets converted into the weight using known density values. This is the initial pipeline, and we are aware of possible changes that might need to be made as the project progresses.  
