# Yojana Sahayak (योजना सहायक)

**Verified government scheme intelligence and evidence-grounded citizen guidance**

Yojana Sahayak helps people discover relevant Indian central and state welfare schemes, understand eligibility, and explore official source documents. It combines hybrid retrieval with administrator-approved rules so that guidance can be traced to supporting evidence.

## Features

- **Evidence-grounded scheme guidance:** A retrieval-augmented assistant uses dense and BM25 retrieval with reciprocal rank fusion (RRF), grounded in verified government documents.
- **Two answer modes:** Simple Mode explains information in citizen-friendly language; Advanced Mode provides statutory references and clause citations.
- **Deterministic eligibility checks:** A seven-step engine applies approved rules using three-valued outcomes: Eligible, Likely Eligible, or Ineligible, with statutory provenance.
- **PDF citations you can inspect:** Page-bounded ingestion preserves source text and PDF point coordinates (`[x0, y0, x1, y1]`) for click-to-inspect citations.
- **Speech in Hindi and English:** Browser speech recognition supports live editable input; sentence-chunked text-to-speech and an eight-band Web Audio visualizer provide spoken responses.
- **Nearby service locations:** A Leaflet and OpenStreetMap locator helps find Common Service Centres (CSCs), Seva Kendras, and government offices.
- **Administrator console:** Review source registry compliance, discovery jobs, candidate documents, eligibility rules, and audit exports.
- **Hindi, English, and themes:** Localized interfaces support Hindi and English, with light and dark themes.

## Getting started

### Requirements

- Python and `pip`
- Node.js and npm
- A modern browser

### 1. Start the backend

From the repository root, create and activate a virtual environment, install the backend dependencies, and start the API:

```bash
python -m venv .venv
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

Activate it in Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Then install dependencies and run the backend:

```bash
pip install -r backend/requirements.txt
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8005 --reload
```

### 2. Start the frontend

In a second terminal:

```bash
cd apps/web
npm install
npm run dev -- --host 127.0.0.1 --port 5173
```

Open [http://127.0.0.1:5173](http://127.0.0.1:5173).

## Documentation

Project manuals are in [`docs/`](docs/INDEX.md):

- [System architecture](docs/ARCHITECTURE.md)
- [Local setup](docs/LOCAL_SETUP.md)
- [Environment variables](docs/ENVIRONMENT_VARIABLES.md)
- [RAG pipeline](docs/RAG_PIPELINE.md)
- [PDF ingestion and demo](docs/PDF_INGESTION_AND_DEMO.md)
- [Administrator guide](docs/ADMIN_GUIDE.md)
- [Demo access](docs/DEMO_ACCESS.md)
- [Deployment](docs/DEPLOYMENT.md)
- [Testing](docs/TESTING.md)
- [Security and data protection](docs/SECURITY.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)

## Run checks

Run the backend test suite:

```bash
python -m pytest backend/tests/ -v
```

Build the frontend:

```bash
npm --prefix apps/web run build
```

## How scheme guidance is grounded

The assistant retrieves relevant passages from verified government material. Eligibility outcomes are evaluated separately by the deterministic rules engine using administrator-approved rules. Consult the cited official documents for the applicable conditions and details; the application is a guidance tool and does not replace decisions by the responsible government authority.

## Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request. Include a clear description of the change and the checks you ran.

## License

No license information was provided. Add a `LICENSE` file and update this section before publishing the repository for reuse.
