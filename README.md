# Text Summariser — NLP Pipeline

A modular Python project for building a text summarization workflow. The checked-in entry point currently orchestrates data ingestion and validation.

## What indicates success?

Follow `main.py` into `src/textSummarizer/components/`. Inspect `config/config.yaml` for the archive source and `artifacts/data_validation/status.txt` for the split check. Confirm train, test and validation directories individually. Directory presence says nothing about empty records, cross-split duplicates or summary quality. Inspect archive contents before extraction.

## Architecture

```mermaid
flowchart TD
 A[config/config.yaml] --> B[Data ingestion pipeline]
 C[Configured ZIP source] --> B
 B --> D[artifacts/data_ingestion]
 D --> E[Data validation pipeline]
 E --> F[Check train test validation folders]
 F --> G[Validation status file]
 B --> H[Logging and exceptions]
 E --> H
```

## Implementation status

| Component | Evidence |
| --- | --- |
| Data ingestion | Imported and invoked by main.py |
| Validation | Imported and invoked by main.py |
| Configuration | config/config.yaml defines source and artifact paths |
| Model training and evaluation | Not established by the inspected entry point |
| Application | app.py is empty in the inspected revision |

## Repository map

- main.py: orchestrates ingestion and validation with exception logging.
- config/config.yaml: artifact paths, dataset source and required splits.
- src/textSummarizer: Python package.
- research: exploratory work.
- requirements.txt and setup.py: dependency and package metadata.
- Dockerfile and .github: deployment-related files, not validated here.

## Getting started

```bash
git clone https://github.com/Lokeshkanna7/Text-Summariser-Project.git
cd Text-Summariser-Project
pip install -r requirements.txt
pip install -e .
python main.py
```

Use an isolated Python environment. The configured download requires network access. Review the upstream dataset terms before downloading or redistributing it.

## Limitations and next steps
The current orchestration does not establish an end-to-end inference service or measured ROUGE results. Complete and verify transformation, model training, evaluation and inference stages; pin dependencies and test the dataset source. Setup and model training were not executed during this review.

[Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7) · [LinkedIn](https://www.linkedin.com/in/lokeshkannarajaram/) · [Portfolio](https://lokeshkanna7.github.io/Lokesh-kanna-rajaram/)
