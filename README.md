<div align="center">
  <br/>
  <img src="https://img.shields.io/badge/status-active-success?style=for-the-badge" alt="Status: Active"/>
  <img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="License: MIT"/>
  <img src="https://img.shields.io/badge/python-3.10+-blue?style=for-the-badge&logo=python" alt="Python 3.10+"/>
  <img src="https://img.shields.io/badge/LLM-ready-8A2BE2?style=for-the-badge" alt="LLM Ready"/>

  <br/>
  <br/>

  <h1>ROPES</h1>
  <p><strong>R</strong>eal-world <strong>O</strong>perational & <strong>P</strong>ractical <strong>E</strong>valuation <strong>S</strong>andbox</p>
  <p><em>Generate real-world technical assessments for freelance IT roles -- built for LLMs and human evaluators alike.</em></p>

  <br/>

  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_Start-1a1a2e?style=for-the-badge" /></a>
  <a href="#-cli-usage"><img src="https://img.shields.io/badge/CLI_Usage-1a1a2e?style=for-the-badge" /></a>
  <a href="#-web-ui"><img src="https://img.shields.io/badge/Web_UI-1a1a2e?style=for-the-badge" /></a>
  <a href="#-available-domains"><img src="https://img.shields.io/badge/Domains-1a1a2e?style=for-the-badge" /></a>
  <a href="#-extending"><img src="https://img.shields.io/badge/Extending-1a1a2e?style=for-the-badge" /></a>
  <a href="#-scoring"><img src="https://img.shields.io/badge/Scoring-1a1a2e?style=for-the-badge" /></a>
</div>

<br/>

<p align="center">
  <strong>R</strong>eal-world <strong>O</strong>perational & <strong>P</strong>ractical <strong>E</strong>valuation <strong>S</strong>andbox
  <br/>
  <em>Generate real-world technical assessments for freelance IT roles -- built for LLMs and human evaluators alike.</em>
</p>

<br/>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python" alt="Python 3.10+"/>
  <img src="https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/LLM_Ready-8A2BE2?style=flat-square" alt="LLM Ready"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License"/>
</p>

<br/>

<p align="center">
  <strong>R</strong>eal-world <strong>O</strong>perational & <strong>P</strong>ractical <strong>E</strong>valuation <strong>S</strong>andbox
  <br/>
  <em>Generate real-world technical assessments for freelance IT roles -- built for LLMs and human evaluators alike.</em>
</p>

<br/>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_Start-1a1a2e?style=for-the-badge" /></a>
  <a href="#-cli-usage"><img src="https://img.shields.io/badge/CLI_Usage-1a1a2e?style=for-the-badge" /></a>
  <a href="#-web-ui"><img src="https://img.shields.io/badge/Web_UI-1a1a2e?style=for-the-badge" /></a>
  <a href="#-available-domains"><img src="https://img.shields.io/badge/Domains-1a1a2e?style=for-the-badge" /></a>
  <a href="#-extending"><img src="https://img.shields.io/badge/Extending-1a1a2e?style=for-the-badge" /></a>
  <a href="#-scoring"><img src="https://img.shields.io/badge/Scoring-1a1a2e?style=for-the-badge" /></a>
</p>

<br/>

<p align="center">
  <strong>R</strong>eal-world <strong>O</strong>perational & <strong>P</strong>ractical <strong>E</strong>valuation <strong>S</strong>andbox
  <br/>
  <em>Generate real-world technical assessments for freelance IT roles -- built for LLMs and human evaluators alike.</em>
</p>

<br/>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python" alt="Python 3.10+"/>
  <img src="https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/LLM_Ready-8A2BE2?style=flat-square" alt="LLM Ready"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License"/>
</p>

<br/>

