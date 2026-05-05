# AMD GPU (ROCm)

ROCm is AMD's GPU compute platform, roughly equivalent to CUDA. PyTorch has ROCm support but it's finicky on consumer GPUs that aren't officially listed as supported.

---

## RX 6600 (and similar RDNA2 cards)

The RX 6600 isn't officially supported by ROCm but works fine with a version override. Without it, PyTorch will either fall back to CPU silently or crash.

Set this environment variable before any PyTorch or training command:

```bash
export HSA_OVERRIDE_GFX_VERSION=10.3.0
```

Or prefix it inline:

```bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 python src/train_recognizer.py \
  --data-dir data/mixed --size 21250 --epochs 100
```

Without this, `torch.cuda.is_available()` returns `False` even
if ROCm is installed correctly.

---

## Verifying ROCm is working

```bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 python -c \
  "import torch; print(torch.cuda.is_available())"
```

Should print `True`. If it prints `False`, ROCm either isn't
installed or the override isn't being picked up.

---

## ONNX Runtime

ONNX Runtime doesn't use ROCm, it will always run on CPU on AMD hardware unless you build a custom version with ROCm support. This is fine for interference since the models are small, but don't expect GPU acceleration from the API server,

For training, ROCm via PyTorch works as expected with the override above.

---

## Installing ROCm

Follow the official AMD ROCm install guide for your distro.
On Arch Linux, the AUR packages `rocm-hip-sdk` and `python-torch-rocm`
are the simplest path. Make sure the ROCm version matches what
your PyTorch build expects.
