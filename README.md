# Système Multi-Agents Médical

Projet académique — Orientation clinique préliminaire avec LangGraph.

> ⚠️ Ce système ne remplace pas une consultation médicale.

## Architecture
medical-multiagent/
├── backend/
│   ├── app/
│   │   ├── state.py          # MedicalState partagé
│   │   ├── graph.py          # Graphe LangGraph
│   │   ├── api.py            # API FastAPI
│   │   ├── nodes/
│   │   │   ├── supervisor.py
│   │   │   ├── diagnostic_agent.py
│   │   │   ├── physician_review.py
│   │   │   └── report_agent.py
│   │   └── tools/
│   │       ├── patient_tools.py
│   │       └── care_tools.py
│   ├── langgraph.json
│   └── pyproject.toml
├── mcp_server/
│   └── server.py
└── frontend/
└── app.py

## Installation

### Prérequis
- Python 3.11+
- [uv](https://astral.sh/uv)
- Compte [Groq](https://console.groq.com) (gratuit)

### Setup

```bash
cd backend
uv sync --all-groups
```

### Configuration `.env`

```env
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxx
```

## Lancement

### 1. Backend FastAPI

```bash
cd backend
uv run uvicorn app.api:app --reload --port 8000
```

### 2. Frontend Streamlit

```bash
cd backend
uv run streamlit run ..\frontend\app.py
```

### 3. LangGraph Studio

```bash
cd backend
uv run langgraph dev
```

## Workflow
START → Supervisor → DiagnosticAgent (5 questions)
→ Supervisor → PhysicianReview (Human-in-the-Loop)
→ Supervisor → ReportAgent → END

## Agents

| Agent | Rôle |
|---|---|
| Supervisor | Orchestre le workflow |
| DiagnosticAgent | Pose 5 questions et produit la synthèse clinique |
| PhysicianReview | Validation humaine du médecin traitant |
| ReportAgent | Génère le rapport final structuré |

## API Endpoints

| Méthode | Endpoint | Description |
|---|---|---|
| POST | `/consultation/start` | Démarre une consultation |
| POST | `/consultation/answer` | Soumet une réponse patient |
| POST | `/consultation/resume` | Valide la revue médecin |
| GET | `/consultation/{thread_id}` | État de la consultation |
| GET | `/consultation/{thread_id}/report` | Rapport final |

## Technologies

- LangGraph + LangChain
- Groq (llama-3.1-8b-instant)
- FastAPI + Uvicorn
- MCP (Model Context Protocol)
- Streamlit
![alt text](image.png)# projet-SMA
