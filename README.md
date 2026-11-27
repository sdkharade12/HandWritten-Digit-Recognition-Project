# Handwritten Digit Recognition

A handwritten digit classifier with a React/Vite drawing interface and a FastAPI inference API. The training notebook and the saved model artifacts are kept at the repository root and in `backend/` respectively.

## Project layout

- `backend/` — FastAPI app, dependencies, and trained model checkpoints. `main.py` loads `mnist_cnn_final_acc_99.74percent.h5` first.
- `frontend/` — React/Vite user interface and API client.
- `mnist_cnn_classifier.ipynb` — MNIST training, evaluation, and visualization workflow.
- `fix_digit_7_classification.py`, `test_models_digit7.py` — model analysis utilities.
- `images/` — image samples and project visuals.
- `model.png`, `confusion_matrix_analysis.png`, `training_log.csv` — generated architecture, analysis, and training outputs.

## Run the application

### Backend

From the repository root, create and activate a Python environment, install the backend requirements, then run:

```bash
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --reload --port 8000
```

The API is available at `http://localhost:8000`; use `/health` to check it and `POST /predict` with an image file to classify a digit. The frontend defaults to this API address.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Set `VITE_API_BASE_URL` in `frontend/.env` if the API runs at a different address.

## Train or replace the model

Open `mnist_cnn_classifier.ipynb` and run its cells in order. Its training checkpoint and logs are written to the current notebook working directory. To make a newly trained model available to the API, save or copy the selected model into `backend/` using the filename `mnist_cnn_final_acc_99.74percent.h5`, or update `MODEL_PATHS` in `backend/main.py` to the desired checkpoint.
