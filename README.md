# AI4OnP

AI4OnP is a multi-agent backend prototype for an employee digital twin experience.

The current service layout is:

- `services/orchestration_service`: front-door service that routes requests
- `services/leave_service`: leave specialist
- `services/talent_service`: talent development specialist
- `services/knowledge_service`: O&P knowledge specialist

The shared backend runtime lives in:

- `shared/engine.py`: Claude tool-use loop
- `shared/service_factory.py`: reusable Flask app factory
- `shared/http_client.py`: lightweight HTTP client for simulator and service calls

Agent implementations live in:

- `agents/orchestration`
- `agents/leave`
- `agents/talent`
- `agents/knowledge`

## Architecture

```text
User / UI
  -> Orchestration Service (:5050)
     -> Leave Service (:5051)
     -> Talent Service (:5052)
     -> Knowledge Service (:5053)
```

The orchestration agent receives the incoming request and delegates to the correct specialist service over HTTP.

## Requirements

- Python 3.10+
- dependencies installed for Flask, python-dotenv, and anthropic
- a `.env` file in the project root

Important environment variables:

- `ANTHROPIC_API_KEY`
- `CLAUDE_MODEL` (optional)
- `LEAVE_AGENT_URL` (optional, defaults to `http://localhost:5051`)
- `TALENT_AGENT_URL` (optional, defaults to `http://localhost:5052`)
- `KNOWLEDGE_AGENT_URL` (optional, defaults to `http://localhost:5053`)
- `SF_API_URL` (optional, point this to the SuccessFactors simulator or a real SF API)
- `TALENT_API_URL` (optional, point this to the local talent simulator or a real talent API)
- `KNOWLEDGE_API_URL` (optional, point this to the knowledge simulator)
- `TALENT_SIMULATOR_PORT` (optional, defaults to `5152`)

## Run All Services

Start all three services in one command:

```bash
./run_all_services.sh
```

This starts:

- external SuccessFactors simulator at `SF_API_URL` must already be running
- external Knowledge simulator at `KNOWLEDGE_API_URL` must already be running
- local talent simulator on `http://localhost:5152`
- orchestration service on `http://localhost:5050`
- leave service on `http://localhost:5051`
- talent service on `http://localhost:5052`
- knowledge service on `http://localhost:5053`

Press `Ctrl+C` to stop them. The script traps shutdown and stops all child processes.

## Run Services Individually

```bash
python3 services/leave_service/app.py
python3 services/talent_service/app.py
python3 services/knowledge_service/app.py
python3 services/orchestration_service/app.py
```

## Health Checks

Each service exposes:

- `GET /`
- `GET /health`

Examples:

```bash
curl http://localhost:5050/health
curl http://localhost:5051/health
curl http://localhost:5052/health
curl http://localhost:5053/health
```

## Example Requests

Route through orchestration:

```bash
curl -X POST http://localhost:5050/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"I want to apply annual leave next Monday and Tuesday","history":[]}'
```

Call leave directly:

```bash
curl -X POST http://localhost:5051/chat/leave \
  -H "Content-Type: application/json" \
  -d '{"message":"How many annual leave days do I have left?","history":[]}'
```

Call talent directly:

```bash
curl -X POST http://localhost:5052/chat/talent \
  -H "Content-Type: application/json" \
  -d '{"message":"Recommend courses for leadership development","history":[]}'
```

Call knowledge directly:

```bash
curl -X POST http://localhost:5053/chat/knowledge \
  -H "Content-Type: application/json" \
  -d '{"message":"What is the annual leave carry-over policy?","history":[]}'
```

## Project Layout

```text
AI4OnP/
├── agents/
├── shared/
├── services/
├── simulators/
├── frontend/
├── tests/
├── scripts/
├── skills/
└── run_all_services.sh
```

## Notes

- `tests/knowledge_eval.py` is the current regression harness for the knowledge retrieval path.
- `run_all_services.sh` expects external SF and Knowledge simulators to already be reachable.
- `simulators/talent_simulator.py` is the local simulator managed by this repo.
