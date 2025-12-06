At a high level, SAM (Segment Anything Model) is a general-purpose image segmentation model that can produce high-quality masks. It can create these masks either interactively, from user prompts like points or boxes, or fully automatically. In MenuMatch, these masks are useful for isolating individual food items on a plate before we run our CLIP-based classifier and portion estimator.

## Interactive Segmentation
In this section, we will demonstrate how SAM can be prompted using the `SamPredictor` API.  

First, import necessary libraries:
```python
import torch
import cv2
import matplotlib.pyplot as plt
import numpy as np
from segment_anything import sam_model_registry, SamPredictor
```
The script begins by loading the model checkpoint:
```python
sam_checkpoint = "sam_vit_h_4b8939.pth"  # path to SAM checkpoint
model_type = "vit_h"
sam = sam_model_registry[model_type](checkpoint=sam_checkpoint)
sam.to(device="cuda" if torch.cuda.is_available() else "cpu")
predictor = SamPredictor(sam)
```
This initializes the ViT-H verison of SAM and moves it to GPU if available. The `SamPredictor` wrapper handles image preprocessing and calling the model.  

Next, the script loads an image with OpenCV, converts it from BGR to RGB, and sets it as the current image for the predictor:
```python
image_path = "example.jpg"
image_bgr = cv2.imread(image_path)
image_rgb = cv2.cvtColor(image_bgr, cv2.COLOR_BGR2RGB)
predictor.set_image(image_rgb)
```
From here, we have two ways of prompting SAM:
- Point prompt:
```python
masks_point, scores_point, logits_point = predictor.predict(
    point_coords=input_point,
    point_labels=input_label,
    multimask_output=True,   # return multiple candidate masks
)
```
The point is a single pixel location that indicates where the object of interest is. Labeling it as `1` marks it as a position point (foreground) and labeling it as `0` marks it as a negative point telling the model not to include that region.
- Box prompt:
```python
masks_box, scores_box, logits_box = predictor.predict(
    box=input_box[None, :],  # box must be shape (N, 4)
    multimask_output=True,
)
```
This creates a bounding box that constrains SAM to focus on a specific region. This can be helpful when multiple objects are near each other, like in our case.  

Then, the predictor can be called for either,  
- The point prompt:
```python
masks_point, scores_point, logits_point = predictor.predict(
    point_coords=input_point,
    point_labels=input_label,
    multimask_output=True,   # return multiple candidate masks
)
```
- The box prompt:
```python
masks_box, scores_box, logits_box = predictor.predict(
    box=input_box[None, :],  # box must be shape (N, 4)
    multimask_output=True,
)
```
Setting the parameter `multimask_output=True` returns multiple candidate masks for each prompt along with confidence scores. Which can be helpful in prompting the model as we can see its thought process through its prediction.  

We have also defined helper functions that utilize Matplotlib to visualize the original image with the mask overlaid, including either the clicked point or the bounding box. Comparing how the model responds to either prompt is useful in our understanding of model behavior and debugging.

### Relevance to MenuMatch
For MenuMatch, this interactive model is helpful during exploratory research and qualitative evaluation. We can click directly on different regions of a plate image and immediately see how well SAM isolated those foods.  
This helps us:
- Inspect segmentation quality for different kinds of foods and lighting conditions.
- Understand where SAM fails (e.g. foods of similar colors, overlapping foods)  

Even if our final production pipeline is fully automatic, having a manual and controllable interface is very helpful for us during development and experimentation.

## Automatic Segmentation
In this section, we will demonstrate how SAM's mask generation can be automated using `SamAutomaticGenerator`.  

Import the necessary libraries:
```python
import torch
import cv2
import matplotlib.pyplot as plt
import numpy as np
from segment_anything import sam_model_registry, SamAutomaticMaskGenerator
```
The setup for this is similar to the interactive model, load the checkpoint and move the model to GPU if available:
```python
sam_checkpoint = "sam_vit_h_4b8939.pth"  # path to SAM checkpoint
model_type = "vit_h"
sam = sam_model_registry[model_type](checkpoint=sam_checkpoint)
sam.to(device="cuda" if torch.cuda.is_available() else "cpu")
```
The difference here is we want to use `SamAutomaticMaskGenerator`:
```python
mask_generator = SamAutomaticMaskGenerator(
    model=sam,
    points_per_side=32,
    pred_iou_thresh=0.88,
    stability_score_thresh=0.95,
    min_mask_region_area=100  # filter out tiny masks
)
```
There are several hyperparameters that control the density and quality of the masks that are generated:
- `points_per_side=32` - This defines a grid of sampling points across the image. Higher values will lead to more candidate masks and more computation.
- `pred_iou_thresh=0.88` - This filters out masks with low predicted IoU relative to the model's own proposals, helping to get rid of noisy segments.
- `stability_score_thresh=0.95` - This removes masks that vary too much under small perturbations, which can improve reliability.
- `min_mask_region_area=100` - This will drop off very small regions, which is useful for ignoring small segments of noise.

Next, we need to load an image using OpenCV and convert it from BGR to RGB.
```python
image_path = "example.jpg"
image_bgr = cv2.imread(image_path)
image_rgb = cv2.cvtColor(image_bgr, cv2.COLOR_BGR2RGB)
```
Now, we can generate our masks using:
```python
masks = mask_generator.generate(image_rgb)
```
This returns a list of mask dictionaries, where each entry includes:
- `segmentation` - a binary mask for on region.
- `area` - the number of pixels in that mask.
- Any other metadata, like bounding boxes and stability scores.

We have defined a helper function `show_anns` to visualize the generated masks. It sorts masks by area and creates an RGBA overlay so all segments can be inspected at once. Larger regions are drawn first, and smaller ones on top, making it easy to see how SAM partitioned the image.
```python
def show_anns(anns):
    if len(anns) == 0:
        return
    sorted_anns = sorted(anns, key=lambda x: x["area"], reverse=True)
    ax = plt.gca()
    h, w = sorted_anns[0]["segmentation"].shape[-2:]
    overlay = np.zeros((h, w, 4))
    for ann in sorted_anns:
        m = ann["segmentation"]
        color = np.concatenate([np.random.rand(3), [0.6]])  # RGBA
        overlay[m] = color
    ax.imshow(overlay)
```
### Relevance to MenuMatch
For MenuMatch, automatic mask generation is the mode that most closely matches a fully automated pipeline. Given a single photo of a plate:
1. SAM's mask generator can break the plate into multiple regions.
1. Each region's masked pixels can be cropped or used to compute embeddings with CLIP.
1. Our classifier can then attempt to label each region as a specific dining hall item.
1. Those labels feed into our portion estimator and nutrition calculation.
Automatic mask generation can be used as a data annotation tool. For example, our team can generate masks for a batch of training images, manually correct the worst cases, and save those masks as ground truth for evaluating MenuMatch's performance.

## Summary
These two approaches show the two main ways we can leverage SAM in our project:
- Interactive segmentation for exploration, debugging, and understanding the model's capabilities on real plate images.
- Automatic mask generation as a core component of a fully automated pipeline that segments each plate into food regions for CLIP classification and portion estimation.