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

## Future Sections
Future sections of this wiki will aim to dive deeper into:
- Approaches to portion estimation (single photo, dual image, short video, depth API's)
- HuskyEats API
- Further problem research
- Full model pipeline
- User experience
