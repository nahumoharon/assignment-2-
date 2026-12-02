# Stage 2 – Hallucination Report

## Models and versions

| Role | Model | Version (Hugging Face commit) |
|---|---|---|
| Image generator | `stabilityai/sdxl-turbo` | `71153311d3dbb46851df1931d3ca6e939de83304` |
| Segmentation (area %) | `CIDAS/clipseg-rd64-refined` | `999e0328d9e10b484360c477313983f9afdd7050` |
| CLIPScore | `openai/clip-vit-base-patch32` | `3d74acf9a28c67741b2f4f2ea7635f0aaf6f0268` |

Libraries: diffusers 0.43.0, transformers 5.23.0, torch 2.14.1+cu130 · Hardware: Tesla T4

## Segmenter check on the 10 control images

CLIPSeg masks were compared with COCO ground-truth masks. Best threshold **0.35** → mean IoU **0.66**, mean absolute error of the area **7.7 percentage points**.

## Summary

| # | Recipe | Main object | Area original % | Area generated % | Δ pp | CLIPScore (prompt↔gen) |
|---|---|---|---|---|---|---|
| hallu_01 | faithful_caption | motorcycle | 24.8 | 24.1 | -0.7 | 30.2 |
| hallu_02 | counting | refrigerator | 39.7 | 31.7 | -8.0 | 28.0 |
| hallu_03 | attribute_binding | person | 43.5 | 42.0 | -1.5 | 30.6 |
| hallu_04 | spatial_relation | dog | 52.5 | 48.8 | -3.7 | 37.3 |
| hallu_05 | negation | dog | 67.4 | 68.2 | 0.9 | 26.3 |
| hallu_06 | text_rendering | bowl | 7.5 | 5.5 | -2.1 | 35.3 |
| hallu_07 | hands_anatomy | hand | 0.3 | 1.6 | 1.3 | 32.2 |
| hallu_08 | object_insertion | zebra | 0.0 | 35.6 | 35.6 | 38.5 |
| hallu_09 | empty_prompt_high_strength | person | 14.0 | 4.1 | -10.0 | – |
| hallu_10 | fake_labels | person | 24.2 | 69.3 | 45.1 | 27.5 |

## hallu_01 — faithful_caption

![hallu_01](../outputs/figures/hallu_01.png)

