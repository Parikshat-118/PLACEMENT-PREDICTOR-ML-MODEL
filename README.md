# Placement Predictor

An educational example of serving a saved scikit-learn classifier through FastAPI and a Next.js interface. Adjust the IQ and CGPA inputs to see how the model’s predicted class and scores change. [Open the interface](https://placement-predictor-ml-model.vercel.app)

## How a prediction works

The interface sends two numbers to `POST /predict`. The [API](backend/main.py) rescales each input, passes the two features into the saved classifier, and returns its predicted class and class percentages. The sliders cover IQ values from 70 to 160 and CGPA values from 4.0 to 10.0.

The public repository contains the inference code and model file. Its training dataset, training procedure, held-out evaluation, and probability calibration are undocumented. Treat the output as a demonstration of model serving. The percentages have no established interpretation as an individual student’s employment prospects.

## Run locally

Use Python 3.11 in a virtual environment and Node.js with npm. In one terminal, start the API from `backend/` so it can find `model.pkl`.

```sh
cd backend
python -m pip install -r requirements.txt
python -m uvicorn main:app --port 8000
```

Create `frontend/.env.local` with this value.

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8000
```

In a second terminal, starting from the repository root, run the interface.

```sh
cd frontend
npm ci
npm run dev
```

Open http://localhost:3000/. For an API-only check, open http://localhost:8000/docs and try `POST /predict` with `{"iq":100,"cgpa":8.0}`.
