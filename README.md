# LLM Eval — Text-to-SQL Benchmarking on IPL (2021–2024)

Evaluation harness for benchmarking LLMs (via **Groq** and **OpenRouter** with **LangChain**) on SQL query generation against an IPL 2021–2024 SQLite database.

## Project Structure

- `main.py` — Main evaluation runner
- `evaluator.py` — Query execution and evaluation scoring logic
- `db.py` & `ipl_2021_2024.db` — SQLite database connection and IPL 2021–2024 dataset
- `schema.sql` & `schema_extractor.py` — Database schema definition and extraction utilities
- `golden_dataset_generator.py` & `make_golden_dataset.py` — Golden test-case generation scripts
- `golden_dataset.csv` & `golden_hard.csv` — Standard and hard evaluation benchmark sets
- `eval_results.csv` — Recorded benchmark outputs
- `model_openrouter_slug.py` — Model slug configuration for OpenRouter

## Setup

```bash
pip install -r requirements.txt
```

Configure your API keys in a `.env` file, then run:

```bash
python main.py
```
