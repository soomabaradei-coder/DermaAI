# Derma AI Tracker

**[▶ Watch the six-view video](https://soomabaradei-coder.github.io/DermaAI/video.html?v=6-front-back-v2)** · 40 seconds · English narration and captions

[![Play the video showing three front views and three back views with the handheld camera](six-views.svg)](https://soomabaradei-coder.github.io/DermaAI/video.html?v=6-front-back-v2)

[Open the interactive demo](https://soomabaradei-coder.github.io/DermaAI/#demo) · [Six-view guide](https://soomabaradei-coder.github.io/DermaAI/#framing) · [Test results](#test-results) · [Confusion matrices](#confusion-matrices)

**Derma AI Tracker** is a research prototype for dermatology. It answers a specific question about a synthetic image. **What percentage of the visible skin does the outlined lesion cover?** The browser shows the original image, the AI outline and a reference outline so that a clinician can inspect the measurement.

> [!IMPORTANT]
> Use synthetic images only. Do not enter patient photographs. The model has not been clinically validated. It cannot diagnose a skin condition, forecast disease progression or estimate affected body surface area across the whole body.

## Try the demo

1. Open the [demo](https://soomabaradei-coder.github.io/DermaAI/#demo) and select one of eight synthetic examples.
2. Compare **AI outline** with **Reference**. The image generator supplies the reference. **Differences** shows extra areas in orange and missed areas in blue.
3. Review the estimated area and absolute error. **Download AI lesion mask (PNG)** saves the region marked by the model.

You can also open an opaque 256 × 256 synthetic PNG or JPEG up to 4 MB. Images are processed in the browser. A local image has no supplied reference, so the demo cannot calculate its error.

## What is DermaNet?

DermaNet is the name we gave the compact **U-Net–style semantic segmentation model** we built for this project. We implemented it in PyTorch and trained it from scratch without pretrained weights. It follows the established U-Net encoder–decoder design. This implementation does not use YOLO.

A detector can locate a lesion with a rectangle. To measure an irregular area, DermaNet assigns one label to each pixel. The lesion pixels form a filled region called a **mask**. The line around that region is the **AI lesion outline** shown in the demo.

| Pixel label | Meaning | Contribution to the measurement |
| --- | --- | --- |
| 0 · Background | Outside the skin patch | Excluded |
| 1 · Unaffected skin | Visible skin outside the lesion | Denominator |
| 2 · Lesion | Simulated affected skin | Numerator and denominator |

**Lesion area (%) = 100 × lesion pixels ÷ (unaffected skin pixels + lesion pixels)**

In **sample 2**, the model marks 16,300 of 64,689 visible skin pixels, or **25.20%**. The reference contains 16,332 lesion pixels, or **25.25%**. The absolute error is **0.05 percentage points**. The smallest upright rectangle enclosing the AI region would cover 38.41% of visible skin because it includes 8,550 additional pixels. This rectangle illustrates the geometry of the same mask. We did not benchmark a separate detector.

### Network architecture

- **Input** — One 256 × 256 RGB patch, scaled to the range 0 to 1.
- **Encoder** — A fixed color transform and three downsampling stages extract features at progressively coarser resolutions.
- **Decoder** — Upsampling and skip connections combine context with fine detail to recover lesion boundaries.
- **Output** — Three scores per pixel. The highest score determines the class. The demo withholds the percentage if it finds no skin.
- **Size** — 21,203 trainable parameters and 12 fixed color-transform parameters.

## How we trained and refined the model

The original dataset contained 1,000 unique synthetic patches. A generator produced paired skin and lesion masks using six base colors and patterns labeled eczema, psoriasis and vitiligo. These names describe simulated appearances. The model learns one shared lesion class. We checked mask dimensions, binary values, pixel counts, lesion containment and exact duplicate images.

| Synthetic images | Training | Validation | Test | Total |
| --- | ---: | ---: | ---: | ---: |
| With a lesion | 588 | 79 | 83 | 750 |
| Without a lesion | 212 | 21 | 17 | 250 |
| **Total** | **800** | **100** | **100** | **1,000** |

1. **Initial training.** We used random 96 × 96 crops in batches of 16, flips, transposes and mild brightness and color changes. AdamW followed a OneCycle schedule with a peak learning rate of 0.006. Validation selected epoch 27 of 32.
2. **Fine-tuning.** We resumed from that checkpoint for 38 epochs with a peak learning rate of 0.0025. We varied exposure by up to 12% and shifted red and blue gains in opposite directions by up to 6.7%. Validation on original and color-shifted patches selected epoch 38.

The loss combined cross-entropy, 0.75 × lesion Dice loss and 0.25 × skin Dice loss. Checkpoint selection rewarded overlap and penalized area error, false marks on empty images and missing skin. The test images were excluded from training and checkpoint selection.

### Did fine-tuning improve the measurements?

Mean absolute area error is measured in percentage points (pp). Lower values indicate smaller errors.

| Condition | Baseline (pp) | Final model (pp) |
| --- | ---: | ---: |
| Original test images | 0.312 | 0.394 |
| Validation, unchanged | 0.355 | 0.405 |
| Validation, 10% brighter | 3.495 | 2.071 |
| Validation, red +5% and blue −5% | 11.054 | 3.577 |
| Validation, red −5% and blue +5% | 18.300 | 14.992 |

Fine-tuning reduced errors under simulated changes in color and exposure. Error increased slightly on unchanged images. **Color balance remains a major limitation**, particularly when red decreases and blue increases.

## Test results

We evaluated both model versions on the same 100 original test images. After selecting the final model, we checked it on 240 new images from the same generator using seed 20261229. The additional set tests repeatability within this simulation. It provides no clinical validation.

| Metric | Original test | New simulations |
| --- | ---: | ---: |
| Images with a lesion | 83 of 100 | 180 of 240 |
| Three-class pixel accuracy | 99.30% (99.19–99.40) | 99.26% (99.15–99.36) |
| Mean lesion Dice | 97.87% (97.27–98.40) | 97.82% (97.41–98.19) |
| Mean lesion intersection over union (IoU) | 95.96% | 95.86% |
| **Mean absolute area error (pp)** | **0.394 (0.293–0.511)** | **0.362 (0.294–0.438)** |
| Within 1 percentage point | 91 of 100 | 222 of 240 |
| Largest absolute area error (pp) | 3.21 | 5.44 |
| Lesion-free images with any false mark | 7 of 17 | 30 of 60 |

Dice and IoU measure overlap with the reference mask. Each image containing a lesion receives equal weight in these means. Area error includes every image. Parentheses show 95% intervals from 10,000 bootstrap resamples of whole images.

## Confusion matrices

Both matrices use the same **6,553,600 pixels from the 100 original test images**. Rows are generator reference labels. Columns are AI labels. The percentages describe the share of each reference row. The unit of analysis is one pixel.

### Three pixel classes

| Reference / AI | Background | Unaffected skin | Lesion |
| --- | ---: | ---: | ---: |
| **Background** | **772,088 (99.31%)** | 5,245 (0.67%) | 95 (0.01%) |
| **Unaffected skin** | 2,377 (0.06%) | **4,163,788 (99.58%)** | 15,186 (0.36%) |
| **Lesion** | 512 (0.03%) | 22,611 (1.42%) | **1,571,698 (98.55%)** |

Three-class pixel accuracy was **99.30%**. The most frequent error was labeling lesion pixels as unaffected skin.

### Lesion versus all other pixels

| Reference / AI | Lesion | Other pixels |
| --- | ---: | ---: |
| **Lesion** | **1,571,698 (98.55%)** | 23,123 (1.45%) |
| **Other pixels** | 15,281 (0.31%) | **4,943,498 (99.69%)** |

| Binary pixel accuracy | Precision | Sensitivity | Specificity | Pooled Dice |
| ---: | ---: | ---: | ---: | ---: |
| 99.41% | 99.04% | 98.55% | 99.69% | 98.79% |

The binary comparison groups background and unaffected skin together. Pooled Dice combines counts across images before calculating overlap. The model marked small areas in 7 of 17 lesion-free test images. The largest false area covered 0.09% of visible skin.

## Six-view framing guide

[Open the framing guide](https://soomabaradei-coder.github.io/DermaAI/#framing) to practice positioning a mannequin for six views with a handheld camera.

| Region | Front | Back |
| --- | --- | --- |
| Head | 1 · Head, front | 4 · Head, back |
| Upper body | 2 · Upper body, front | 5 · Upper body, back |
| Lower body | 3 · Lower body, front | 6 · Lower body, back |

The guide starts a live preview only after you select **Start preview** and grant permission. The page does not save, transmit or analyze camera frames. The six views demonstrate positioning only. Evaluation covered synthetic patches only. Regional and whole-body photographs remain untested.

Do not sum the six percentages. Overlapping views may count skin twice and some skin may be hidden. A future whole-body measurement would need to account for overlap, unseen regions and surface geometry. Clinical validation would require independent patient images, dermatologist-reviewed reference outlines and repeat measurements across devices and lighting conditions.

## Running the demo

The [live page](https://soomabaradei-coder.github.io/DermaAI/) runs in a current browser. The self-contained [index.html](index.html) includes the WebAssembly model and eight synthetic test samples. You can download the file for offline patch analysis. To include the video offline, save [video.html](video.html) in the same folder. The [video player](https://soomabaradei-coder.github.io/DermaAI/video.html?v=6-front-back-v2) also offers a standalone MP4 download. Use the HTTPS page for the optional camera preview.

The browser model and the ONNX export produced identical pixel labels across all 340 evaluation images. The public repository contains the runnable demonstration and this explanation. It does not include the training archive, training scripts or patient data.
