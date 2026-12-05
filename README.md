# mochifolio — audio clip processing

Process audio clips with Hugging Face models (CPU).

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install --index-url https://download.pytorch.org/whl/cpu torch torchaudio
.venv/bin/pip install -r requirements.txt
```

## Layout

- `clips/` — input audio (not committed)
- `outputs/` — results (not committed)
- `models/` — local model cache (not committed)
- `scripts/` — processing scripts
