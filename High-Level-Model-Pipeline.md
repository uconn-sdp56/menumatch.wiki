<img height="400" alt="image" src="https://github.com/user-attachments/assets/bc01152e-6069-40ce-9b7c-9ed3346bd899" />

## 1. Overview

This page describes the end-to-end high level model pipeline used in MenuMatch, our dining hall meal recognition and nutrition estimation system. The goal of this pipeline is to transform a single meal image input from the user, and combine it with contextual metadata, to produce structured nutritional outputs that can be logged, analyzed, and used for recommendations. The pipeline connects our front-end, the HuskyEats API, a multi-item classifier, and a portion estimation module into a coherent flow. This high-level pipeline also serves as the foundation for evaluating alternative model variants, including our LLM and volume-based approaches.

---

## 2. Inputs

The system starts with four key inputs. These inputs fall into two groups: the meal image itself and the context metadata that defines where and when the meal occurred.

### 2.1 Image

The meal image is captured by the user through the MenuMatch application interface. It contains all visual information about the foods present on the plate. This image is passed directly into the Multi-item Classifier, which is responsible for recognizing what foods are present.

### 2.2 `dining_hall_id`

`dining_hall_id` identifies which UConn dining hall the user is visiting (e.g., Northwest, South, Putnam). Different dining halls offer different menus, so this parameter is used to query the correct set of menu items for that location.

### 2.3 `meal_time`

`meal_time` describes the meal period (Breakfast, Lunch, Dinner, Late Night). Menus differ across these periods, and restricting the candidate list based on meal time helps eliminate foods that are not served at that time.

### 2.4 `date`

`date` specifies the calendar date of the meal. Since menus rotate daily, this ensures that the pipeline retrieves the correct menu for that specific day.

> In this design, the contextual metadata (dining_hall_id, meal_time, and date) does not go into the classifier directly. Instead, it is used to query the HuskyEats API for the relevant menu items.

---

## 3. Menu Retrieval (HuskyEats API – `GET /menus`)

The first processing step for the metadata is a call to the HuskyEats API – `GET /menus` endpoint. Given `dining_hall_id`, `meal_time`, and `date`, this endpoint returns the list of all menu items served at that dining hall during that meal period on that day.

### This design provides several benefits:

- **Reduced search space**  
  The classifier does not need to consider every possible food item. Instead, it only needs to be distinguished between items that are actually available on that menu.

- **Real-world consistency**  
  Because the prediction space is tied to the live menu, the model’s outputs are naturally aligned with what students can realistically be eating in that setting.

The resulting Menu Items (e.g., a list of dish names and IDs) are forwarded to the Multi-item Classifier as its candidate label set.

---

## 4. Multi-Item Classifier

The Multi-item Classifier is the core ML component responsible for recognizing multiple foods in a single image. Unlike single-label classifiers, our system must handle the fact that one plate can contain several different items (such as an entree, sides, and a dessert).

### Inputs

- The meal **image**  
- The **menu item list** from `GET /menus`

Using the image, the classifier extracts visual features and matches them against the menu-constrained candidate set. Instead of trying to predict any food in the world, it only predicts among the items actually served at that dining hall and time. This significantly improves accuracy, also reduces confusion between visually similar foods. 

### The output of this component is:
- **Classified Items** — the subset of menu items that the model believes are present on the plate.

The classifier extracts visual features and matches them against the menu-constrained set, significantly improving accuracy and reducing confusion between visually similar foods.

From here, the pipeline branches into two paths:   
1. Nutrition lookup  
2. Portion estimation

---

## 5. Nutrition Information Retrieval (HuskyEats API – `GET /menuitem`)

One branch of the Classified Items output is sent to the HuskyEats API – `GET /menuitem` endpoint. For each classified item, this endpoint returns detailed nutrition information, such as:

- calories per serving  
- macro nutrients (protein, carbs, fat)  
- ingredients  
- standardized serving size  

This separation of responsibilities is intentional: the vision model’s job is to recognize what the foods are, while the HuskyEats API provides authoritative information about what is in those foods and how a standard serving is defined.The API response is aggregated into Nutrition Info Per Item, which becomes one of the inputs for the portion estimation step.

---

## 6. Portion Estimator

The Portion Estimator module combines:

1. **Classified Items** — detected which foods are on the plate  
2. **Nutrition Info Per Item** — how a standard serving of each food is defined  

Using these two inputs, the Portion Estimator outputs an estimated number of servings for each classified item. In the current high-level design, the Portion Estimator works on top of the recognized items and nutrition metadata; it does not directly process the raw image. This allows us to implement simple or heuristic-based serving estimation now, while still leaving room to plug in more advanced methods (e.g., volume estimation or depth-based models) in future iterations of the pipeline. 

The Portion Estimator produces the final outputs that the rest of the system consumes.

---

## 7. Outputs

### 7.1 Items on Plate
A cleaned and confirmed list of foods that the system believes are present on the user’s plate. This is based on the classifier’s predictions, filtered through the menu and integrated with the portion estimation stage.

### 7.2 Number of Servings Per Item
For each item on the plate, the system estimates how many servings are present, expressed in standardized units defined by the HuskyEats nutrition data. These serving counts are essential for downstream features such as:

- meal logging  
- nutrition summaries  
- personalized recommendations  

---

## 8. Summary

The High-Level Model Pipeline ties together contextual metadata, menu retrieval, multi-item image classification, nutrition lookup, and portion estimation into a single, modular architecture. By constraining classification with real menus and delegating nutrition information to HuskyEats, the system remains both accurate and maintainable. At the same time, the separation between the classifier and the Portion Estimator makes it straightforward to experiment with more advanced models (such as volume estimations pipeline) in future versions of MenuMatch without rewriting the entire pipeline.
