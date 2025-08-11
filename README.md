# Canvas Gradebook Dashboard — Refined UX (Light Theme)

This version includes:
- Safer multiselect defaults (avoid StreamlitAPIException)
- Filter reset when a new CSV is uploaded
- Light theme via `.streamlit/config.toml`
- Persistent filters, category filters, zoomable charts
- Weights & Scenarios tab for what‑if analysis

## Run
```bash
pip install -r requirements.txt
streamlit run app.py
```