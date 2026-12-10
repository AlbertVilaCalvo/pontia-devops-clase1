# Pontia DevOps Clase 1

Code copied from https://github.com/joseagcv/pontia-devops-tutorial/tree/main/codigo.

## Setup Instructions

From the repository root:

```shell
python3 -m venv .venv
source .venv/bin/activate
python -m pip install fastapi uvicorn sqlalchemy
python -m uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000/docs.

In a new terminal, activate the environment again with `source .venv/bin/activate` before running Uvicorn.