<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li><a href="#-features">Features</a></li>
    <li><a href="#-quick-start">Quick Start</a></li>
    <li><a href="#-cli-usage">CLI Usage</a>
      <ul>
        <li><a href="#generate">generate</a></li>
        <li><a href="#list">list</a></li>
        <li><a href="#score">score</a></li>
      </ul>
    </li>
    <li><a href="#-web-ui">Web UI</a></li>
    <li><a href="#-available-domains">Available Domains</a></li>
    <li><a href="#-extending">Extending</a></li>
    <li><a href="#-scoring-system">Scoring System</a></li>
    <li><a href="#-project-structure">Project Structure</a></li>
    <li><a href="#-license">License</a></li>
  </ol>
</details>

<br/>

---

## Features

- **7 domain modules** covering 46+ trigger keywords (frontend, backend, DevOps, network, security, database, testing)
- **Structured output** -- every assessment has context, task, deliverables, edge cases, and skills tested
- **JSON output** (`--format json`) for LLM parsing or programmatic use
- **Scoring system** -- rubric per assessment with weighted criteria; score candidate results via CLI
- **Web UI** -- FastAPI frontend with interactive assessment generation and REST API
- **Extensible** -- add new domains by writing a single Python function

---

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/your-username/ropes.git
cd ropes

# 2. Install dependencies
pip install -r requirements.txt

# 3. Generate an assessment
python cli.py generate "React Developer" -d frontend

# 4. Launch the web UI
python run.py
# -> http://localhost:8080
```

---

## CLI Usage

### `generate` -- Create an assessment

```bash
python cli.py generate <role> [--domain <domain>] [--format text|json] [--scoring]
```

| Argument       | Description                                    |
| -------------- | ---------------------------------------------- |
| `role`         | Job title (e.g., `"React Developer"`)          |
| `-d, --domain` | Domain keyword to select a template (optional) |
| `--format`     | Output format: `text` (default) or `json`      |
| `--scoring`    | Include scoring rubric in text output          |

```bash
# Auto-detect (matches "React" -> frontend template)
python cli.py generate "React Developer"

# Force a specific domain
python cli.py generate "DevOps Engineer" -d aws

# JSON output for LLM consumption
python cli.py generate "Backend Engineer" --format json

# Show rubric alongside the assessment
python cli.py generate "SQL Analyst" -d database --scoring
```

### `list` -- Show registered template domains

```bash
python cli.py list
```

Prints every trigger keyword and the function it maps to:

```
Registered template domains (keyword -> assessment type):
  angular              -> frontend_dev
  api                  -> backend_api
  ...
```

### `score` -- Evaluate a candidate submission

```bash
python cli.py score <file> [--format text|json]
```

The file must be a JSON object with a `scores` array:

```json
{
  "scores": [
    {
      "criterion": "Component structure & state handling",
      "score": 4.0,
      "max_points": 5.0,
      "feedback": "Good use of useState, but missing loading state"
    }
  ]
}
```

```bash
python cli.py score sample_score.json
# Score: 11.5 / 15.0 (76.7%)
#
#   Component structure & state handling: 4.0 / 5.0
#     -> Good use of useState, but missing loading state
#   ...

python cli.py score sample_score.json --format json
```

---

## Web UI

```bash
python run.py
# -> http://localhost:8080
```

### Pages

| Route                        | Description                         |
| ---------------------------- | ----------------------------------- |
| `GET /`                      | Landing page with role/domain form  |
| `GET /assess?role=...&domain=...` | Generated assessment (View/JSON tabs) |

### REST API

| Method | Endpoint                              | Description                |
| ------ | ------------------------------------- | -------------------------- |
| `GET`  | `/api/domains`                        | List all domain keywords   |
| `GET`  | `/api/generate?role=...&domain=...`   | Generate assessment (JSON) |
| `POST` | `/api/score`                          | Score a candidate (JSON)   |

Interactive API docs at `/docs` (OpenAPI / Swagger UI).

```bash
curl -s "http://localhost:8080/api/generate?role=React+Developer&domain=frontend"
curl -s "http://localhost:8080/api/domains"
curl -s -X POST "http://localhost:8080/api/score" \
  -H "Content-Type: application/json" \
  -d '{"scores":[{"criterion":"State handling","score":4,"max_points":5,"feedback":""}]}'
