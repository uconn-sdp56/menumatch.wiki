## Introduction
CLIP (Contrastive Language-Image Pretraining) is an open-source computer vision released by OpenAI in Janurary 2021. It is used to measure how well an image matches a text description, essentially outputting a similarity score between text and image embeddings.

Naturally, for our use case, CLIP was one of the first things we thought of. Our main input is an image, and using our HuskyEats API, we are able to get menus to classify from that only contain 20-50 items. Since our menu items are the names of foods (e.g. pasta, chicken breast, hamburger), it will be useful to create different text variants of each menu item (e.g. "a plate of \_\_\_" or "\_\_\_ on a plate"). Then, we would score these variants' text embeddings to the image embedding, and the highest scores would indicate (hopefully) what is likely on the plate.

## Code
https://github.com/uconn-sdp56/menumatch/blob/main/research/CLIP_scoring.ipynb

### Import model
```python3
import open_clip

model, _, preprocess = open_clip.create_model_and_transforms(
  "ViT-B-32", pretrained="laion2b_s34b_b79k", device='cpu'
)

tokenizer = open_clip.get_tokenizer("ViT-B-32")
```
First, we need to define and import the model from the `open_clip` library. "ViT-B-32" means we are using a Vision Transformer (ViT) of base size (B), with 32 pixel patches. This model is pretty moderate in size and speed, but lacks the accuracy of much bigger ViT models.

### Menu Items and Prompts
```python3
menu_items = get_menu_items(dining_hall_id, meal, date)

menu_items_names = [item["name"] for item in menu_items]

clip_prompts = [
  "a photo of {}",
  "a plate of {}",
  "{} on a plate",
  "cafeteria serving of {}",
  "dining hall style {}",
]
```
This block of code fetches the dining hall menu for the classification problem. We also define a list of prompts, where each `{}` is where a menu item will be inserted in. For example, if we have 30 menu items, these 5 prompts will create 150 variants to do the CLIP scoring against our image.

```python3
item_variants, variant_pointers = [], []
for idx, item in enumerate(menu_items_names):
  for p in clip_prompts:
    item_variants.append(p.format(item))
    variant_pointers.append(idx)
variant_pointers = np.array(variant_pointers)
```
Next, we create all of the menu item prompt variants, and make sure to point them to what menu item they represent to use later in the code.

### Create Embeddings and Score
```python3
# generate text embeddings
text_tokens = tokenizer(item_variants).to('cpu')
text_emb = model.encode_text(text_tokens)
text_emb = text_emb / text_emb.norm(dim=-1, keepdim=True)

# generate image embedding
img_emb = clip_image_embed(pil_image, model, preprocess)
```
Here, we are simply using the model we defined at the start to create embeddings for all of the text variants, as well as the image. As we have seen while testing, the text embedding step can actually take quite a while (at least on a CPU, that is). In the future, if we were to use CLIP, we would probably just embed all possible 2100+ unique menu items beforehand, so we don't ever have to deal with embedding these on the fly.

```python3
def rank_items_from_embedding(img_emb, text_emb, menu_items, item_pointers):
    # Compute cosine similarities between image and all text embeddings
    sims = (img_emb @ text_emb.T).squeeze(0)

    # Initialize array for per-item max similarities
    per_item = np.full(len(menu_items), -1e9, dtype=np.float32)

    # Move tensor to CPU and convert to numpy for easy indexing
    sims_cpu = sims.detach().float().cpu().numpy()

    # For each menu item, store the maximum similarity from its text variants
    for i in range(len(menu_items)):
        per_item[i] = sims_cpu[item_pointers == i].max()

    # Standardize scores (z-score normalization) to stabilize scaling
    z = (per_item - per_item.mean()) / (per_item.std() + 1e-6)

    # Convert standardized scores to probabilities via softmax
    probs = np.exp(z) / np.exp(z).sum()

    # Sort by descending probability
    sorted_indices = np.argsort(-probs)
    sorted_probs = probs[sorted_indices]

    # Return sorted menu indices and corresponding probabilities
    return sorted_indices, sorted_probs

items_ranked_idxs, items_scores = rank_items_from_embedding(img_emb, text_emb, menu_items_names, variant_pointers)
items_ranked = [
  {
      "name": menu_items[i]["name"],
      "id": menu_items[i]["id"],
      "score": float(items_scores[k])
  }
  for k, i in enumerate(items_ranked_idxs)
]
```
Finally, we define a `rank_items_from_embedding()` function that takes the maximum scored text variant for each menu item in the classification problem. We then rank these embeddings from highest score to least highest score, since high scores resemble a better match between the text and image embeddings.