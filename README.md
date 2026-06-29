# fastapi-invoice-agent

A full-stack reference project that shows how to integrate **IBM watsonx Orchestrate AI agents** with a custom chat UI. A FastAPI proxy service handles authentication and polling against the watsonx Orchestrate Runs API, while a React front end (built with Carbon Design System) renders the streamed responses.

---

## Repository structure

```
├── backend_code/          # FastAPI proxy service
│   ├── api/
│   │   └── main.py        # Application entrypoint
│   ├── Dockerfile
│   ├── requirements.txt
│   └── env.sample         # Required environment variables (template)
├── frontend_code/         # React chat UI
│   ├── src/
│   │   ├── App.js         # Chat component
│   │   └── App.css
│   └── package.json
├── spendanalysis_nocode_agent/   # Optional: no-code agent setup guide
└── invoice_dataset.csv           # Sample dataset for the Spend Analysis agent
```

---

## How it works

```
Browser (React)
     │  HTTP GET /chat/v2?query=…&agent_id=…
     ▼
FastAPI proxy  (IBM Code Engine)
     │  POST /v1/orchestrate/runs   (+ IBM IAM token)
     ▼
watsonx Orchestrate
     │  agent response (JSON)
     ▼
FastAPI proxy  ── parses & returns ──► Browser
```

1. The React front end sends the user message and an `agent_id` to the FastAPI `/chat/v2` endpoint.
2. FastAPI exchanges an IBM API key for a short-lived IAM token (cached for 50 min).
3. It posts the message to the watsonx Orchestrate Runs API and either reads an inline result or polls by `run_id` until the agent completes.
4. The final text is returned as JSON and displayed in the chat window.

---

## Prerequisites

| Component | Requirement |
|-----------|-------------|
| Python    | >= 3.10, < 3.13 |
| Node.js   | >= 18 |
| Container runtime | Podman or Docker (for deployment) |
| IBM Cloud account | Required for watsonx Orchestrate & Code Engine |

---

## Quick start

### 1 — Clone the repository

```bash
git clone https://github.com/<your-username>/fastapi-invoice-agent.git
cd fastapi-invoice-agent
```

### 2 — Set up the backend

```bash
cd backend_code

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy the env template and fill in your values
cp env.sample .env
```

Edit `.env` with your credentials (see [Environment variables](#environment-variables) below), then start the server:

```bash
uvicorn api.main:app --reload --port 8000
```

The API is now available at `http://localhost:8000`.  
Interactive docs: `http://localhost:8000/docs`

### 3 — Set up the frontend

```bash
cd frontend_code
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment variables

Create `backend_code/.env` using `backend_code/env.sample` as a template:

| Variable | Description |
|----------|-------------|
| `THREAD_ENDPOINT` | watsonx Orchestrate Runs API URL (e.g. `https://api.<region>.watson-orchestrate.cloud.ibm.com/instances/<id>/v1/orchestrate/runs`) |
| `TOKEN_ENDPOINT` | IBM IAM token endpoint (e.g. `https://iam.cloud.ibm.com/identity/token`) |
| `API_KEY` | IBM API key used to obtain IAM tokens |
| `TOKEN_TTL_SECONDS` | *(optional)* Token cache lifetime in seconds — defaults to `3000` (50 min) |

> **Never commit your `.env` file.** The `backend_code/.gitignore` already excludes it.

---

## API reference

### `GET /chat/v2`

Non-streaming endpoint. Submits a query to the configured watsonx Orchestrate agent and returns the completed response.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | ✓ | The user's message |
| `agent_id` | string | ✓ | watsonx Orchestrate agent ID |
| `thread_id` | string | | Continue an existing conversation thread |
| `include_raw` | int (0/1) | | Include the raw upstream payload in the response |

**Response (200)**

```json
{
  "error_message": false,
  "status": "completed",
  "response": "Here are the duplicate invoices …",
  "thread_id": "abc123"
}
```

---

## Deploying the backend to IBM Code Engine

Full step-by-step instructions are in [`backend_code/api/deployment-guide.md`](backend_code/api/deployment-guide.md).

**Summary:**

```bash
# 1. Build and push the image
docker buildx build --platform linux/amd64 --push \
  -t us.icr.io/<your-namespace>/fastapi-invoice-agent:latest .

# 2. Create registry secret in Code Engine
ibmcloud ce registry create \
  --name icr-secret \
  --server us.icr.io \
  --username iamapikey \
  --password <YOUR_IBM_CLOUD_API_KEY>

# 3. Deploy / update the application
ibmcloud ce application update \
  --name fastapi-invoice-agent \
  --image us.icr.io/<your-namespace>/fastapi-invoice-agent:latest \
  --registry-secret icr-secret \
  --port 8080
```

---

## Optional: Spend Analysis no-code agent

The `spendanalysis_nocode_agent/` folder contains a guided walkthrough for building a Spend Analysis agent inside watsonx Orchestrate without writing any code. The `invoice_dataset.csv` file at the root of this repository is used as the knowledge base for that agent.

See [`spendanalysis_nocode_agent/README.md`](spendanalysis_nocode_agent/README.md) for instructions.

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Backend | Python · FastAPI · Uvicorn · httpx |
| Frontend | React 19 · Carbon Design System · react-markdown |
| Container | Docker / Podman |
| Cloud | IBM Code Engine · IBM watsonx Orchestrate · IBM IAM |

---

## Disclaimer

This is proof-of-concept quality code. It is **not** intended for production use as-is. Security hardening, proper secret management, and additional error handling are recommended before any production deployment.

---

## License

This project is licensed under the Apache 2.0 License.
