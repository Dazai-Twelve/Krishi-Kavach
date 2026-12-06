# Krishi-Kavach — AI Crop Disease Identification Platform

Full-stack agricultural AI platform for crop disease prediction, combining a Python prediction backend, a Next.js/React frontend, and a static landing site.

## Architecture
- `CropDisease prediction/backend/` — Python prediction API (`api/predict.py`), `Dockerfile`, `requirements.txt`, and `vercel.json`
- `CropDisease prediction/frontend/` — Next.js/React web client (`pages/index.js`)
- `Mainpage/` — Static landing page assets

## Running Locally

### Backend
```bash
cd "CropDisease prediction/backend"
pip install -r requirements.txt
python api/predict.py
```

### Frontend
```bash
cd "CropDisease prediction/frontend"
npm install
npm run dev
```