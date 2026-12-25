# Phishing Link Detector

**MAIS 202 Fall 2026 · Track 6 (Phishing links) · Team 5**

A system that scores a link from 0 to 1 for phishing risk and decides to
**open** it, **warn** the user or **block** it. It ships with a scam-message
classifier and a shared, password-protected investigation chat that checks
messages and links and searches earlier reports.

**Live demo:** https://fraud-investigation-assistant.onrender.com/
(sign-in password: `TwtsuEHwvroBsljkuYXBqATG`)

## Results

The phishing model is a character-level CNN (CharCNN) that reads only the
link's hostname. It was trained on the [PhiUSIIL](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)
dataset, with one row per hostname. A decision layer then turns the score
into an action:

| Score | Decision | What the user sees |
|---|---|---|
| below 0.42 | **open** | Nothing; the link opens normally |
| 0.42 to 0.76 | **warn** | A warning page; they can go back or continue |
| 0.76 or above | **block** | The link doesn't open; they can report a mistake |

We chose the thresholds on the validation set to minimize total cost under
our cost table (`src/decision.py`), while blocking at most 1% of legitimate
links and warning on or blocking at most 5%.

**Test set**, evaluated once after everything was frozen:

| System | Phishing blocked | Phishing warned or blocked | Legit blocked | Legit warned or blocked | Total cost |
|---|---|---|---|---|---|
| Do nothing (open all) | 0% | 0% | 0% | 0% | $1,895,550 |
| D2 CNN, block at 0.69 | 68.4% | 68.4% | 1.02% | 1.02% | $602,040 |
| **Decision layer (warn 0.42, block 0.76)** | **67.1%** | **74.2%** | **0.78%** | **4.44%** | **$519,139** |

- Recall at FPR ≤ 1% is **68.3%** (67.8% on validation).
- The decision layer costs **13.8% less** than the D2 single threshold and
  **73% less** than doing nothing.
- Scoring one link takes **0.61 ms** at the median and 0.77 ms at p95 on CPU.

See [`reports/Final Results.md`](reports/Final%20Results.md) for the full
write-up and [`notebooks/d3_test_eval.ipynb`](notebooks/d3_test_eval.ipynb)
for the evaluation.

### Scam message classifier

`src/scam.py` holds a transformer text classifier (base model
`rehan-ml/scamshield-scam-detector`, pinned revision) that we fine-tuned on
phishing emails and SMS messages. Its weights are in
`models/scam_weights.pth`. It labels a message `scam` or `legitimate` at a
threshold of 0.5.

| Metric | Email | SMS |
|---|---:|---:|
| Accuracy | 97.97% | 98.71% |
| Precision | 98.82% | 94.44% |
| Recall | 96.05% | 95.77% |
| F1 | 97.41% | 95.10% |

## Quick start: the models

```sh
pip install -r requirements.txt
```

```python
from src.predict import predict
predict("https://paypa1-login.example.com/verify")
# {'score': ..., 'decision': 'open' | 'warn' | 'block', 'reasons': [...], 'host': ..., 'time_ms': ...}

from src.scam import predict_scam
predict_scam("Your account has been suspended. Click here to verify.")
# {'score': ..., 'label': 'scam' | 'legitimate'}
```

`predict()` reduces the URL to its hostname before scoring. A bare hostname
works too. The scam model downloads its base model from Hugging Face on the
first call and is cached after that.

To run the Gradio demo locally, run `python app.py`. In Colab, run
`import app; app.demo.launch(share=True)` instead to get a public link.

## The investigation chat

A React + FastAPI web app backed by PostgreSQL. Teammates sign in with a
shared password and paste a message or link. The app runs both classifiers
and looks for related earlier reports. It saves each investigation as a case
the whole team can browse. GPT-6 Luna (via DSPy) routes each turn to the
right tools.

### Setup

You need Docker Compose, Python 3.11 and Node 24. From the repository root:

