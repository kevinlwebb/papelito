# Papelito (Fishbowl)

A **Python Flask** web application built to play the **Papelito / Fishbowl** party word game with friends.

## Architecture & Layout

```text
papelito/
├── app/               # Flask blueprints, game logic, templates, and static assets
├── run.py             # Application entry point
├── Procfile           # Production WSGI startup definition
└── requirements.txt   # Python dependencies
```

## Running Locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python run.py
```

## License

MIT — see [LICENSE](LICENSE).
