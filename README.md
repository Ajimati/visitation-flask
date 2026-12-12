# visitation desk check for Linux Flask

Confirms approved visitors at a secure facility desk. This repo is the Linux Flask version (Python).

The desk captures a face and matches it to the pre-cleared visitor record before entry.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Full pipeline

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Rough edges are mine; let me know and I'll patch them.
