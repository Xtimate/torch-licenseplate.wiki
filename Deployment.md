# Deployment

Spotter runs on a DigitalOcean droplet ($6/month, 1GB RAM + 1GB swap). The backend is a FastAPI app served by uvicorn, with Caddy as a reverse proxy and Cloudflare for DNS only (proxying disabled).

---

## Server setup

Ubuntu 24.04. Clone the repo and set up the venv:

```bash
git clone https://github.com/Xtimate/torch-licenseplate.git
cd torch-licenseplate
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the repo root:

```
CONF_THRESHOLD=0.5
TEMPERATURE=6.50
```

`CONF_THRESHOLD` is the minimum confidence for a recognition to be accepted. `TEMPERATURE` is the calibration value from `calibrate.py`. **Don't guess this, use the script**

---

## Systemd service

Create `/etc/systemd/system/spotter.service`:

```ini
[Unit]
Description=Spotter API
After=network.target

[Service]
User=root
WorkingDirectory=/root/torch-licenseplate
ExecStart=/root/torch-licenseplate/venv/bin/uvicorn api.main:app \
    --host 127.0.0.1 --port 8000
Restart=always
RestartSec=5
Environment=PYTHONPATH=src

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
systemctl daemon-reload
systemctl enable spotter
systemctl start spotter
```

Check it's running:

```bash
systemctl status spotter
journalctl -u spotter -f
```

---

## Caddy

Install Caddy and add your domain to `/etc/caddy/Caddyfile`:

```
your-domain.com {
reverse_proxy 127.0.0.1:8000
}
```

Caddy handles HTTPS automatically via Let's Encrypt. Point your DNS A record at the droplet IP with Cloudflare proxying disabled (DNS only mode).

```bash
systemctl enable caddy
systemctl start caddy
```

---

## Frontend

The SvelteKit frontend deploys automatically to GitHub Pages via GitHub Actions on every push that modifies the `spotter-ui` folder to `main`. No manual steps needed. The workflow is at `.github/workflows/deploy.yml`.

The frontend hits your API domain directly. Update `API_BASE` in the frontend and configure CORS in `api/main.py` to allow your GitHub Pages URL and `http://localhost:5173`.

---

## Deploying a new model

After retraining and exporting:

```bash
python export_onnx.py
scp -i ~/.ssh/your-key onnx/lprnet.onnx \
    user@your-droplet-ip:~/torch-licenseplate/onnx/
ssh -i ~/.ssh/your-key user@your-droplet-ip \
    "systemctl restart spotter"
```

Run calibration after every new export — the optimal temperature
changes with the weights.

---

## Health check

```bash
curl https://api.xtimate.tech/health
```

Returns `200` with component status if everything is loaded,
`503` if a model failed to load.
