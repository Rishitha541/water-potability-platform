# 💧 AquaWatch: AI Water Potability & Citizen Reporting Platform

A web platform that combines **machine-learning water-quality prediction** with **citizen photo reports** on one live map.
Enter nine lab-test values to get a potability verdict, or report a suspicious water source with a photo and your location. Nearby unsafe reports are grouped into **hotspots**.

🌐 **Live demo:** https://water-potability-platform.vercel.app

> The backend runs on a free Render plan, so the first request after a period of inactivity can take about 30–60 seconds while the server wakes up.

---

## ✨ Features

- **Potability prediction:** a Random Forest model takes 9 water-quality parameters and returns a verdict with a confidence score.
- **Guideline-based advisory:** rule-based checks against published drinking-water guidelines run alongside the model, so the output is not a black box.
- **Citizen reporting:** users upload a photo and their GPS location. Turbidity (cloudiness) is estimated from the image.
- **Hotspot detection:** DBSCAN clusters nearby unsafe reports into hotspots, shown on a Leaflet map.
- **Hybrid decision logic:** ML prediction and guideline rules are combined rather than trusting either alone.

> ⚠️ **Disclaimer:** This is an academic project. The output is general guidance, **not** a substitute for laboratory testing or professional advice.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Leaflet |
| Backend | FastAPI, SQLAlchemy, Pydantic |
| Database | PostgreSQL |
| ML | scikit-learn (Random Forest), pandas, joblib |
| Clustering | DBSCAN |
| Image analysis | Pillow-based turbidity heuristic |
| Deployment | Render (backend), Vercel (frontend) |

---

## 🏗️ Architecture

```
React + Leaflet (Vercel)
        │  REST / JSON
        ▼
FastAPI backend (Render)
  ├── routers   → /predict, /reports, /hotspots, /health
  ├── services  → ML prediction, image analysis, clustering, advisory rules
  └── database  → PostgreSQL via SQLAlchemy
```

---

## 📁 Project Structure

```
water-potability-platform/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── schemas.py
│   │   ├── routers/          # predict, reports, hotspots
│   │   ├── services/         # image, clustering, advisory
│   │   └── model/            # potability_classifier.pkl
│   ├── ml/
│   │   ├── preprocess.py
│   │   ├── train_model.py
│   │   └── evaluate.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/components/       # MapView.jsx and others
│   ├── package.json
│   └── .env.example
└── README.md
```

---

## 📊 Model Results

Trained on the Kaggle *Water Potability* dataset (9 features, stratified 80/20 split, 5-fold cross-validation).

| Metric | Value |
|---|---|
| Test accuracy | ~63.9% |
| Majority-class baseline | ~61% |

The dataset is small and noisy, so the model is only modestly better than the baseline.
That is why the platform pairs it with guideline rules instead of relying on the model alone.

---

## 🚀 Run Locally

### Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL

### 1. Clone
```bash
git clone https://github.com/Rishitha541/water-potability-platform.git
cd water-potability-platform
```

### 2. Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env            # then edit the values
uvicorn app.main:app --reload
```
API: http://localhost:8000, interactive docs: http://localhost:8000/docs

**Backend `.env`**
```
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/water_db
FRONTEND_URL=http://localhost:5173
```

### 3. (Optional) Retrain the model
```bash
cd backend
python ml/train_model.py
python ml/evaluate.py
```

### 4. Frontend
```bash
cd frontend
npm install
cp .env.example .env            # set the backend URL
npm run dev
```
App: http://localhost:5173

---

## 🔌 API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/predict` | Takes the nine test values and returns a verdict, confidence, flags and advisory |
| POST | `/reports` | Takes a photo with latitude and longitude, estimates turbidity and stores the report |
| GET | `/reports` | Returns stored reports for the map pins |
| GET | `/hotspots` | Returns clusters with centre, size and radius |
| GET | `/health` | Simple status check used for deployment tests |

**Example `/predict` response**
```json
{
  "verdict": "not_recommended",
  "potable": false,
  "confidence": 0.72,
  "flags": ["Turbidity 6.2 NTU is above the limit"],
  "advisory": [
    {
      "parameter": "pH",
      "value": 9.1,
      "status": "high (alkaline)"
    }
  ],
  "disclaimer": "General guidance only, not medical advice."
}
```

---

## ☁️ Deployment

- **Backend → Render:** root directory `backend`, start command `uvicorn app.main:app --host 0.0.0.0 --port $PORT`, with `DATABASE_URL` and `FRONTEND_URL` set as environment variables.
- **Frontend → Vercel:** root directory `frontend`, with the backend URL set as an environment variable.
- **Database:** hosted PostgreSQL.

---

## ⚠️ Limitations

- The model's accuracy is modest, so verdicts are guidance only.
- Turbidity from a photo is a visual estimate and is affected by lighting and camera quality.
- Citizen reports are unverified and can be biased by where people choose to report.
- The free hosting tier sleeps when idle, so the first request is slow.

---

## 🔮 Future Scope

- Add user accounts and report verification.
- Train on larger, region-specific water-quality data.
- Send alerts to nearby users when a hotspot appears.
- Improve image-based turbidity estimation.

---

## 👥 Team

**SR University, School of Computer Science and Artificial Intelligence (Capstone Project)**

- Rishitha Gangidi(2303A52149)
- Dugyala Nithya(2303A52457)
- Akkati Akshaya(2303A52416)
- Gujjeti Manikanta(2303A52235)
- Thumati Vardhan(2303A52384)

**Guide:** Mr. Srikant Y, Assistant Professor

---

## 🙏 Acknowledgements

- Kaggle *Water Potability* dataset
- WHO and BIS drinking-water guidelines
- OpenStreetMap contributors for map tiles
