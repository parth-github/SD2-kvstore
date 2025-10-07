# KVStore-Demo (Dynamo-style key-value store)

**What this repo is**  
A demo implementation of a distributed key-value store illustrating key Dynamo-style concepts:
- Consistent hashing with virtual nodes
- Replication (configurable `N`)
- Quorum reads/writes (`R`, `W`, `N`)
- Vector-clock based versioning and conflict detection
- Simple background re-replication simulation
- HTTP API (FastAPI) for manual demo

This is intentionally a single-process demo that models multiple logical nodes for easy local demonstration and interview walkthroughs.

---

## Architecture (short)
- `main.py` — FastAPI HTTP endpoints for `PUT /key`, `GET /key`, `DELETE /key`, `PUT /config` etc.
- `kvstore.py` — core node logic, replication, read/write paths, re-replication logic.
- `consistent_hash.py` — consistent hashing ring with virtual nodes.
- `vector_clock.py` — simple vector clock implementation for versioning.
- `tests/` — unit tests for key flows.

---

## Quickstart (local)

Requirements: Python 3.10+, pip

```bash
git clone <your-repo-url>
cd kvstore-demo
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# run app
uvicorn app.main:app --reload --port 8000
