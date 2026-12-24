J.A.R.V.I.S v0.1 — prototype

This is a lightweight PWA interface prototype.
It is NOT yet connected to an AI model, cloud memory, or device-control APIs.

To test:
1. Host the folder on an HTTPS static host.
2. Open the hosted URL on the Samsung J7 (2016).
3. Use the browser menu > Add to Home screen (if available).

Files:
- index.html: UI and basic local interaction
- manifest.json: PWA metadata
- sw.js: basic offline cache

Security:
Never put private API keys in index.html or other client-side files.
For real AI integration, use a backend that stores secrets server-side.
