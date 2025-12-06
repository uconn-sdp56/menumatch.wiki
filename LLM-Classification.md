### Code： 
https://github.com/uconn-sdp56/menumatch/blob/main/research/LLM_food_classification.ipynb

## LLM-Based Image Classification

The LLM Classification pipeline represents our first-generation approach to identifying dining hall foods directly from an image using a large language model (LLM). Unlike traditional computer vision models that rely on convolutional networks or pretrained image encoders, this method uses OpenAI’s multimodal models to jointly process the meal image and the list of candidate menu items retrieved from HuskyEats. This made LLMs particularly attractive early in the beginning of this project, when we had very limited labeled training data and needed a classification method that could operate in a most simple and basic setting.

This classifier is built around a single core function: `gpt_item_classification()`, which takes a PIL image, converts it into base64, retrieves the relevant menu items, and sends both the list and the image to an LLM for reasoning. Because UConn dining halls have dramatically different menus across halls, meals, and dates, the LLM never sees the full 2,000+ item menu. Instead, it receives a focused subset pulled via:

```
get_menu_items(hallid, meal, date)
```

This constraint is essential，which it can prevents hallucinations, reduces the decision space, and ensures that the model only selects foods that were actually served during that meal period. This design also mirrors the logic of our later CLIP-based classifier, which similarly relies on menu grounding for improved accuracy.

The LLM is guided by a structured prompt instructing it to:

1. Compare the meal image with the provided list of menu items  
2. Select only items visible on the plate  
3. Assign a confidence value in the range \[0, 1\]  
4. Return all output as strict JSON  

To enforce reliability, we validate the LLM’s output using Pydantic models (`ClassifiedItem` and `ClassificationResult`). This ensures:

- Valid, machine-readable JSON  
- Properly formatted confidence scores  
- Type-safe IDs and item names that can flow directly into evaluation pipelines  

A typical output looks like:

```json
{
  "items": [
    {"id": 117463, "name": "Grilled Chicken Breast", "confidence": 0.92},
    {"id": 400145, "name": "Mixed Greens Salad", "confidence": 0.64}
  ],
  "explanation": "The plate clearly shows sliced grilled chicken and leafy greens."
}
```

Because the output format matches the structure expected by our testing suite, LLM-based classifications can be seamlessly integrated into portion estimation, nutrition scoring, and performance evaluation (precision, recall, Jaccard, etc.). Besides, this compatibility made the LLM classifier a practical tool early in the project, allowing us to generate pseudo-labels, prototype evaluation scripts, and verify the correctness of our downstream processing stages before the computer Vision models were fully developed.

While this LLM approach is flexible and easy to prototype, it has notable limitations:

- Inconsistent confidence calibration across repeated runs  
- Non-deterministic behavior, making reproducibility harder  
- Higher latency and cost compared to running lightweight CV models locally  

For these reasons, the LLM classifier now serves primarily as a baseline against which we compare more robust architectures, such as CLIP scoring and multi-item CV classifiers. Nonetheless, it remains an important part of the research pipeline, especially for rapid experimentation, qualitative error analysis, and understanding how models’ reason about ambiguous dining hall plates. Also as the project evolves, the LLM classifier continues to provide value not only as a benchmarking reference, but also as a flexible “sanity check” system for newly collected samples, edge cases, or rare menu items where CV models may struggle. Its interpretability and zero-training setup make it a reliable companion tool throughout ongoing development.