```sh
cp -n .env.example .env
python3 -m venv apps/api/.venv
apps/api/.venv/bin/python -m pip install -r apps/api/requirements.txt
npm --prefix apps/web ci
```

In `.env` (ignored by Git), set:

- `POSTGRES_PASSWORD`: a local database password. Set it before the first
  start, because the database reads it only when it creates its volume.
- `DEMO_PASSCODE`: the sign-in password for your local copy. You can choose
  any value; it doesn't have to match the live demo's password.
- `SESSION_SECRET`: a stable random signing key (`openssl rand -hex 32`)
- `OPENAI_API_KEY`: required for live routing

### Run

With Docker Desktop running:

```sh
./dev
```

This starts PostgreSQL, the API on port 8000 and the web app on port 5173.
Open http://localhost:5173 and sign in. Press **Ctrl+C** to stop all three.

**Things to try:**

- Submit `https://example.com https://example.org`, ask “Have we seen that
  host before?”, then answer “the second one”.
- Load the 16 fictional demo cases with
  `apps/api/.venv/bin/python -m apps.api.db.seed_demo`. Then ask “Have we
  seen parcel-notice.example before?” or
  `Have we seen a message like “claims yours free prize” before?`
- Open **Saved cases** to browse past investigations and jump back into
  their chats.

### API

After signing in, you can use these endpoints:

| Endpoint | Returns |
|---|---|
| `POST /api/chat` | Sends a chat turn |
| `GET /api/cases` | The 50 most recent saved investigations |
| `GET /api/cases/{case_id}` | One case: its original inputs, its spam and phishing results, and its related reports |

The agent-callable tools live in `apps/api/review_tools.py`:
`find_related_phishing_reports(hostname)`,
`find_related_spam_reports(text)` (≥ 90% edit similarity) and `save_case()`.

### Deployment

The hosted app runs on Render. `deploy/render-build.sh` builds the React
client, installs the CPU versions of the dependencies and smoke-tests the app.
`deploy/render-start.sh` migrates and seeds the database, then serves the API
and the static site from one origin (`apps/api/hosted.py`).

The server needs `DATABASE_URL`, `DEMO_PASSCODE`, `SESSION_SECRET` and
`OPENAI_API_KEY` set.

## Repository layout

```
src/                 data loading, split, features, metric, models, decision layer, predict(), scam model
models/              CharCNN weights, scam weights, thresholds.json
app.py               Gradio demo of predict()
apps/api/            FastAPI backend: chat, routing, review tools, PostgreSQL storage and migrations
apps/web/            React + Vite frontend
notebooks/           exploration, training and the D3 test evaluation
experiments/         experiment log, model comparisons and error analyses
reports/             proposal, preliminary and final reports, figures, agent evaluation
tests/               pytest suite with small synthetic fixtures
deploy/              Render build and start scripts
```

## Tests

```sh
pip install -r requirements-ci.txt
pytest -q
```

GitHub Actions runs the same suite on every push. The storage tests need
PostgreSQL 16 server binaries on your `PATH`.

To check the full chat end to end with a disposable database and Chrome,
first build the frontend (`npm --prefix apps/web run build`). Then run:

```sh
apps/api/.venv/bin/python -m tests.verify_live_chat --simulate   # scripted model responses, free
apps/api/.venv/bin/python -m tests.verify_live_chat              # live, uses the OpenAI key
```

The agent evaluation (40 held-out scenarios, live router against a fixed
one) is in [`reports/evaluation/final_report.md`](reports/evaluation/final_report.md).

## Limitations

- The link model sees only the hostname, never the path, the page content
  or the domain's age.
- About 26% of phishing links still open without a warning at our
  thresholds.
- The scam classifier was evaluated mainly on English text and truncates
  input at 512 tokens. We inspected its test data during development, so
  its numbers may be optimistic.
- Scores aren't calibrated probabilities.