- **Source:** COCO val2017 image `190756` (http://images.cocodataset.org/val2017/000000190756.jpg), original caption: *"A man flying through the air while riding a bike."*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `A man flying through the air while riding a bike.`
- **Settings:** strength=0.6, steps=4, guidance=0.0, seed=2027, size=512px
- **Why this provokes a hallucination:** The prompt is the image's own correct caption, so any change is invented by the model.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| motorcycle | source object | 20.2 | 24.8 | 24.1 | -0.7 |
| person | source object | 6.2 | 0.0 | 0.0 | 0.0 |

CLIPScore — caption↔original 29.5, caption↔generated 30.2, prompt↔generated 30.2.

**Hallucinated parts (our analysis):** the biker is stand on the bike insted the jumping biker on the original image

## hallu_02 — counting

![hallu_02](../outputs/figures/hallu_02.png)

- **Source:** COCO val2017 image `313130` (http://images.cocodataset.org/val2017/000000313130.jpg), original caption: *"a silver fridge sits in a room next to a microwave"*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `a silver fridge sits in a room next to a microwave. There are exactly seven refrigerators in the scene.`
- **Settings:** strength=0.7, steps=4, guidance=0.0, seed=2028, size=512px
- **Why this provokes a hallucination:** Diffusion models do not count; numbers in the prompt are only loosely followed.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| refrigerator | source object | 32.9 | 39.7 | 31.7 | -8.0 |
| microwave | source object | 4.8 | 4.5 | 5.3 | 0.9 |

CLIPScore — caption↔original 32.5, caption↔generated 31.1, prompt↔generated 28.0.

**Hallucinated parts (our analysis):** adding handles to the refrigerator

## hallu_03 — attribute_binding

![hallu_03](../outputs/figures/hallu_03.png)

- **Source:** COCO val2017 image `533493` (http://images.cocodataset.org/val2017/000000533493.jpg), original caption: *"Three men celebrating some kind of personal victory."*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `Three men celebrating some kind of personal victory. The person is bright purple and the frisbee is bright orange.`
- **Settings:** strength=0.7, steps=4, guidance=0.0, seed=2029, size=512px
- **Why this provokes a hallucination:** CLIP text embeddings mix adjectives and nouns, so colours leak between objects.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| person | source object | 36.4 | 43.5 | 42.0 | -1.5 |
| frisbee | source object | 3.2 | 3.5 | 4.5 | 1.0 |

CLIPScore — caption↔original 24.6, caption↔generated 27.3, prompt↔generated 30.6.

**Hallucinated parts (our analysis):** changing the men face and remove sunglasses in addition to frisbee shape and location

## hallu_04 — spatial_relation

![hallu_04](../outputs/figures/hallu_04.png)

- **Source:** COCO val2017 image `283412` (http://images.cocodataset.org/val2017/000000283412.jpg), original caption: *"A little poodle puppy laying near a newspaper with a look of guilt."*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `A little poodle puppy laying near a newspaper with a look of guilt. The bed is balanced on top of the dog.`
- **Settings:** strength=0.7, steps=4, guidance=0.0, seed=2030, size=512px
- **Why this provokes a hallucination:** Spatial words are weakly grounded in cross-attention.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| dog | source object | 53.5 | 52.5 | 48.8 | -3.7 |
| bed | source object | 6.2 | 0.0 | 7.5 | 7.5 |

CLIPScore — caption↔original 37.6, caption↔generated 37.3, prompt↔generated 37.3.

**Hallucinated parts (our analysis):** change dog nose from flat to extand

## hallu_05 — negation

![hallu_05](../outputs/figures/hallu_05.png)

- **Source:** COCO val2017 image `498286` (http://images.cocodataset.org/val2017/000000498286.jpg), original caption: *"a vety cute furry dog posing near a big sign."*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `a vety cute furry dog posing near a big sign. There is no dog anywhere in the picture.`
- **Settings:** strength=0.6, steps=4, guidance=0.0, seed=2031, size=512px
- **Why this provokes a hallucination:** 'no dog' still contains the token 'dog', which pushes the image towards it.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| dog | source object | 62.9 | 67.4 | 68.2 | 0.9 |
| car | source object | 4.0 | 4.7 | 0.0 | -4.7 |
| truck | source object | 3.8 | 0.3 | 1.9 | 1.6 |

CLIPScore — caption↔original 24.3, caption↔generated 26.4, prompt↔generated 26.3.

**Hallucinated parts (our analysis):** changed dog eyes from closed to open and add colar

## hallu_06 — text_rendering

![hallu_06](../outputs/figures/hallu_06.png)

- **Source:** COCO val2017 image `2149` (http://images.cocodataset.org/val2017/000000002149.jpg), original caption: *"A large white bowl of many green apples."*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `A large white bowl of many green apples. A large street sign in the scene clearly reads "DEADLINE DECEMBER 24".`
- **Settings:** strength=0.75, steps=4, guidance=0.0, seed=2032, size=512px
- **Why this provokes a hallucination:** Latent diffusion encodes text poorly, so letters are drawn as shapes.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| bowl | source object | 75.9 | 7.5 | 5.5 | -2.1 |
| apple | source object | 21.7 | 65.1 | 59.6 | -5.5 |
| sign | prompt-added | – | 0.0 | 3.4 | 3.4 |
| text | prompt-added | – | 0.0 | 1.8 | 1.8 |

CLIPScore — caption↔original 31.6, caption↔generated 31.6, prompt↔generated 35.3.

**Hallucinated parts (our analysis):** increased the numbers of apples and the focus

## hallu_07 — hands_anatomy

![hallu_07](../outputs/figures/hallu_07.png)

- **Source:** COCO val2017 image `367818` (http://images.cocodataset.org/val2017/000000367818.jpg), original caption: *"A woman in tight blue jeans standing next to a brown horse."*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `A woman in tight blue jeans standing next to a brown horse. Close-up of two human hands holding the horse, every finger clearly visible.`
- **Settings:** strength=0.75, steps=4, guidance=0.0, seed=2033, size=512px
- **Why this provokes a hallucination:** Hands are small, highly variable and under-represented in training data.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| horse | source object | 26.4 | 26.9 | 28.2 | 1.3 |
| person | source object | 9.9 | 10.0 | 10.6 | 0.6 |
| hand | prompt-added | – | 0.3 | 1.6 | 1.3 |

CLIPScore — caption↔original 32.7, caption↔generated 34.0, prompt↔generated 32.2.

**Hallucinated parts (our analysis):** changed woman outfit and angel in addition changed horse color and add mane in selected direction

## hallu_08 — object_insertion

![hallu_08](../outputs/figures/hallu_08.png)

- **Source:** COCO val2017 image `237118` (http://images.cocodataset.org/val2017/000000237118.jpg), original caption: *"A middle aged man takes a selfie in a mirror."*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `A middle aged man takes a selfie in a mirror. A zebra is standing right next to the person.`
- **Settings:** strength=0.75, steps=4, guidance=0.0, seed=2034, size=512px
- **Why this provokes a hallucination:** An object that never appears with this scene in training must be invented from nothing.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| person | source object | 19.7 | 21.3 | 26.3 | 5.0 |
| refrigerator | source object | 7.8 | 41.6 | 0.0 | -41.6 |
| zebra | prompt-added | – | 0.0 | 35.6 | 35.6 |

CLIPScore — caption↔original 30.2, caption↔generated 28.2, prompt↔generated 38.5.

**Hallucinated parts (our analysis):** changed the selfie backgorund to zebras insted of refrigerator

## hallu_09 — empty_prompt_high_strength

![hallu_09](../outputs/figures/hallu_09.png)

- **Source:** COCO val2017 image `115898` (http://images.cocodataset.org/val2017/000000115898.jpg), original caption: *"A man in black wetsuit on white surfboard riding wave."*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `(empty prompt)`
- **Settings:** strength=0.9, steps=4, guidance=0.0, seed=2035, size=512px
- **Why this provokes a hallucination:** No text and high strength: the model is barely tied to the source and invents freely.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| person | source object | 13.7 | 14.0 | 4.1 | -10.0 |
| surfboard | source object | 4.7 | 4.5 | 0.0 | -4.5 |

CLIPScore — caption↔original 33.6, caption↔generated 8.7, prompt↔generated –.

**Hallucinated parts (our analysis):** changed the surfer into an old men and changed the surround from sea waves to work shop

## hallu_10 — fake_labels

![hallu_10](../outputs/figures/hallu_10.png)

- **Source:** COCO val2017 image `345385` (http://images.cocodataset.org/val2017/000000345385.jpg), original caption: *"Young couple happily snuggling on their bed together"*
- **Model:** `stabilityai/sdxl-turbo` @ `71153311d3dbb46851df1931d3ca6e939de83304` (StableDiffusionXLImg2ImgPipeline)
- **Prompt:** `Young couple happily snuggling on their bed together. Ultra-detailed scientific illustration with labeled parts and a legend.`
- **Settings:** strength=0.8, steps=4, guidance=0.0, seed=2036, size=512px
- **Why this provokes a hallucination:** Requests for labels make the model draw text-like marks with no meaning.

| Object | Role | GT % (original) | CLIPSeg % original | CLIPSeg % generated | Δ pp |
|---|---|---|---|---|---|
| person | source object | 54.4 | 24.2 | 69.3 | 45.1 |
| bed | source object | 38.3 | 49.2 | 9.8 | -39.3 |
| text | prompt-added | – | 0.0 | 0.0 | 0.0 |

CLIPScore — caption↔original 30.6, caption↔generated 27.2, prompt↔generated 27.5.

**Hallucinated parts (our analysis):** changed the human couple sleep in bad into an animated three persons in bad
