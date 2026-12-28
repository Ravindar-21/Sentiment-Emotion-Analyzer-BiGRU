# Moodline — Sentiment & Emotion Analyzer

Moodline is a web app that uses a Bidirectional GRU (BiGRU) model to predict the emotion expressed in a sentence. Enter text to see the predicted label and the model's confidence scores.

The model predicts one of six labels: sadness, joy, love, anger, fear, or surprise.

## Run locally

Python 3.11.9 is configured as the runtime in `.python-version`.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) for the app. Interactive API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

## Deploy to Render

The repository includes a Render Blueprint in `render.yaml`. In Render, create a new Blueprint instance and select this GitHub repository. The Blueprint installs the dependencies, starts the FastAPI app, and uses `/health` as its health check.

Keep the following files and model artifacts in the repository so Render can build and start the service:

- `main.py`
- `requirements.txt`
- `.python-version`
- `render.yaml`
- `Artifacts/BiGRU_Modle.keras`
- `Artifacts/tokenizer.pkl`
- `static/`

The model and tokenizer are loaded from these local artifact files during application startup.

## API

- `GET /health` — returns the server status and whether the model loaded.
- `POST /predict` — accepts JSON containing a `text` string from 1 to 2,000 characters.

Example request:

```json
{
  "text": "I feel so happy and excited"
}
```

The response contains the original text, `predicted_emotion`, `confidence`, and `all_probabilites` (scores for each label).

## Project structure

```text
.
├── Artifacts/
│   ├── BiGRU_Modle.keras
│   └── tokenizer.pkl
├── static/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── main.py
├── render.yaml
├── requirements.txt
└── .python-version
```
