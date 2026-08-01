<div align="center">

# 🩺 RxGuard

### *Clinical Medication Reconciliation & Conflict Detection Platform*

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![React 18](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Render](https://img.shields.io/badge/Render-Blueprint-46E3B7?style=for-the-badge&logo=render&logoColor=black)](./render.yaml)

<br/>

<p align="center">
  <strong>RxGuard</strong> is a full-stack clinical safety platform built with <strong>FastAPI</strong>, <strong>MongoDB</strong>, and <strong>React</strong>. It ingests patient medication lists from disparate clinical sources (EMR, hospital discharge, patient-reported), stores immutable versioned snapshots, automatically flags <strong>dose mismatches</strong>, <strong>active/stopped status conflicts</strong>, and <strong>blacklisted drug interactions</strong>, and gives clinicians a side-by-side audit console to resolve conflicts with full accountability.
</p>

<p align="center">
  <a href="#-highlights">Highlights</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-conflict-detection-rules">Conflict Rules</a> •
  <a href="#-clinician-web-console">Web Console</a> •
  <a href="#-api-reference">API Reference</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-testing">Tests</a>
</p>

</div>

---

## 📊 At a Glance

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>3 Conflict Types</h3>Dose mismatches, status conflicts &amp; blacklisted class pairs</td>
    <td align="center" width="25%"><h3>Append-Only History</h3>Immutable longitudinal medication snapshots per patient</td>
    <td align="center" width="25%"><h3>69 Automated Tests</h3>Unit, API, versioning &amp; real MongoDB aggregation tests</td>
    <td align="center" width="25%"><h3>Audit-Ready</h3>Full resolution trail (<code>chosen_source</code>, <code>resolved_by</code>, <code>reason</code>)</td>
  </tr>
</table>

---

## ✨ Highlights

- **Multi-Source Ingestion & Normalization**: Accepts medication lists from clinic EMRs, hospital discharge summaries, or patient intake forms; normalizes drug names and dosages (`normalize_med()`) prior to persistence and rule matching.
- **Deterministic Conflict Detection Engine**: Compares every newly ingested snapshot against all prior snapshots for the same patient to flag:
  - `dose_mismatch` — divergent doses for the same medication across clinical sources.
  - `status_conflict` — medication marked `active` in one source and `stopped` in another.
  - `class_conflict` — contraindicated drug combinations defined in [`rules.json`](./backend/data/rules.json) (e.g., *aspirin vs warfarin*, *ibuprofen vs diclofenac*).
- **Zero-Duplicate Alerting**: Generates symmetric deduplication keys so re-ingesting an existing conflict never floods the clinician queue with duplicate warnings.
- **Append-Only Snapshot Versioning**: Every `/ingest` call writes an immutable versioned document in `medication_snapshots`, preserving exact clinical state across every point in time.
- **MongoDB Aggregation Analytics**: Computes clinic-level workload breakdowns, unresolved conflict counts, and 30-day multi-conflict clinical telemetry via `$lookup` and `$group` pipelines.
- **Accessible Clinician Console**: React SPA built with risk-first sorting, color-blind-safe semantic status badges, side-by-side conflict comparisons, and an interactive version timeline.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Sources["Clinical Input Sources"]
        EMR["Clinic EMR"]
        HD["Hospital Discharge"]
        PR["Patient Reported"]
    end

    subgraph API["RxGuard FastAPI Backend"]
        Ingest["POST /ingest"]
        Norm["normalize_med()\nLowercase & Whitespace Strip"]
        Engine["conflict_engine.py\nCompare vs Prior Snapshots + rules.json"]
        Dedup["Symmetric Deduplication Key"]
        Routes["REST Routes & Aggregation Pipelines"]
    end

    subgraph DB["MongoDB Collections"]
        Patients[("patients\n(_id, clinic_id)")]
        Snapshots[("medication_snapshots\n(append-only versions)")]
        Conflicts[("conflicts\n(unresolved & resolved audit trail)")]
    end

    subgraph UI["RxGuard React Console"]
        Overview["Overview & Clinic Queue"]
        PatientsUI["Patient Directory"]
        Detail["Side-by-Side Diff & Resolve Dialog"]
    end

    EMR --> Ingest
    HD --> Ingest
    PR --> Ingest

    Ingest --> Norm --> Snapshots
    Norm --> Engine
    Snapshots --> Engine
    Engine --> Dedup --> Conflicts
    Patients <--> Routes
    Snapshots <--> Routes
    Conflicts <--> Routes
    Routes <--> UI
```

---

## ⚠️ Conflict Detection Rules

| Conflict Type | Trigger Condition | Clinical Example | Severity Handling |
| :--- | :--- | :--- | :--- |
| **`dose_mismatch`** | Same normalized drug appears with different doses across two snapshots (including missing dose vs supplied dose) | `ibuprofen 800mg` vs `200mg` | Flagged for dose verification |
| **`status_conflict`** | Same drug is `active` in one clinical source and `stopped` in another | `metformin` active vs stopped | Flagged for continuation decision |
| **`class_conflict`** | Contraindicated drug pair present across active records (per [`rules.json`](./backend/data/rules.json), alphabetized pair key) | `aspirin vs warfarin` | Highlighted as critical interaction |

---

## 🖥 Clinician Web Console

| View | Purpose | Key Design Decisions |
| :--- | :--- | :--- |
| **Overview** | System totals, clinic workload breakdown, and prioritized review queue | Queue sorts highest-risk patients first (most unresolved conflicts, interactions prioritized) |
| **Patients** | Searchable, sortable patient directory with clinic and *"Needs Review"* filters | Surfaces total vs unresolved conflict badges at a glance |
| **Patient Detail** | Side-by-side conflicting source comparison, Resolution Dialog & Snapshot Timeline | Conflicting values sit side-by-side for instant visual scanning; status uses explicit text + color |
| **Submit List** | Structured form for recording new medication lists from any clinical source | Validates normalized entries before submitting to `/ingest` |

---

## 📡 API Reference

Interactive Swagger documentation is available at `/docs` when running the backend.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Health check confirming RxGuard API availability |
| `POST` | `/ingest` | Ingest a medication list from a clinical source and run conflict detection |
| `GET` | `/conflicts/{patient_id}` | Retrieve all conflicts (unresolved & resolved) for a patient |
| `GET` | `/snapshots/{patient_id}` | Fetch complete append-only medication version history |
| `POST` | `/resolve` | Mark a conflict resolved with `chosen_source`, `reason`, and `resolved_by` audit fields |
| `GET` | `/patients-with-conflicts?clinic_id=X` | Query patients in a clinic with $\ge 1$ unresolved conflict |
| `GET` | `/conflict-stats` | Per-clinic aggregation of patients with $\ge 2$ conflicts in the last 30 days |
| `GET` | `/patients?clinic_id=X` | List patients with total and unresolved conflict counts (`clinic_id` optional) |

---

## 🚀 Quick Start

### Prerequisites
- **Python 3.10+**
- **Node.js 18+**
- **MongoDB** (local instance or MongoDB Atlas URI)

### 1. Clone & Start the Backend

```bash
git clone https://github.com/nitin-code6/RxGuard.git
cd RxGuard/backend

# Create & activate virtual environment
python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure MongoDB URI
echo "MONGO_URL=mongodb://localhost:27017" > .env

# Seed synthetic clinical data (15 patients across 3 clinics)
python seed/seed_data.py

# Launch FastAPI server
uvicorn main:app --reload
```

- **Backend API:** [http://localhost:8000](http://localhost:8000)
- **Swagger UI:** [http://localhost:8000/docs](http://localhost:8000/docs)

### 2. Start the Frontend Console

```bash
cd RxGuard/frontend

# Install packages
npm install

# Configure API URL if not using localhost:8000
cp .env.example .env

# Launch Vite dev server
npm run dev
```

- **RxGuard Web Console:** [http://localhost:5173](http://localhost:5173)

---

## ☁️ Deployment (Render Blueprint)

RxGuard ships with [`render.yaml`](./render.yaml) to deploy both services from one repository:

1. **Backend Web Service (`rxguard-api`)**: Python runtime in `backend/` running `uvicorn main:app --host 0.0.0.0 --port $PORT` (requires `MONGO_URL`, optional `ALLOWED_ORIGINS`).
2. **Frontend Static Site (`rxguard-web`)**: Vite production build (`npm ci && npm run build`) serving `frontend/dist` with `VITE_API_URL` pointing to the backend URL.

---

## 📂 Project Structure

```text
RxGuard/
├── backend/
│   ├── config/db.py              # MongoDB client, collections & indexes
│   ├── data/rules.json           # Contraindicated drug classes & max dose rules
│   ├── model/schemas.py          # Pydantic v2 request & response contracts
│   ├── routes/meds.py            # FastAPI endpoints & aggregation pipelines
│   ├── seed/seed_data.py         # Synthetic generator (15 patients, 3 clinics)
│   ├── services/
│   │   ├── conflict_engine.py    # Multi-snapshot diffing & symmetric deduplication
│   │   └── normalize.py          # Drug name and dosage normalization
│   ├── tests/                    # 69 unit, API & MongoDB aggregation tests
│   ├── SCHEMA.md                 # MongoDB schema & indexing rationale
│   ├── main.py                   # FastAPI entrypoint & CORS setup
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/client.js         # Typed backend HTTP client
│   │   ├── components/
│   │   │   ├── conflicts/        # ConflictCard, ConflictComparison, ResolveDialog
│   │   │   ├── ingest/           # MedicationRows builder
│   │   │   ├── layout/           # AppShell, Sidebar, ApiStatus
│   │   │   ├── snapshots/        # SnapshotTimeline
│   │   │   └── ui/               # Reusable design system primitives
│   │   ├── hooks/useAsync.js     # Cancellation-safe data hook
│   │   ├── pages/                # OverviewPage, PatientsPage, PatientDetailPage, IngestPage
│   │   └── styles/               # Design tokens, base, layout & component styles
│   └── package.json
└── render.yaml                   # Dual-service Render deployment blueprint
```

---

## 🧪 Testing

RxGuard tests run against a dedicated real MongoDB test database (`med_service_test`, wiped cleanly before each test via `conftest.py`) rather than `mongomock`, ensuring full fidelity for `$lookup` and `$group` aggregation stages:

```bash
cd backend
pytest -v
```

| Test Suite | Tests | Scope |
| :--- | :---: | :--- |
| [`test_normalize.py`](./backend/tests/test_normalize.py) | 8 | Drug name & dosage normalization edge cases |
| [`test_conflict_engine.py`](./backend/tests/test_conflict_engine.py) | 24 | Dose/status/class rules, deduplication & malformed inputs |
| [`test_api.py`](./backend/tests/test_api.py) | 25 | FastAPI endpoints, conflict rules & snapshot versioning |
| [`test_aggregations.py`](./backend/tests/test_aggregations.py) | 12 | Clinic-scoped aggregation queries & 30-day window filtering |

---

## ⚖️ Engineering Decisions & Trade-offs

- **Append-Only Snapshots**: Preserves complete clinical provenance without mutating past reports (see [`backend/SCHEMA.md`](./backend/SCHEMA.md)).
- **Human-in-the-Loop Resolution**: Conflicts are never auto-resolved; clinicians record `chosen_source`, `reason`, `resolved_by`, and `resolved_at` while preserving historical records.
- **Normalized Clinic Scoping**: `clinic_id` resides on the `patients` collection to avoid data duplication across snapshots, joined via `$lookup` during clinic-level aggregation.
- **Rules Extensibility**: Static [`rules.json`](./backend/data/rules.json) enables auditable clinical review without external database dependencies and can be swapped in `conflict_engine.py`.
- **Planned Enhancements**: Unit conversion normalization (`1g` vs `1000mg`), max-dose enforcement alerts, OAuth2/RBAC clinician authentication, and cursor pagination for large patient rosters.

---

## 👨‍💻 Author

<div align="center">

**Nitin Kumar**

[![GitHub](https://img.shields.io/badge/GitHub-nitin--code6-181717?style=for-the-badge&logo=github)](https://github.com/nitin-code6)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nitbit07-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/nitbit07)
[![Portfolio](https://img.shields.io/badge/Portfolio-nitincode.vercel.app-2b5797?style=for-the-badge)](https://nitincode.vercel.app/)
[![Email](https://img.shields.io/badge/Email-nitbit710%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nitbit710@gmail.com)

</div>
