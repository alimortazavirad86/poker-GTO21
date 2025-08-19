
# Poker GTO Helper — Unified (Single-file)

This app wires **embedded preflop ranges** (169×6 heuristic) into the larger
poker table UI with Plotly table, blinds, auto-call allocation, and a step-by-step
street flow. Postflop uses a GTO-inspired model.

## Run locally
```bash
pip3 install -r requirements.txt
streamlit run streamlit_app.py
```

## Deploy to Streamlit Cloud
- Create a new GitHub repo with `streamlit_app.py` and `requirements.txt`.
- In Streamlit Cloud, point to `streamlit_app.py` as the entry file.
