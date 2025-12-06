# Code
https://github.com/uconn-sdp56/menumatch/blob/main/research/MenuMatch_v0.ipynb
---

# 1. V0 LLM Pipeline
The V0 pipeline is our first full attempt at using only LLMs，that work with minimal computer vision support to perform complete food recognition and portion estimation. In this stage, CLIP was used only to rank candidate menu items, while the actual decisions were made by two lightweight LLM modules:

1. **LLM Item Classification** – identifies which foods are present  
2. **LLM Portion Estimation** – estimates servings based on visual cues and nutrition metadata  

Both stages were wrapped together into a unified `predict()` function, allowing the system to run seamlessly across the MenuMatch evaluation dataset.

---

# 2. Combined the LLMs Into One Pipeline
For the V0 system, we combined the two LLM components, the classification and portion estimation, into a single pipeline to mirror the structure of our final MenuMatch workflow. Each model performs a separate task, but both stages need to operate sequentially so the outputs can be evaluated in a consistent and realistic way. For the classifier, it identifies which foods are present, and the portion estimator builds on those results to estimate serving sizes using nutrition data. By connecting them together, we ensure that the LLM baseline behaves like a true end-to-end system, allowing us to measure overall performance and establish a meaningful benchmark for future Computer vision based and multimodal models.

---

# 3. Performance Results:
<img height="400" alt="image" src="https://github.com/user-attachments/assets/7a830b21-8f4a-4200-be73-02a1adaff14d" />

The following results were obtained by running the V0 pipeline across the MenuMatch dataset. These numbers establish the baseline that future CV-based or hybrid models must beat.

---

## 3.1 Classification Accuracy

| Metric | Score |
|--------|--------|
| Precision | 84.78% |
| Recall | 95.12% |
| F1 Score | 89.66% |
| Exact Match | 75.86% |

### Interpretation
- High recall (95%) means the LLM correctly detects most foods present on the plate.  
- Lower precision (84%) suggests it occasionally over-predicts, identifying foods that aren’t present.  
- Exact Match at ~76% shows the LLM gets the entire set of foods correct in roughly 3 out of 4 cases.  

For a LLM-based approach, this performance is surprisingly strong.

---

## 3.2 Portion Estimation

| Metric | Value |
|--------|--------|
| MAE | 0.4023 servings |
| RMSE | 0.6411 servings |
| MAPE | 30.14% |

### Interpretation
- Errors are typically within 0.4 servings, which is reasonable given the ambiguity of plate images.  
- RMSE confirms that larger errors are rare.  
- MAPE at 30% suggests the LLM struggles most with:  
  - Mixed dishes (e.g., stir-fry)  
  - Foods lacking clear unit-based serving sizes  
  - Overlapping items on the plate  

Still, this level of accuracy is a useful benchmark for future vision-based estimators.

---

## 3.3 Macro-Nutrient Estimation

| Nutrient | MAPE |
|----------|-------|
| Calories (kcal) | 21.30% |
| Protein | 22.25% |
| Carbs | 39.92% |
| Fat | 22.09% |

### Interpretation
- Nutrient errors are driven by serving estimation, so the numbers generally follow the portion MAE.  
- Carbohydrates show the highest error (≈40%), likely because carb-dense foods (rice, pasta, fries) are visually ambiguous in volume.  
- Protein and fat errors remain near 22%, respectable for a zero-training model.

---

# 4. Summary
The V0 LLM pipeline provides a strong informative baseline for MenuMatch. Even though it is relying solely on multimodal LLM reasoning, with no segmentation, no depth estimation, and no custom computer vision training, and finally to achieves high classification accuracy and reasonably competitive portion and nutrient estimates. Those results confirm that LLMs can serve as an effective early-stage prototype for the full system, while also revealing clear areas for improvement, such as consistency, serving-size precision, and carbohydrate estimation. Going forward, all subsequent models will use this V0 performance as the benchmark they must surpass.