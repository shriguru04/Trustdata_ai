# TrustAI — Data Intelligence Workspace

**An Evidence-Based Data Profiling, Quality Inspection & Natural-Language Query Platform**

TrustAI is a local full-stack data intelligence workspace designed to help users understand, inspect, and explore structured datasets through automated data profiling, data-quality analysis, column distribution visualization, and natural-language aggregation queries.

The platform transforms raw CSV data into meaningful insights by combining data engineering, statistical analysis, and structured natural-language query interpretation.

---

## Overview

Working with raw datasets often involves repetitive tasks such as understanding data structures, identifying missing values, detecting duplicates, inspecting column distributions, and writing aggregation queries.

TrustAI simplifies this workflow by providing a centralized workspace where users can upload datasets, examine data-quality signals, explore statistical distributions, and ask supported analytical questions using natural language.

### Key Objectives

- Simplify dataset exploration and understanding.
- Automate data profiling and quality inspection.
- Identify missing values, duplicate records, and data inconsistencies.
- Visualize column distributions and statistical characteristics.
- Enable structured natural-language aggregation queries.
- Provide transparent query plans for review before execution.

---

## Features

### 1. Dataset Management
- Upload CSV datasets.
- Store uploaded datasets locally.
- Manage datasets through the workspace.
- Preview uploaded records.

### 2. Data Profiler
- Automatic column-type inference.
- Dataset-level statistical summaries.
- Missing-value analysis.
- Duplicate-record detection.
- Column distribution exploration.
- Dataset structure inspection.

### 3. Data Quality Inspection
- Detect missing values.
- Identify duplicate records.
- Generate data-quality signals.
- Inspect column-level quality information.
- Evaluate dataset completeness.

### 4. AI Query Studio
- Interpret supported natural-language aggregation questions.
- Generate structured query plans.
- Review generated plans before execution.
- Execute supported analytical aggregations.
- Return structured query results.

### 5. Data Visualization
- Explore column distributions.
- Understand numerical and categorical data.
- Analyze dataset characteristics through visual representations.

### 6. Data Preview
- Inspect sample records.
- Explore uploaded dataset contents.
- Understand column names and values.

---

## System Architecture

```text
              USER
               |
               v
       TRUSTAI FRONTEND
          (React + Vite)
               |
               v
          FASTAPI BACKEND
               |
       +-------+--------+
       |       |        |
       v       v        v
    Dataset  Profiling  Query
    Upload   Service    Service
       |       |        |
       v       v        v
     CSV    Data       Natural Language
    Storage Quality    Query Processing
       |       |        |
       +-------+--------+
               |
               v
       STRUCTURED RESULTS
               |
       +-------+--------+
       |       |        |
       v       v        v
     Profiler Quality  AI Query
     Results  Signals  Results
               |
               v
         TRUSTAI UI
```

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Programming Language | TypeScript |
| Frontend Build Tool | Vite |
| Backend | Python |
| Backend Framework | FastAPI |
| Data Processing | Pandas |
| Data Storage | Local File Storage |
| API Communication | REST API |
| Testing | Pytest |
| Package Management | npm, pip |
| Development Environment | VS Code |

---

## Project Structure

```text
TrustAI_Rebuilt/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── db.py
│   │   ├── models.py
│   │   │
│   │   └── services/
│   │       ├── profiling.py
│   │       └── query.py
│   │
│   ├── storage/
│   │   └── uploads/
│   │
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── api.ts
│   │   ├── main.tsx
│   │   └── styles.css
│   │
│   ├── package.json
│   └── vite.config.ts
│
├── sample-data/
│   └── complex_sales_dataset_2000.csv
│
└── README.md
```

---

## Prerequisites

Before running the application, install the following:

- Python 3.10 or newer (Python 3.11–3.13 recommended).
- Node.js LTS.
- npm.
- Git (optional).
- Visual Studio Code (recommended).

Verify your installations:

```powershell
python --version
node -v
npm -v
```

---

## Installation & Setup

### Step 1: Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd TrustAI_Rebuilt
```

If you already have the project locally, open its root directory in VS Code.

### Step 2: Configure the Backend

Open PowerShell in the project root.

```powershell
cd backend
```

Create a Python virtual environment:

```powershell
py -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Then activate again:

```powershell
.\.venv\Scripts\Activate.ps1
```

Upgrade pip:

