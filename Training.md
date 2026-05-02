# Training

The recogniser is a small custom CNN (LPRNet) trained with CTC loss on entirely synthetic plate images. If you're picking this up, here's what you need to know before touching anything.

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

Everything starts in `src/generator.py`. `random_plate
