## Code:
https://github.com/uconn-sdp56/menumatch/blob/main/research/LLM_portion_estimation.ipynb

## LLM-Based Portion Estimation

The LLM Portion Estimation module represents the second stage of our early LLM pipeline, which is responsible for estimating the number of servings for each classified food item on the plate. While the classification model identifies what the foods are, the portion estimator attempts to determine how much of each item is present using a combination of visual reasoning and detailed nutrition metadata retrieved from HuskyEats.

This component is built around the function `gpt_portion_estimation()`, which takes two main inputs:

1. The meal image (converted to base64 for OpenAI's API)  
2. The classification result, enriched with nutrition information for each detected item  

The system automatically retrieves nutrition metadata, before calling the LLM, and which using the function below:

```
get_nutrition_info(item_id)
```

This nutrition information may include serving size (e.g., "4 ounce", "1 burger", "10 PC"), macros, and other descriptive attributes necessary to interpret serving quantities. And by providing the LLM with these structured nutrition profiles, the model can reason about servings using standardized definitions.

Also, in addition to providing structured metadata, the way we format this JSON payload also plays a crucial role in the model’s ability to perform reliable portion estimation. We are by presenting each item with fields such as serving_size, unit, and nutrition per serving, the prompt creates a controlled environment in which the LLM must ground its reasoning in concrete numerical values rather than relying solely on visual guesswork. This can reduces the likelihood of hallucinations and helps the LLM produce estimates that are at least internally consistent with the provided nutrition standards. The design of this metadata-enriched input was particularly important during early development because when model behavior was more unstable and required explicit constraints to guide its reasoning.

The LLM receives a structured prompt that instructs it to:

- Estimate the number of servings only for the items detected during classification  
- Interpret serving-size units correctly (EACH, grams, ounces, cups, etc.)  
- Handle “EACH”-based foods by estimating piece counts and converting to serving fractions  
- Avoid inventing new items or adding inconsistent output fields  
- Return strictly formatted JSON that downstream systems can parse  

A typical output from the LLM looks like:

```json
{
  "servings": [
    { "id": 117463, "name": "Grilled Chicken Breast", "estimated_servings": 1.25 },
    { "id": 400145, "name": "Mixed Greens Salad", "estimated_servings": 0.80 }
  ],
  "explanation": "Portions are estimated relative to the provided serving sizes."
}
```

To ensure robustness, the output is validated using Pydantic models. This enforces:

- Valid JSON structure  
- Correct numeric ranges  
- Typed fields for item IDs, names, and serving values  

Because the final JSON matches the structure expected by the MenuMatch evaluation framework, so the results integrate seamlessly into calorie estimation, macronutrient calculations, and comparative evaluation metrics (MAE, RMSE, PMAE).

While the LLM estimator provides flexibility and fast prototyping, several limitations exist:

- Visual portion estimation is inherently ambiguous, especially for mixed foods  
- Results can vary across runs due to non-deterministic LLM behavior  
- Model performance is sensitive to prompt design and image quality  
- API calls introduce latency and cost relative to lightweight local CV models  

For those reasons, the LLM-based portion estimator now functions primarily as a baseline method that we compare against more advanced computer vision approaches, such as depth estimation and segmentation-based volume models. However, it remains highly valuable for:

- Early-stage validation of downstream components  
- Rapid experimentation  
- Reasoning through ambiguous or rare menu cases  
- Acting as a “sanity check” tool when developing new models  

Finally, as MenuMatch continues to evolve, the LLM portion estimator remains an effective experimental tool and an important reference point for understanding model behavior on real-world dining hall plate images.
