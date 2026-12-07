# treedrive

[https://treedrive-api.ofpigi.com](https://treedrive-api.ofpigi.com)


### Architecture Overview

* **`treedrive_colab.ipynb` (Backend & Snapshot Engine):** Runs a thread-safe FastAPI server on Google Colab (`localhost:8000`) that crawls your Google Drive folder hierarchy and saves a persistent JSON snapshot (`treedrive_snapshot.json`) directly to Drive. This caches the directory structure, file sizes, and direct download links so the UI loads instantly without hammering the Google Drive API.
* **`worker.js` (Edge Proxy & CORS Layer):** A Cloudflare Worker that routes requests from a `*.workers.dev` URL to your private tunnel endpoint while injecting `Access-Control-Allow-Origin` headers.
* **`index.html` (Frontend UI):** A lightweight, zero-dependency static web page hosted on GitHub Pages that fetches the JSON tree from the Worker and renders an interactive ASCII-style file explorer with direct download links and one-click rescanning.

---

### Limitations Overcome

* **Strict Network DNS Blocks:** School/local network filters blocked custom `.ofpigi.com` subdomains (`ERR_NAME_NOT_RESOLVED`). Routing traffic through a Cloudflare Worker (`*.workers.dev`) bypassed the domain block cleanly.
* **Colab Ephemeral URLs & Thread Safety:** Standard Colab tunnels generate temporary URLs that break on restart, and Google's Drive API client (`httplib2`) crashes across concurrent Uvicorn worker threads. Pairing a permanent Cloudflare Tunnel token with thread-local Drive API clients (`threading.local()`) keeps the backend stable and reachable at a fixed address.
* **CORS & Folder Resolution Bugs:** Handled `OPTIONS` preflight requests at the Worker edge and tightened the Drive ID regex (`{25,}` chars) so folder names like `igi1-project-files` resolve by path instead of being mistaken for raw file IDs.
