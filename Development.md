# Development

---

## Running locally

Clone the repo and set up the venv:

```bash
git clone https://github.com/Xtimate/torch-licenseplate.git
cd torch-licenseplate
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Start the API:

```bash
uvicorn api.main:app --host 127.0.0.1 --port 8000 --reload
```

Start the frontend:

```bash
cd spotter-ui
npm install
npm run dev
```

The frontend expects the API at `http://localhost:8000`. If you're
pointing it at a remote server instead, update `API_BASE` in
`spotter-ui/src/routes/+page.svelte`.

---

## Adding plate formats

Formats are defined in two places — both must be updated together
or validation will silently mismatch.

**`src/generator.py`** — add to the relevant format list and
`ALL_FORMATS`. The format string uses `D` for digit and `L` for
letter, e.g. `"LL-DDD-LL"` for French plates.

**`src/recognizer.py`** — add a regex to the relevant patterns
list (`NL_PATTERNS`, `DE_PATTERNS`, `FR_PATTERNS`). The regex
should match the label without dashes, e.g. `r"^[A-Z]{2}\d{3}[A-Z]{2}$"`.

Note that NL patterns are checked before FR. `LL-DD-LL` would
match both — be careful with formats that are ambiguous across
countries.

---

## Known issues

**Confidence calibration changes with every retrain.**
After exporting a new model, always re-run `calibrate.py` and
update `TEMPERATURE` in `.env`. The old value will not be correct.

**The rejection threshold needs tuning after calibration.**
Temperature scaling shifts all confidence scores down. After
calibration, check that `CONF_THRESHOLD` in `.env` is set low
enough that valid plates aren't being rejected. Start at `0.5`
and adjust based on results.

**School/corporate DNS may block the domain.**
If `api.xtimate.tech` doesn't resolve, switch your DNS to
Cloudflare manually:

```bash
resolvectl dns <interface> 1.1.1.1
```

Replace `<interface>` with your network interface name
(e.g. `wlan0`, `eth0`).

**Format validation priority.**
NL patterns are checked before FR. A plate that matches both
will always be labeled NL. This is intentional but worth knowing
if you're adding new country formats.

---

## Debug tips

**Check what the recognizer is actually returning:**
Add a `print(result)` in `src/pipeline.py` before the
`if result.rejected` check. Restart the service and watch
`journalctl -u spotter -f`.

**Test a single image end-to-end without the frontend:**

```bash
curl -X POST http://127.0.0.1:8000/pipeline \
  -F "file=@your_image.jpg" | python3 -m json.tool
```

**Test recognition only on a cropped plate:**

```bash
curl -X POST http://127.0.0.1:8000/recognize \
  -F "file=@your_crop.jpg" | python3 -m json.tool
```

**Run the test script directly:**

```bash
python src/test.py --checkpoint checkpoints/lprnet_best.pth \
  your_image.jpg
```

Filenames encode ground truth — name the file after the plate
text (e.g. `13BSRB.jpg`) and the script will report accuracy.

---

## Contributing

The most useful thing you can add is real plate data. Drop
cropped plate images into `eu-plates/eu-license-plates/eu/{nl,fr,de}/`
with the plate text as the filename (e.g. `13BSRB.jpg`, dashes
are fine). Then regenerate the mixed dataset and retrain.

New country support needs: format strings in `generator.py`,
regexes in `recognizer.py`, a folder in the real plates directory,
and ideally some real crops to mix in.
