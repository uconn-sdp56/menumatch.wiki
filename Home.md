Welcome to the Menumatch wiki!

MenuMatch is a senior design project focused on making nutrition tracking at UConn dining halls as simple as taking a picture. 
Our vision is simple: we want a fast, efficient, and cheap way to track your nutritional intake at UConn.

This wiki documents our design, decisions, research, models, challenges, and solutions as we build our senior design project for the 2025-2026 year.

## Overview

**As it stands, the MenuMatch pipeline is as follows:**

1. User opens the MenuMatch app and takes a photo of their plate
2. MenuMatch logs the date/time, and the user can input the meal time and the UConn dining hall location
3. Backend HuskyEats retrieves the dining hall menu for that dining hall at that meal time
4. CLIP model classifies and provides its ranking of the food names on the plate
5. An LLM model is used to retrieve the final food identification
6. Nutritional breakdown is displayed on the MenuMatch app

This pipeline works great for identifying the food on the plate, but calculating the nutritional breakdown and portion size estimation is still a big challenge. 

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

## Future Sections
Future sections of this wiki will aim to dive deeper into:
- Approaches to portion estimation (single photo, dual image, short video, depth API's)
- HuskyEats API
- Further problem research
- Full model pipeline
- User experience