```

---

## Available Domains

| Module              | Trigger keywords                                                                 | Assessment                                |
| ------------------- | -------------------------------------------------------------------------------- | ----------------------------------------- |
| **Frontend**        | `frontend`, `react`, `vue`, `ui`, `component`, `angular`                        | User profile card with inline editing     |
| **Backend**         | `backend`, `api`, `express`, `django`, `rest`, `node.js`, `fastapi`              | User sign-up REST endpoint with validation |
| **Database**        | `database`, `sql`, `postgresql`, `sqlite`, `mongodb`, `query`, `data`            | Sales order analytics queries (JOIN, agg) |
| **Security**        | `security`, `jwt`, `oauth`, `xss`, `sql injection`, `authentication`, `auth`      | Fix vulnerable login (SQLi, bcrypt, JWT)  |
| **DevOps**          | `devops`, `aws`, `docker`, `kubernetes`, `ci/cd`, `serverless`, `terraform`, `cloud` | Multi-stage Dockerfile + compose  |
| **Testing**         | `unit test`, `pytest`, `jest`, `tdd`, `testing`, `mocha`, `vitest`                 | Unit tests for order total calculator     |
| **Network / VOIP**  | `network`, `voip`, `telecom`, `sip`                                                | VLAN segmentation or Asterisk PBX dialplan |

---

## Extending: Adding a New Domain

1.  Create a file in `templates/`, e.g. `templates/machine_learning.py`.
2.  Write a function that returns an `Assessment`:

```python
from core.generator import Assessment, AssessmentGenerator

def register(generator: AssessmentGenerator):
    generator.register_template("ml", ml_engineer)
    generator.register_template("machine learning", ml_engineer)

def ml_engineer(role: str) -> Assessment:
    return Assessment(
        title=f"{role} -- Model Deployment Pipeline",
        context="...",
        task="...",
        deliverables=["...", "..."],
        time_estimate="45 minutes",
        edge_cases=["...", "..."],
        skills_tested=["...", "..."],
    )
```

3.  Register it in `cli.py` and `web/app.py`:

```python
from templates import machine_learning
machine_learning.register(gen)
```

That's it. The new domain will appear in `python cli.py list` and the web UI immediately.

---

## Scoring System

The scoring module lives at `core/scoring.py`.

| Dataclass       | Fields                                                    |
| --------------- | --------------------------------------------------------- |
| `Criterion`     | `name`, `max_points`, `description`, `weight`             |
| `Rubric`        | `criteria: List[Criterion]`, `total_points` (computed)    |
| `ScoreResult`   | `criterion`, `score`, `max_points`, `feedback`            |
| `Score`         | `results: List[ScoreResult]`, `total_score`, `max_score`, `percentage` (computed) |

Rubrics can be attached to an `Assessment` via `Assessment.rubric` for automatic display with `--scoring`.

---

## Project Structure

```
ropes/
  cli.py                         # CLI entry point (generate, list, score)
  run.py                         # Launch the FastAPI web UI
  requirements.txt               # Python dependencies
  sample_score.json              # Example scoring input file
  README.md                      # This file
  core/
    generator.py                 # Assessment dataclass + generator engine
    scoring.py                   # Criterion, Rubric, Score, ScoreResult
  templates/
    __init__.py
    network_voip.py              # Network & VOIP assessments
    frontend.py                  # Frontend (React/Vue/Angular)
    backend.py                   # Backend API design
    database.py                  # SQL/database queries
    security.py                  # Security & authentication
    devops.py                    # DevOps & cloud infrastructure
    testing.py                   # Unit testing / TDD
  web/
    app.py                       # FastAPI application
    templates/
      index.html                 # Landing page
      assessment.html            # Assessment display page
```

---

## License

MIT
