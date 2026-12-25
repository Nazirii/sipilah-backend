# SiPilah (API)

![A conveyor of e-waste photos, each tagged with the group it belongs to](docs/images/banner.jpg)

FastAPI service for an e-waste sorting prototype: it takes a photo of an item and returns the visual group it belongs to, or says it is not recognized.

**Result:** 1st place, Satria Data 2026 (demo for the final presentation)  
**Team (UGM):** Muhammad Adib Naziri, Radistha, and Andi  
**My role:** built the prototype app (this API and the [web interface](https://github.com/Nazirii/sipilah-frontend)); the recognition method was developed with my team

## How an item is recognized

```mermaid
flowchart LR
  P[Photo] --> C[Fix rotation, crop the item] --> D[DINOv3 embedding]
  C --> S[SigLIP2 embedding]
  D --> F[Weighted similarity 0.55 : 0.45]
  S --> F
  G[(Reference gallery)] --> F --> Q{Score and margin high enough?}
  Q -- yes --> K[Recognized: group and bin]
  Q -- no --> U[Not recognized: check bin]
```

A group's score is the best match among its photos. An item is recognized only if the top score passes a threshold and clearly beats the second group.

## Main decisions

| Decision | Reason |
|---|---|
| Two encoders combined | they capture different visual cues |
| Accept threshold plus margin | rejects both unfamiliar and ambiguous items |
| No database; gallery held in memory | enough for a prototype and simple to run |
| Same crop code as the training notebook, with a parity script | keeps serving embeddings consistent with the gallery |
| Skip repeated frames in live mode | one item is not counted twice |

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | model status and active thresholds |
| POST | `/infer` | image in, group, score, and top 5 out |
| POST | `/feedback` | operator correction |

## Run locally

Requires Python 3.10+. The trained artifacts are not in this repository, so this runs with a stand-in encoder that shows the flow, not real accuracy.

```bash
git clone https://github.com/Nazirii/sipilah-frontend sipilah-fe
git clone https://github.com/Nazirii/sipilah-backend sipilah-be
cd sipilah-be
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/make_fake_artifacts.py --images ../sipilah-fe/public/images/sample --out artifacts_fake
ARTIFACTS_DIR=artifacts_fake ENCODER=fake uvicorn app.main:app --port 8000
python -m pytest -q
```

With the real artifacts, also install PyTorch and put them in `artifacts/`.

## Limitations

- A prototype for a presentation, not tested in a real sorting facility.
- One item per photo.
- Thresholds were set by inspection, without product-identity ground truth.
