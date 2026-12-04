# Exercise 10 — LangGraph Multi-Agent Systems + OpenRouter

Local Jupyter Notebook implementation of the **Autonomous Marketing Campaign Squad** exercise.

## Implemented

- Campaign Manager (AI supervisor)
- Trend Analyst
- Copywriter
- QA Editor
- autonomous QA/revision loop
- maximum revision limit
- LangGraph human-in-the-loop interrupt
- explicit Go / No-Go decision
- human feedback → Copywriter rewrite path
- OpenRouter model access
- `.env` secret loading with `python-dotenv`
- deterministic offline demo mode
- audit log and graph-state inspection

## Setup

Create and activate a local virtual environment, then run:

```powershell
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env`:

```dotenv
OPENROUTER_API_KEY=your_openrouter_key_here
OPENROUTER_MODEL=openai/gpt-5-mini
RUN_LIVE_API=true
MAX_REVISIONS=2
MAX_HUMAN_REJECTIONS=2
```

Open:

`Exercise_10_LangGraph_Multi_Agent_OpenRouter.ipynb`

and execute the cells in order.

## Safe human approval

The notebook intentionally does **not** auto-approve the final campaign.

At the human-review step, either set:

```python
HUMAN_DECISION = "go"
```

or:

```python
HUMAN_DECISION = "no-go"
HUMAN_FEEDBACK = "Your manual feedback here"
```

and run the resume cell again.

## Offline mode

With:

```dotenv
RUN_LIVE_API=false
```

the notebook uses deterministic local mock agent responses. This lets you inspect the complete graph and QA loop without API cost.

## Live mode

With:

```dotenv
RUN_LIVE_API=true
```

the Campaign Manager, Trend Analyst, Copywriter, and QA Editor use the configured OpenRouter model.

The Trend Analyst is intentionally instructed to **simulate research** and not claim live web browsing, matching the exercise wording.

## Notes

`InMemorySaver` is used because this is a local educational notebook. For production, use a durable checkpoint backend such as SQLite/PostgreSQL.
