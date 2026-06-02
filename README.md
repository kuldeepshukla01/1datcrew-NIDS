# 1DayCrew AI — Network Intrusion Detection System (NIDS)

**Authors:** Kuldeep Shukla & Mohammed Sadiq
**Dataset:** CICIDS2017 (Canadian Institute for Cybersecurity)
**Core Technologies:** Python, Flask, Pandas, Scikit-Learn, XGBoost, SHAP

---

## Project Objective

The aim of this project is to build a smart, machine-learning-powered Network Intrusion Detection System (NIDS) that can identify cyber attacks from real network traffic data. Unlike regular "black-box" AI systems, this project strongly emphasises **Explainability** — using SHAP (SHapley Additive exPlanations) to show security analysts exactly which network features caused the model to flag a connection as malicious.

The system is served through a **Flask web server** with a custom HTML frontend, allowing users to upload a CSV file of network flows and instantly see predictions, confidence scores, and attack classifications in their browser.

---

## Project Structure

```
ca2-90-kuldeepshukla01/
│
├── 1daycrewai.py                  # Main Flask app — all routes and ML logic
├── index.html              # Frontend UI — file upload + results table
│
├── data/
│   ├── clean_data.csv      # Cleaned + combined CICIDS2017 data (auto-generated)
│   └── uploaded.csv        # Temp file for each prediction request
│
├── models/
│   ├── model.pkl           # Trained XGBoost model
│   ├── explainer.pkl       # SHAP TreeExplainer
│   └── encoder.pkl         # LabelEncoder (attack name <-> number)
│
└── README.md
```

---

## My Development Process & Workflow

The project is divided into three main stages, each triggered via the Flask API or browser UI.

### Phase 1: Data Preprocessing (`/preprocess`)

Raw CICIDS2017 network capture data comes as 8 separate daily CSV files — too large and messy to use directly. The preprocessing step:

1. **Aggregates Data** — Reads all 8 CSV files from the `MachineLearningCVE` folder and combines them into one unified dataframe using `pd.concat()`.
2. **Feature Pruning** — Drops columns like `Flow ID`, `Source IP`, `Source Port`, `Destination IP`, `Destination Port`, and `Timestamp` that could cause the model to memorise specific machines instead of learning attack patterns.
3. **Data Sanitisation** — Replaces infinite values (`np.inf`) with `NaN`, then drops all `NaN` rows to prevent corrupt values entering the training pipeline.
4. **Result** — Saves a single clean CSV (`data/clean_data.csv`) with over 2.8 million rows ready for training.

### Phase 2: Model Training (`/train`)

The predictive engine uses **XGBoost (Extreme Gradient Boosting)** — chosen for its strong performance on tabular cybersecurity data and its ability to handle class imbalance between normal traffic and rare attack types.

1. **Label Encoding** — Converts attack name strings (`"DDoS"`, `"PortScan"`, `"BENIGN"`) into integers using Scikit-Learn's `LabelEncoder`, since XGBoost requires numeric targets.
2. **Stratified 80/20 Split** — Uses `train_test_split` with `stratify=y` so both train and test sets contain a proportional mix of all attack classes.
3. **XGBoost Training** — Trains with 100 decision trees, max depth 8, learning rate 0.1, using the `hist` tree method for faster computation.
4. **SHAP Explainer** — After training, a `shap.TreeExplainer` is built and saved alongside the model. This allows the system to explain any future prediction by showing which features contributed most to the result.
5. **Export** — Model, explainer, and encoder are all saved as `.pkl` files using `pickle` so they can be reloaded instantly without retraining.

### Phase 3: Prediction via Flask Web UI (`/predict`)

The user uploads a CSV file through the browser. Flask receives it via `request.files`, saves it temporarily, and runs `predict_csv_file()`:

1. Each row of the CSV is aligned to the exact features the model was trained on (missing columns filled with `0`).
2. The model predicts an attack class and confidence score for every row.
3. Results are returned as JSON — total flows, attack count, safe count, per-row predictions — and displayed in the frontend results table.

---

## How to Run the Project

### Prerequisites

- Python 3.x installed
- CICIDS2017 dataset downloaded locally (not uploaded to GitHub — over 2GB)
- Update `DATA_FOLDER` path in `1daycrewai.py` to point to my local `MachineLearningCVE` folder

Install all dependencies:

```bash
pip install pandas numpy scikit-learn xgboost shap flask
```

### Step 1: Start the Flask Server

```bash
python3 1daycrewai.py
```

The server will start at: **http://localhost:5002**

### Step 2: Preprocess the Data

Open your browser and go to:
```
http://localhost:5002
```
Click the **Preprocess** button in the UI — or call the API directly:
```bash
curl -X POST http://localhost:5002/preprocess
```
This combines all 8 CICIDS2017 CSV files and saves `data/clean_data.csv`.

### Step 3: Train the Model

Click the **Train** button in the UI — or call:
```bash
curl -X POST http://localhost:5002/train
```
This trains XGBoost, builds the SHAP explainer, and saves all three `.pkl` files to `models/`.

### Step 4: Run Predictions

Upload any network flow CSV through the browser UI. The system will return:
- Attack type per flow (`BENIGN`, `DDoS`, `PortScan`, etc.)
- Confidence percentage
- Summary: total flows, attack count, safe count

---

## Flask API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/` | Loads the main dashboard (index.html) |
| `GET` | `/status` | Returns whether the model is loaded |
| `POST` | `/preprocess` | Triggers data preprocessing |
| `POST` | `/train` | Triggers model training |
| `POST` | `/predict` | Accepts CSV upload, returns predictions as JSON |

---

## Key Design Decisions

**Why Flask instead of Streamlit?**
The previous version used Streamlit for the UI. This version migrates to Flask to give full control over the frontend (custom HTML/CSS), cleaner separation between backend logic and UI, and standard REST API endpoints that any frontend or tool can call.

**Why XGBoost?**
XGBoost handles tabular data efficiently, supports multi-class classification natively, and works well with SHAP for explainability — making it the right fit for a NIDS that security analysts need to trust and interpret.

**Why SHAP?**
SHAP values provide mathematically grounded explanations for each prediction. Instead of just saying "this is a DDoS attack", the system can show "packet rate and flow duration were the two biggest reasons for this classification."

---

## Attack Classes Detected

The model is trained to classify the following traffic types from CICIDS2017:

- BENIGN (normal traffic)
- DDoS
- PortScan
- Bot
- Infiltration
- Web Attack (Brute Force, XSS, SQL Injection)
- FTP-Patator / SSH-Patator
- DoS (GoldenEye, Hulk, Slowloris, SlowHTTPTest)
- Heartbleed

---

## Notes

- The raw CICIDS2017 dataset is **not included** in this repository due to its size (2GB+). Download it from the [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2017.html).
- Prediction is capped at **10,000 rows** per upload to keep response times reasonable.
- Models are saved to `models/` and auto-loaded on server start — no need to retrain every time.