```powershell
python -m pip install --upgrade pip
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

### Step 3: Start the Backend Server

From the backend directory:

```powershell
uvicorn app.main:app --reload
```

Backend URL:

http://localhost:8000

Interactive API documentation:

http://localhost:8000/docs

### Step 4: Configure the Frontend

Open a separate PowerShell terminal.

Navigate to the frontend directory:

```powershell
cd frontend
```

Install dependencies:

```powershell
npm install
```

Start the development server:

```powershell
npm run dev
```

Frontend URL:

http://localhost:5173

**Important:** Keep both backend and frontend terminals running while using TrustAI.

---

## Getting Started

Follow these steps to explore the application.

### 1. Open TrustAI

Navigate to:

http://localhost:5173

### 2. Upload a Dataset

- Open the Datasets section.
- Select the CSV upload option.
- Upload the sample dataset.

Sample dataset:

`sample-data/complex_sales_dataset_2000.csv`

### 3. Explore Data Profiler

Open Data Profiler to inspect:

- Column names and inferred types.
- Missing-value statistics.
- Duplicate records.
- Numerical and categorical distributions.

### 4. Inspect Data Quality

Open Data Quality to explore detected quality signals and dataset completeness.

### 5. Use AI Query Studio

Open AI Query Studio and enter a supported natural-language aggregation question.

Review the generated query plan before execution.

### 6. Explore Data Preview

Open Data Preview to inspect sample records from the uploaded dataset.

---

## Running Backend Tests

Navigate to the backend directory and activate the virtual environment.

Run:

```powershell
pytest -q
```

This executes the available backend test suite.

---

## API Documentation

TrustAI uses FastAPI to expose backend functionality through REST APIs.

Once the backend is running, access the interactive Swagger documentation:

http://localhost:8000/docs

You can inspect available endpoints, request parameters, response structures, and test supported API operations.

---

## Troubleshooting

### Issue 1: Python command not recognized

Verify Python installation:

```powershell
python --version
```

If the `py` launcher is unavailable, use:

```powershell
python -m venv .venv
```

### Issue 2: PowerShell activation error

Run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Then:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Issue 3: npm is not recognized

Add the standard Node.js directory to the current terminal PATH:

```powershell
$env:Path = "C:\Program Files\nodejs;$env:Path"
```

Verify:

```powershell
node -v
npm -v
```

Alternatively, run npm directly:

```powershell
& "C:\Program Files\nodejs\npm.cmd" install
& "C:\Program Files\nodejs\npm.cmd" run dev
```

### Issue 4: Frontend cannot connect to backend

Check that:

1. The backend is running on port 8000.
2. The frontend is running on port 5173.
3. The backend API documentation opens successfully.
4. The frontend API configuration points to the correct backend URL.

Backend health and API documentation should be checked before debugging frontend requests.

---

## Current Limitations

This version is a local development prototype.

- CSV is the currently supported ingestion format.
- Natural-language query interpretation supports a limited set of aggregation patterns.
- Generated query plans should be reviewed before execution.
- The completeness indicator measures non-missing cells; it does not represent overall dataset accuracy or trustworthiness.
- Authentication and multi-tenant isolation are not implemented.
- Production-grade audit retention and security hardening are not included.
- Uploaded files are stored locally.
- The frontend requires the backend to be available on port 8000.

---

## Future Scope

The following improvements can extend TrustAI into a more comprehensive data intelligence platform:

- Natural-language conversational data analysis using LLMs.
- Retrieval-Augmented Generation (RAG) for dataset-aware responses.
- Advanced Text-to-SQL capabilities.
- SQL validation and execution safeguards.
- Evidence-backed analytical explanations.
- Data provenance and query traceability.
- Explainable AI (XAI) integration.
- Advanced anomaly and outlier detection.
- Automated exploratory data analysis.
- Excel and database ingestion support.
- Role-based authentication and access control.
- Cloud deployment and scalable infrastructure.

---

## Project Vision

TrustAI aims to make data analysis more accessible, transparent, and reliable.

Rather than simply generating analytical answers, the long-term vision is to provide insights that users can inspect, understand, validate, and trace back to their underlying data.

**Core Principle: Every analytical insight should be understandable, evidence-backed, and traceable.**

---

## License

This project is currently a development prototype. Add an appropriate open-source license before distributing it publicly.

---

**TrustAI — Turning Raw Data into Reliable Intelligence.**
