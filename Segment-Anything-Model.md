```python
# Install Segment Anything and dependencies
# (Uncomment the line below if running in a fresh environment like Colab)
# !pip install git+https://github.com/facebookresearch/segment-anything.git opencv-python matplotlib torch torchvision torchaudio
```

```python
# Basic SAM predictor: point or box prompt -> mask

import torch
import cv2
import matplotlib.pyplot as plt
from segment_anything import sam_model_registry, SamPredictor

# ---- Load model ----
sam_checkpoint = "sam_vit_h_4b8939.pth"  # path to SAM checkpoint
model_type = "vit_h"

sam = sam_model_registry[model_type](checkpoint=sam_checkpoint)
sam.to(device="cuda" if torch.cuda.is_available() else "cpu")

predictor = SamPredictor(sam)

# ---- Load image ----
image_path = "example.jpg"
image_bgr = cv2.imread(image_path)
image_rgb = cv2.cvtColor(image_bgr, cv2.COLOR_BGR2RGB)

predictor.set_image(image_rgb)

# ---- Define prompts ----
# Example 1: point prompt (single foreground point)
input_point = np.array([[350, 220]])              # (x, y) in image coords
input_label = np.array([1])                       # 1 = foreground, 0 = background

# Example 2: box prompt (x0, y0, x1, y1)
input_box = np.array([100, 80, 400, 380])

# ---- Predict with point prompt ----
masks_point, scores_point, logits_point = predictor.predict(
    point_coords=input_point,
    point_labels=input_label,
    multimask_output=True,   # return multiple candidate masks
)

# ---- Predict with box prompt ----
masks_box, scores_box, logits_box = predictor.predict(
    box=input_box[None, :],  # box must be shape (N, 4)
    multimask_output=True,
)

# ---- Visualize one of the masks ----
def show_mask(mask, ax, alpha=0.6):
    h, w = mask.shape[-2:]
    mask_image = mask.reshape(h, w, 1) * [30 / 255, 144 / 255, 255 / 255]
    ax.imshow(mask_image, alpha=alpha)

def show_points(coords, labels, ax, marker_size=375):
    pos_points = coords[labels == 1]
    neg_points = coords[labels == 0]
    ax.scatter(pos_points[:, 0], pos_points[:, 1], color="green", marker="*", s=marker_size, edgecolor="white", linewidth=1.25)
    ax.scatter(neg_points[:, 0], neg_points[:, 1], color="red", marker="*", s=marker_size, edgecolor="white", linewidth=1.25)

def show_box(box, ax):
    x0, y0, x1, y1 = box
    ax.add_patch(plt.Rectangle((x0, y0), x1 - x0, y1 - y0,
                               edgecolor="yellow", facecolor=(0, 0, 0, 0), lw=2))

fig, ax = plt.subplots(1, 2, figsize=(14, 7))

# Left: point prompt result
ax[0].imshow(image_rgb)
show_mask(masks_point[0], ax[0])
show_points(input_point, input_label, ax[0])
ax[0].set_title(f"Point Prompt, score={scores_point[0]:.3f}")
ax[0].axis("off")

# Right: box prompt result
ax[1].imshow(image_rgb)
show_mask(masks_box[0], ax[1])
show_box(input_box, ax[1])
ax[1].set_title(f"Box Prompt, score={scores_box[0]:.3f}")
ax[1].axis("off")

plt.tight_layout()
plt.show()
```

```python
# Automatic mask generation with SAM (no prompts)

import torch
import cv2
import matplotlib.pyplot as plt
import numpy as np
from segment_anything import sam_model_registry, SamAutomaticMaskGenerator

# ---- Load model ----
sam_checkpoint = "sam_vit_h_4b8939.pth"  # path to SAM checkpoint
model_type = "vit_h"

sam = sam_model_registry[model_type](checkpoint=sam_checkpoint)
sam.to(device="cuda" if torch.cuda.is_available() else "cpu")

mask_generator = SamAutomaticMaskGenerator(
    model=sam,
    points_per_side=32,
    pred_iou_thresh=0.88,
    stability_score_thresh=0.95,
    min_mask_region_area=100  # filter out tiny masks
)

# ---- Load image ----
image_path = "example.jpg"
image_bgr = cv2.imread(image_path)
image_rgb = cv2.cvtColor(image_bgr, cv2.COLOR_BGR2RGB)

# ---- Generate masks ----
masks = mask_generator.generate(image_rgb)
print(f"Generated {len(masks)} masks")

# ---- Visualize all masks overlaid ----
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

plt.figure(figsize=(10, 10))
plt.imshow(image_rgb)
show_anns(masks)
plt.axis("off")
plt.tight_layout()
plt.show()
```


COMPLETE THIS PAGE AND TURN INTO NOTEBOOK, SPLIT UP CODE BLOCKS TO WHAT IS RELEVANT