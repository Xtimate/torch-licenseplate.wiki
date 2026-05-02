# Training

Spotter's recognition model (LPRNet) is trained entirely on synthetic license plate images generated on-the-fly or pre-rendered to disk. This page covers the date pipeline, training loop, and tips for improving accuracy.

---

## Overview

| Component | Detail |
|-----------|--------|
| Model | LPRNet (custom CNN + CTC head) |
| Loss | CTC Loss (`blank=35`, the `_` character) |
| Optimizer | AdamW (`lr=1e-3`, `weight_decay=1e-4`) |
| Scheduler | ReduceLROnPlateau (`patience=3`, `factor=0.5`) |
| Input size | 188 x 48 px, RGB |
| Charset | 36 chars: `0-9 A-Z` (excl. I, O) + '-' + '_'
