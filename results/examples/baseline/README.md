# EXP-00 — Pretrained YOLO11 Baseline Examples

## Objective

Evaluate the behavior of the pretrained YOLO11 model on representative
Easy Pantry development images before custom fine-tuning.

This experiment establishes a qualitative baseline for comparison with
the later Easy Pantry fine-tuned model.

## Model Configuration

- Model: YOLO11n pretrained
- Fine-tuning: None
- Confidence threshold: 0.25
- Dataset role: Development / validation examples
- Custom Easy Pantry training: None

## Easy Pantry Target Classes

The final Easy Pantry classes are:

- `beverage_container`
- `pasta_box`
- `snack_bag`

The pretrained model does not use these custom classes.

---

## Representative Examples

### Baseline 01 — Generic Object Recognition

results/examples/baseline/Baseline_04.png

**Observed behavior:**

The pretrained model detected two objects as `bottle` and one as
`refrigerator`.

This example demonstrates that pretrained YOLO11 already contains useful
general visual knowledge, but its existing taxonomy does not correspond
to the Easy Pantry inventory categories.

---

### Baseline 02 — Taxonomy Mismatch

results/examples/baseline/Baseline_02.png

**Observed behavior:**

The pretrained model produced `stop sign` and `book` predictions for
objects in the pantry image.

These predictions provide a useful example of the mismatch between the
general pretrained model and the Easy Pantry-specific task.

---

### Baseline 03 — Weak Prediction

results/examples/baseline/Baseline_03.png

**Observed behavior:**

The pretrained model produced `donut` and `book` detections rather than
the target Easy Pantry categories.

---

### Baseline 05 — Strong Baseline Failure Example

results/examples/baseline/Baseline_05.png

**Observed behavior:**

The pretrained model detected six objects as `book`.

This result is preserved as a representative baseline failure for later
comparison with the Easy Pantry fine-tuned detector.

## Baseline Conclusion

ze some
objects in Easy Pantry images, but its pretrained taxonomy does not align
with the application's three target classes.

The next experiment will fine-tune YOLO11 on Easy Pantry Dataset V1.0.
The fine-tuned model will then be evaluated to determine whether
task-specific detection performance improves.
