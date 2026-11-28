# AutoReq

A Turkish-language requirements engineering tool that turns stakeholder text into structured requirements, review findings and exportable engineering artifacts.

**Status:** Research and coursework project · **Stack:** Python · Stanza · Streamlit · Pydantic · LLM provider adapters

[Evaluation report](./reports/evaluation_report.md) · [Test workflow](./.github/workflows/test.yml)

## What it does

- Classifies functional and non-functional requirements, extracts actors and objects, and identifies priority signals using Turkish NLP and rules.
- Uses configured LLM providers to flag conflicts and gaps and suggest more measurable wording.
- Exports a software requirements specification PDF, user stories in DOCX, Gherkin scenarios, an XLSX backlog and JSON results.

## Getting started

Create and activate a Python virtual environment. The GitHub Actions workflow uses Python 3.11. From the repository root:

```sh
python -m pip install -r requirements.txt
python -c "import stanza; stanza.download('tr')"
python -m streamlit run app.py
```

For LLM-powered analysis, copy [`.env.example`](./.env.example) to `.env` and configure your provider credentials locally. Use the built-in demo input to inspect the analysis, review findings and export results.

## Project structure

- [`core/`](./core/) implements preprocessing, classification and orchestration.
- [`modules/`](./modules/) implements conflict and gap analysis, improvement and provider access.
- [`outputs/`](./outputs/) contains document and report generators.
- [`ui/`](./ui/) and [`app.py`](./app.py) provide the Streamlit interface.

## Validation

The repository's [evaluation report](./reports/evaluation_report.md) records these dataset-specific results:

| Task | Dataset | Result |
| --- | --- | --- |
| Functional/non-functional classification | Held-out, 113 sentences | 87.6% accuracy (99/113) |
| Actor extraction | Held-out, 113 sentences | 50.0% F1 in the detailed analysis |
| Conflict detection | 50 conflict pairs | 96.1% F1 · 94.2% precision · 98.0% recall |

Run `python -m pytest tests/` for the automated suite.

## Scope and limitations

Review generated requirements and documents before relying on them. The report documents lower actor extraction performance on unseen terminology. Text masking and the [SRS checklist](./docs/ISO_29148_compliance_checklist.md) support review of privacy and document structure.

## Documentation

- [Annotation guidelines](./docs/annotation_guidelines.md)
- [Evaluation report](./reports/evaluation_report.md)
- [Performance profiling](./docs/performance_report.md)
- [SRS checklist](./docs/ISO_29148_compliance_checklist.md)

## License

[GNU GPL v3](./LICENSE).
