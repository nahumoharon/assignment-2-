# Stage 2 – Hallucinations in an Image-Generation Model

**Programming Applications – Final Assignment 2026** · Team: _<Nahum Oharon 038837514>_

We take real photos from **COCO 2017** that contain at least two objects. We ask **SDXL-Turbo** to redraw them with prompts designed to make it hallucinate. Then we measure, with **CLIPSeg**, what percentage of each image every object covers before and after.

| | |
|---|---|
| Dataset | [COCO 2017 validation](https://cocodataset.org) – 20 images with ≥ 2 object categories, each ≥ 3 % of the image |
| Originals | 10 **source** images (modified) + 10 **control** images (untouched, used to validate the segmenter) |
| Generator | [`stabilityai/sdxl-turbo`](https://huggingface.co/stabilityai/sdxl-turbo), image-to-image, 4 steps, guidance 0 |
| Segmentation (object area %) | [`CIDAS/clipseg-rd64-refined`](https://huggingface.co/CIDAS/clipseg-rd64-refined), CLIP-based, text-prompted |
| Image–text score | [`openai/clip-vit-base-patch32`](https://huggingface.co/openai/clip-vit-base-patch32) (CLIPScore) |

The exact model versions (Hugging Face commit hashes) and library versions are recorded in `results/environment.json` and `results/REPORT.md`.

## Results

➡️ **[results/REPORT.md](results/REPORT.md)**. For each of the 10 hallucinated images, the report gives the model and version, the exact prompt and settings, the area % of each object (original vs hallucinated), CLIPScore, and our description of what was hallucinated.

![summary](outputs/figures/summary.png)

## The 10 hallucination recipes

| # | Recipe | What it provokes |
|---|---|---|
| 01 | faithful_caption | details invented even with the image's own correct caption |
| 02 | counting | "exactly seven …" → wrong number of instances |
| 03 | attribute_binding | purple/orange colours leaking to the wrong object |
| 04 | spatial_relation | "A on top of B" ignored, or the objects fused |
| 05 | negation | "no X" → X still drawn |
| 06 | text_rendering | a sign with misspelled or gibberish text |
| 07 | hands_anatomy | extra or fused fingers |
| 08 | object_insertion | a malformed zebra, or its stripes leaking onto other objects |
| 09 | empty_prompt_high_strength | the model invents the scene |
| 10 | fake_labels | pseudo-text labels and a fake legend |

## Repository layout

```
stage2_hallucinations.ipynb   # the whole pipeline, documented cell by cell
requirements.txt
data/original/sources/        # 10 originals that were modified (512×512 centre crops)
data/original/controls/       # 10 untouched originals
outputs/hallucinated/         # 10 generated images + a .json sidecar each (prompt, seed, model, settings)
outputs/figures/              # side-by-side figures with CLIPSeg masks and area %
results/
  REPORT.md                   # final analysis
  metadata.jsonl              # every generation's exact prompt/settings (for cross-checking)
  object_areas.csv            # area % per object, original vs hallucinated (+ COCO ground truth)
  clipscore.csv
  segmenter_calibration.csv   # CLIPSeg vs COCO ground truth on the controls
  hallucination_notes.csv     # our qualitative observations
  selection.json, environment.json
```

## How to reproduce

**Google Colab (recommended):** open `stage2_hallucinations.ipynb` → *Runtime → Change runtime type → T4 GPU* → *Run all*. It takes about 10–15 minutes. The last cell downloads `stage2_repo.zip` with every output, ready to upload here.

**Locally (NVIDIA GPU with ≥ 12 GB):**
```bash
pip install -r requirements.txt
jupyter notebook stage2_hallucinations.ipynb
```

Everything is seeded (`SEED = 2026`), so the same images and outputs come back on every run.

## Licences and credits

COCO images are © their Flickr authors under the Creative Commons licence stored for each image in `results/selection.json`. SDXL-Turbo is released under the Stability AI non-commercial research licence. We use it here for coursework only.

_A coding assistant helped draft parts of the code. We reviewed, documented and ran every cell ourselves._
