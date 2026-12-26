# TrustAI — Data Intelligence Workspace

TrustAI is a local full-stack prototype for CSV dataset profiling, data-quality inspection,
column distribution exploration, and structured natural-language aggregation queries.

## Project structure

```text
TrustAI_Rebuilt/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── db.py
│   │   ├── models.py
│   │   └── services/
│   │       ├── profiling.py
│   │       └── query.py
│   ├── storage/uploads/
│   ├── tests/
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── api.ts
│   │   ├── main.tsx
│   │   └── styles.css
│   ├── package.json
│   └── vite.config.ts
└── sample-data/
    └── complex_sales_dataset_2000.csv
```

## Requirements

- Python 3.10 or newer (Python 3.11–3.13 recommended)
- Node.js LTS with npm
- Windows PowerShell or CMD

## 1. Start the backend (Windows PowerShell)

Open a terminal in the project root:

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
uvicorn app.main:app --reload
```

If PowerShell blocks activation, run this once in that terminal and activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
```

Backend API: http://localhost:8000  
API documentation: http://localhost:8000/docs

## 2. Start the frontend (a separate terminal)

Open a second PowerShell terminal in the project root. If `npm` or `node`
is not recognized in PowerShell but works in CMD, add the standard Node.js
installation directory to the current terminal PATH:

```powershell
$env:Path = "C:\Program Files\nodejs;$env:Path"
node -v
npm -v
```

Then install and start the frontend:

```powershell
cd frontend
npm install
npm run dev
```

If `npm` still cannot be resolved, call the npm command directly:

```powershell
& "C:\Program Files\nodejs\npm.cmd" install
& "C:\Program Files\nodejs\npm.cmd" run dev
```

Frontend: http://localhost:5173

Keep both terminal windows open while using the application.

## 3. Try the sample dataset

In the TrustAI interface:
1. Open **Datasets**.
2. Upload `sample-data/complex_sales_dataset_2000.csv`.
3. Open **Data Profiler** to inspect inferred column types, missing values,
   duplicates, and column distributions.
4. Open **Data Quality** to inspect detected quality signals.
5. Open **AI Query Studio** to interpret and execute supported aggregation questions.
6. Open **Data Preview** to inspect sample records.

## 4. Run backend tests

From the `backend` directory with its virtual environment activated:

```powershell
pytest -q
```

## Notes and current limitations

- CSV upload is the supported ingestion format in this prototype.
- Natural-language query interpretation supports a limited set of aggregation patterns.
  Review the generated plan before execution.
- The completeness indicator measures non-missing cells; it is not a universal trust,
  correctness, or accuracy score.
- This is a local development prototype, not a production deployment. Authentication,
  multi-tenant isolation, audit retention, and production hardening are not included.
- The frontend requires the backend to be running on port 8000.

## Troubleshooting

### `npm` is not recognized in PowerShell

Run:

```powershell
$env:Path = "C:\Program Files\nodejs;$env:Path"
npm -v
```

If that works, add `C:\Program Files\nodejs\` to your Windows user `Path`
environment variable to make the change permanent, then reopen PowerShell.

### Frontend cannot connect to the API

Confirm the backend is running and open http://localhost:8000/docs.
