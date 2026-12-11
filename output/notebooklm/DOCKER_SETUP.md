# Self-Hosted NotebookLM Pipeline Setup

## Prerequisites
- Docker and Docker Compose installed
- Chrome/Chromium browser with user profile access
- 4GB+ RAM recommended

## Quick Start

```bash
# Clone the pipeline
git clone https://github.com/deepseek-ai/dsh-investigation-pipeline.git
cd dsh-investigation-pipeline

# Copy research data
cp -r /path/to/this/output/notebooklm/* .opencoding/staging/

# Run the pipeline
docker-compose up
```

## Available Scripts

1. **Create New Notebook**
```bash
python scripts/run.py create_notebook.py --name "Venezuela Geoscience" --description "Research on 13 companies" --topics "geoscience,venezuela,seismic"
```

2. **Add Research Sources**
```bash
python scripts/run.py add_text_source.py --file .opencoding/staging/companies_research.md --register
```

3. **Query Notebook**
```bash
python scripts/run.py ask_question.py --question "Summarize the key findings about Geoex MCG"
```

## Manual Upload Alternative

If Docker setup fails, drag-and-drop the HTML file directly into NotebookLM:
`/home/lalo1005/Documents/deepseek-harness/default-workspace/Asesoria_Geofisica/output/notebooklm/companies_study_guide.html`

## Sources for Manual Upload

All 28 source URLs are in: `notebooklm_sources.txt`
Structured metadata: `notebooklm_sources.json`