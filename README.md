# OsteoVision AI

AI-powered web app for **osteosarcoma histopathology analysis**. Upload a slide image and get a
3-class prediction (Non-Tumor / Non-Viable-Tumor / Viable) from a custom residual CNN, with Grad-CAM
and feature-map explanations, plus a Gemini-powered assistant that can explain the result.

> Educational / research use only. Not a medical device and not a substitute for professional diagnosis.

![Python](https://img.shields.io/badge/Python-3.10--3.12-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.20-FF6F00?logo=tensorflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Accuracy](https://img.shields.io/badge/Test%20accuracy-85.3%25-2E9E4F)

## Screenshots

| Login | Create Account |
|---|---|
| <img src="docs/screenshots/login.png" width="100%"/> | <img src="docs/screenshots/register.png" width="100%"/> |

**Dashboard** (recent chats, chat area, drag-and-drop upload, analysis results and feature maps)

<img src="docs/screenshots/dashboard.png" width="100%"/>

<!-- Add after capturing an analysis, then remove these comment markers:
**Prediction result and AI chat**

<img src="docs/screenshots/result.png" width="100%"/>
-->

## Features

- 3-class osteosarcoma classification with class probabilities and confidence
- Grad-CAM heatmaps and feature maps for every prediction
- Gemini-powered chat assistant that explains the stored result or answers osteosarcoma questions
- Secure registration and login (bcrypt password hashing, JWT)
- Per-user prediction history and chat history (SQLite)
- Drag-and-drop image upload (JPG, JPEG, PNG, BMP, TIF, TIFF, WEBP)
- Interactive API docs (Swagger UI)

## Architecture

<img src="docs/images/architecture.png" alt="System architecture" width="90%"/>

## Project structure

```
app/            FastAPI backend (auth, prediction, chat, database)
src/            ML code: model, training, evaluation, inference, Grad-CAM
artifacts/      Trained model (models/best_model.keras), evaluation figures and reports
frontend/       React + Vite + Tailwind frontend
example/        Sample image for quick testing
uploads/        Temporary upload folder (files are deleted after prediction)
docs/           README images
```

## Run it

You need **Python 3.10 - 3.12** and **Node.js 18+**. Open two terminals in the project root.

### 1. Backend (http://localhost:8000)

```bash
python -m venv .venv
# Windows:  .venv\Scripts\activate        macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env        # Windows: copy .env.example .env
# edit .env: set SECRET_KEY, and GEMINI_API_KEY if you want the chat assistant

uvicorn app.main:app --reload
```

The database (`osteovision.db`) is created automatically on first start.
Interactive API docs: http://localhost:8000/docs

### 2. Frontend (http://localhost:5173)

```bash
cd frontend
cp .env.example .env        # Windows: copy .env.example .env
npm install
npm run dev
```

Open http://localhost:5173, create an account, log in, then upload an image (try `example/sample.jpg`)
and press send.

## How frontend and backend are connected

| Frontend action            | API call                         | Notes                                   |
|----------------------------|----------------------------------|-----------------------------------------|
| Register                   | `POST /auth/register`            | username, email, password               |
| Login                      | `POST /auth/login`               | form-encoded; returns JWT (stored in `localStorage`) |
| Current user (sidebar)     | `GET /users/me`                  | Bearer token                            |
| Upload image + send        | `POST /prediction/predict`       | multipart `file`; returns class, confidence, probabilities, image URLs |
| Recent scans (sidebar)     | `GET /prediction/history`        |                                         |
| Prediction details         | `GET /prediction/{id}`           | owner only                              |
| Delete a scan              | `DELETE /prediction/{id}`        | owner only                              |
| Chat message               | `POST /chat/`                    | `{ message, prediction_id }`            |
| Chat history               | `GET /chat/history`              |                                         |
| Grad-CAM / feature maps    | `GET /media/predictions/...`     | static files served by the backend      |

The frontend reads the backend address from `VITE_API_URL` (`frontend/.env`). The backend allows the
frontend origin through `CORS_ORIGINS` (`.env`); add your URL there if you deploy the frontend elsewhere.

## Model: OsteoVisionNet

<img src="docs/images/model_architecture.png" alt="OsteoVisionNet" width="95%"/>

Stem + four residual blocks of depthwise separable convolutions (32, 64, 128, 256 filters), global average
pooling, Dense 128, Dropout 0.5, Softmax(3). About 0.22 M parameters. Trained with Adam (3e-4), batch size 16,
balanced class weights, early stopping and learning-rate reduction (stopped at epoch 28, best validation
accuracy 90.5% at epoch 13).

<img src="docs/images/dataset_samples.png" alt="Dataset samples" width="80%"/>

## Model performance (test set, 177 images)

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| Non-Tumor | 0.9375 | 0.8242 | 0.8772 | 91 |
| Non-Viable-Tumor | 0.8372 | 0.8571 | 0.8471 | 42 |
| Viable | 0.7407 | 0.9091 | 0.8163 | 44 |
| **Accuracy** | | | **0.8531** | 177 |
| Macro average | 0.8385 | 0.8635 | 0.8469 | 177 |

ROC AUC (one-vs-rest): 0.96 (Non-Tumor), 0.97 (Non-Viable-Tumor), 0.98 (Viable).
See `artifacts/reports/` and `artifacts/figures/` for the full outputs.

| Confusion matrix | ROC curves |
|---|---|
| <img src="docs/images/confusion_matrix.png" width="100%"/> | <img src="docs/images/roc_curve.png" width="100%"/> |
| **Accuracy** | **Loss** |
| <img src="docs/images/accuracy_curve.png" width="100%"/> | <img src="docs/images/loss_curve.png" width="100%"/> |

## Explainability (Grad-CAM and feature maps)

<img src="docs/images/gradcam_example_1.png" alt="Grad-CAM example 1" width="95%"/>

<img src="docs/images/gradcam_example_2.png" alt="Grad-CAM example 2" width="95%"/>

<img src="docs/images/feature_maps.png" alt="Feature maps" width="55%"/>

## Notes

- **Chat** needs a `GEMINI_API_KEY`. Without it, everything else works and chat shows a clear error.
- **Forgot password / OTP / reset password** pages are UI only; the backend has no endpoints for them yet.
- The first prediction after startup is slower because the TensorFlow model loads then.
- To retrain, put your dataset in `data/raw/dataset/{train,validate,test}/<class>/` and run
  `python -m src.training.train` (the dataset is not included in this repo).
- Results come from a single run on 177 test images of one public dataset and are not clinically validated.

## Future work

Whole slide image support, transfer learning, password-recovery backend, Docker/cloud deployment with HTTPS,
automated tests, and clinical validation.

## Authors

**Tippala Pardhiva Reddy** 
