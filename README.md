# Easy Pantry

Easy Pantry is a computer vision proof of concept that converts a
pantry photograph into a structured inventory.

The final system uses a custom YOLO11n object detector to locate and
classify supported pantry products, a Python counting layer to produce
inventory totals, and Google Gemini to provide a grounded multimodal
interpretation of the detector output.

## Demo

🎥 **Final Demo / Presentation:** [Final Project | Cesar Zaldivar | Easy Pantry ITAI 1378](https://youtu.be/L6lIT42DZiU?si=aAF-R6-uPW2Xv2o6)

📊 **Final Presentation:** [docs/FP_CesarZaldivar_ITAI_1378_Easy_Pantry.pdf](docs/FP_CesarZaldivar_ITAI_1378_Easy_Pantry.pdf)

📓 **Final Notebook:** [notebooks/03_yolo11_finetuning.ipynb](notebooks/03_yolo11_finetuning.ipynb)

## Problem

Households can lose track of pantry inventory, leading to duplicate
purchases, forgotten ingredients, and inefficient grocery planning.

Easy Pantry explores whether a phone photograph can provide a quick,
automated inventory of supported pantry products.

## System Architecture

Phone Photo  
↓  
Frozen YOLO11n Detector  
↓  
Object Detections  
↓  
Inventory Counts  
↓  
Image + Grounded Detector Context  
↓  
Google Gemini  
↓  
Structured Inventory Summary

YOLO remains responsible for detection and inventory counts. Gemini is
used as the interpretation layer and is instructed not to replace the
detector-generated quantities.

## Supported Classes

The final detector supports three custom classes:

- `beverage_container`
- `pasta_box`
- `snack_bag`

The original Blueprint proposed `soda_can`, but development expanded
that category to `beverage_container`.

## Dataset

The final detector uses **Easy Pantry Dataset V1.05**, prepared with
Roboflow.

Final image split:

| Split | Images |
|---|---:|
| Train | 262 |
| Validation | 10 |
| Test | 13 |

Dataset cleanup included correcting malformed annotations, removing
duplicates, restoring missed objects, and performing a strict
structural audit before the final experiments.

## Model Development

The project used controlled experiments rather than assuming that more
compute would improve detection.

Key experiments included:

- **EXP-001:** Diagnostic YOLO11n baseline that exposed annotation issues
- **EXP-002:** Corrected YOLO11n baseline at 640-pixel input
- **EXP-003:** Higher-resolution YOLO11n experiment at 800 pixels
- **EXP-004:** Larger YOLO11s capacity experiment

EXP-002 provided the best development trade-off and was selected as the
final detector.

After model selection, EXP-002 was frozen before the held-out test
evaluation.

## Final Held-Out Test Results

The frozen EXP-002 model was evaluated once on the held-out Easy Pantry
V1.05 test split.

| Metric | Final Result |
|---|---:|
| Precision | 0.706 |
| Recall | 0.791 |
| mAP50 | 0.758 |
| mAP50-95 | 0.516 |

The original Blueprint target was **mAP50 ≥ 0.85**. The final detector
did not fully meet that accuracy target.

The strongest final test class was `pasta_box`.

Additional evaluation artifacts are available in the
[`results/`](results/) directory.

## Inventory Application

The application layer converts accepted YOLO detections into inventory
counts for the three supported classes.

Example output:

```text
EASY PANTRY INVENTORY SUMMARY
=============================================
Beverage Container    : 3
Pasta Box             : 1
Snack Bag             : 27
---------------------------------------------
Total Detected Items  : 31