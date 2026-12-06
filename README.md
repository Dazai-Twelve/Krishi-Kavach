# 🌾 Krishi-Kavach — AI Crop Disease Diagnosis Platform

![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=next.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow_Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)

Full-stack agricultural AI platform that classifies **38 plant leaf disease classes** via a **TensorFlow/Keras CNN**, fetches remedies with **Google Custom Search**, and translates guidance into **Hindi (`hi`)** via `deep-translator`.

---

## 🏗️ Full-Stack Inference Pipeline

```mermaid
flowchart LR
    U["Farmer / User (Next.js 14 pages/index.js)"] -->|"1. POST /predict/ (Multipart leaf image)"| API["FastAPI Backend (api/predict.py)"]
    API -->|"Resize 128x128 & Normalize /255.0"| CNN["Keras CNN (trained_plant_disease_model.keras)"]
    CNN -->|"argmax across 38 classes"| API
    API -->|"predicted_disease"| U
    U -->|"2. GET /search/?query=..."| SEARCH["Google Custom Search API"]
    U -->|"3. GET /translate/?text=..."| TRANS["GoogleTranslator (target='hi')"]
    SEARCH & TRANS --> U
```

---

## 🌿 Supported Crops (38 Classes)

Covers healthy and diseased leaf conditions across **14 crop species**:
- **Apple** (Scab, Black Rot, Cedar Apple Rust, Healthy)
- **Corn / Maize** (Cercospora Gray Leaf Spot, Common Rust, Northern Leaf Blight, Healthy)
- **Grape** (Black Rot, Esca / Black Measles, Leaf Blight, Healthy)
- **Potato** (Early Blight, Late Blight, Healthy)
- **Tomato** (Bacterial Spot, Early Blight, Late Blight, Leaf Mold, Septoria Leaf Spot, Spider Mites, Target Spot, Yellow Leaf Curl Virus, Mosaic Virus, Healthy)
- **Blueberry, Cherry, Orange (HLB), Peach, Bell Pepper, Raspberry, Soybean, Squash, Strawberry**

---

## 📁 Structure & Commands

```text
Krishi-Kavach/
├── CropDisease prediction/
│   ├── backend/    # FastAPI (api/predict.py), Dockerfile, vercel.json, requirements.txt
│   └── frontend/   # Next.js 14 + React 18 + Axios (pages/index.js)
└── Mainpage/       # Static landing page & assets
```

```bash
# Backend
cd "CropDisease prediction/backend"
pip install -r requirements.txt
uvicorn api.predict:app --reload

# Frontend (set NEXT_PUBLIC_BACKEND_URL in .env.local)
cd "CropDisease prediction/frontend"
npm install && npm run dev
```