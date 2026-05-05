# Training

The recogniser is a small custom CNN (LPRNet) trained with CTC loss on mixed dataset of synthetic plates and real EU plate crops. If you're picking this up, here's what you need to know before touching anything.

---

## Quick reference

| Component | Detail |
|-----------|--------|
| Model | LPRNet (custom CNN + CTC head) |
| Loss | CTC Loss (`blank=35`, the `_` character) |
| Optimizer | AdamW (`lr=1e-3`, `weight_decay=1e-4`) |
| Scheduler | ReduceLROnPlateau (`patience=3`, `factor=0.5`) |
| Input size | 188 x 48 px, RGB |
| Charset | 36 chars (see below) |
| Batch size | 128 |
| Epochs | 100, best checkpoint auto-saved |

---

## The charset, don't change this without reading carefully

`src/dataset.py` defines:

```python
CHARS = "0123456789ABCDEFGHJKLMNPQRSTUVWXYZ-_"
```

A few things here that will break if you're not aware:
- **Index 35 (`_`) is the CTC blank.** Must always be the last character and must match `blank=len(CHARS)-1` in `CTCLoss`. If you add or reorder characters without updating the blank index, training will silently produce garbage.
- **`I` and `O` are intentionally missing** - too easy to confuse with `1` and `0` in plate fonts.
-**Dashes are stripped from labels before training.** `random_plate()` returns `clean_text = text.replace("-", "")`, so the model never sees or outputs `-`. The `-` in `CHARS` is there for historical reasons and currently unused. Don't rely on it.
- The ONNX model has 36 output classes. If you change `CHARS`, you need to retrain and re-export, the old `onnx/lprnet.onnx` won't work.

---

## Data pipeline

Everything starts in `src/generator.py`. `random_plate()` does the following each call:

1. 70% of the time picks a structured NL/DE/FR format. The other 30% is random character selection, because it keeps the model from overfitting to known formats which makes adding new formats without retraining harder.
2. Renders at 510x110 px with PIL. Yellow or white background, Kenteken font, EU strip on NL plates 80% of the time.
3. Applies physical effects: lighting gradient, surface wear noise, shadow and glare. All randomised.
4. Runs albumentations: blur, motion blur, JPEG compression, perspective warp, rotation, rain and course dropout. Also all randomised.
5. Returns `(PIL.Image, clean_text)`.

| Country | Formats |
|---------|---------|
| NL | `DD-LLL-D`, `LL-DDD-L`, `L-DDD-LL`, `DD-LL-DD`, `LL-DD-LL` |
| DE | `LLL-DD-DD`, `LL-DDD-DD`, `LLLL-DD-DD` |
| FR | `LL-DDD-LL` |

---

## Mixed dataset (recommended over synthetic-only)

Real plate crops improve accuracy significantly. The mixed pipeline crops real EU plates using the YOLO detector, augments each one 25x, and mixes them with synthetic plates.

Real plates live in `eu-plates/eu-license-plates/eu/{nl,fr,de}/`.
Filenames are the plate text (e.g. `pg589g.jpg`). `I` and `O` are
stripped from labels during parsing.

```bash
python src/generate_mixed_dataset.py \
  --real eu-plates/eu-license-plates/eu \
  --detector onnx/detector_best.onnx \
  --synthetic 20000 \
  --augment 25 \
  --out data/mixed
```

Then train pointing at `data/mixed`:

```bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 python src/train_recognizer.py \
  --data-dir data/mixed --size 21250 --epochs 100
```

The `HSA_OVERRIDE_GFX_VERSION` prefix is only needed on AMD GPUs
without official ROCm support (e.g. RX 6600). See [[AMD GPU (ROCm)]].

---

## Pre-generate before training - don't skip this

Live generation during training is CPU-bound and will bottleneck you GPU. Pre-generate to disk first:

```bash
python src/generate_dataset.py --size 50000 --out data/plates --workers 8
```

(A range of 20k to 100k images is recommended for best results)
(If 8 workers doesn't work, try reducing it to 4 or 2 workers)

That produces a folder of JPEGs and an `index.txt` (example):
000000_13BSRB.jpg 13BSRB
000001_XK492L.jpg XK492L


`LicensePlateDataset` picks this up when you pass `data_dir="data/plates"`. The `size` argument caps how many samples are loaded — useful if you generated 50k but want a quick 10k run.

---
  
## Running training

```bash
python src/train_recognizer.py
```

- Expects `data/plates` to exist. Hardcoded to 10 000 samples, change `size=` in the script if you generated more.
- Auto-resumes from `checkpoints/lprnet.pth` if it exists, using `strict=False`. You won't get errors if you changed the architecture, but you might silently load mismatched weights. **Be aware**
- Saves `checkpoints/lprnet_best.pth` on every loss improvement. **Use the best checkpoint for export, not the final one.**
- Prints 5 sample predictions per epoch so you can eyeball progress.

Expected output:
```
Epoch 12 loss: 0.3841 lr: 0.001000
★ New best (0.3841) -> checkpoints/lprnet_best.pth
Samples:
[✓] predicted: 13BSRB       expected: 13BSRB
[✗] predicted: XK49         expected: XK492L
Sample accuracy: 3/5

```

If sample accuracy is stuck at 0/5 past epoch 5, something is wrong. Usually a charset/blank mismatch or a broken data path.

---

## Exporting to ONNX

```bash
python src/export_onnx.py --checkpoint checkpoints/lprnet_best.pth --out onnx/lprnet.onnx
```

Input shape `[N, 3, 48, 188]`, output `[T, N, 36]` log-probabilities. After export, restart the API to pick up the new weights — see [Deployment](Deployment).

---

## Calibrating confidence after export

CTC-trained models are overconfident by default, they output near 100% confidence even on wrong predictions. After exporting, run the calibration script to find the right temperature value `T`:

```bash
python src/calibrate.py --model onnx/lprnet.onnx
```

This runs over the real augmented plates in `data/mixed`, tries temperatures from 0.5 to 10.0, and finds the `T` that minimizes Expected Calibration Error (ECE) (the gap between confidence and actual accuracy). Set the result in `.env`:
```
TEMPERATURE=6.50
```

If `data/mixed` doesn't exist, the script falls back to generating augmented plates on the fly from the raw EU plates directory.

Don't skip this step. Without calibration, the confidence threshold (`CONF_THRESHOLD` in `.env`) is meaningless because everything scores above it regardless of the actual quality of the prediction.

---

## **Known accuracy issues, read before retraining**

The model underperforms on real photos. The training data is entirely synthetic and the domain gap is large.
These are some fixes, i will work on these too in the meantime:

**1. Tune augmentation.** The albumentations pipeline in `generator.py` may be too aggressive. If the model underfits clean images, lower `MotionBlur` and `ImageCompression` first.

**2. Check CTC sequence length.** `outputs.size(0)` (T) must be ≥ `max_label_length * 2`. With 188px input and two 2×2 max-pools, T is 47 — fine for up to 8-char labels, but verify if you change the architecture or input size.

**3. More data, more epochs.** Training was done on ~21k samples
for 100 epochs (loss ~0.007). 50k+ samples or 200 epochs is a
reasonable next step if accuracy plateaus.
