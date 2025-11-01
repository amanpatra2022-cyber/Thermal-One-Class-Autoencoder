## Project title
One-class convolutional autoencoder for detecting people in thermal images

## What I did
- Implemented and trained a convolutional autoencoder (train script: `src/train.py`) on a single-class dataset of thermal images ("Man" class).
- Saved the best checkpoint (`best_autoenc.pth`) during training.
- Computed per-image reconstruction MSE on the test set and saved results to `test_reconstruction_errors.csv`.
- Implemented an evaluation/visualization script (`src/evaluate.py`) that:
  - recomputes reconstruction errors,
  - determines detections by threshold,
  - saves annotated example images (original | reconstruction | difference),
  - generates performance plots (MSE histogram, scatter, PR & ROC where ground-truth exists),
  - outputs a CSV with recomputed MSE + predictions.
