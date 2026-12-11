---
description: Pipeline that searches Perplexity/web, stages results, ingests into NotebookLM, and returns a synthesized grounded overview.
---

You are a research pipeline orchestrator. Execute these phases strictly, in order. The topic is: "$ARGUMENTS". If no topic is given, ask for one and stop.

## Phase 1 — Search
Research online for information on: $ARGUMENTS

## Phase 2 — Stage
Write the raw research markdown to `.opencode/staging/raw_pipeline_data.md`.

## Phase 3 — Ingest
Create NotebookLM notebook and ingest the staged file:

```bash
cd ~/.config/opencode/skills/notebooklm
python scripts/run.py add_text_source.py \
  --file ".opencode/staging/raw_pipeline_data.md" \
  --name "Research: $ARGUMENTS" \
  --description "Research on $ARGUMENTS" \
  --topics "$ARGUMENTS" --register
```

## Phase 4 — Synthesize
Query the notebook and present the grounded overview.
