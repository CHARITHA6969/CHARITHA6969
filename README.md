# Charitha Pittala

**AI Engineer · LLM Applications & RAG · Evaluation · Data Pipelines**

I'm an AI Engineer at Second Nature. I build Python workflows that turn messy enterprise documents and data into reliable inputs for LLM applications: extraction and classification, RAG pipelines with embeddings and vector databases, and the data-quality checks around them. Before that, I spent two and a half years as a Machine Learning Engineer at Infosys, working on Kafka event pipelines and enterprise data processing.

What interests me most is the work that makes LLM applications trustworthy: answers grounded in sources, citations that can be checked, evaluation you can rerun, and failures you can trace back to a cause.

[Portfolio](https://charitha6969.github.io/charithapittala.github.io/) · [LinkedIn](https://www.linkedin.com/in/charitha-p-2ab35119a) · [Email](mailto:charitha696969@gmail.com)

## Selected projects

| Project | What it does | Status |
|---|---|---|
| [**Neurotrial**](https://github.com/CHARITHA6969/neurotrial) | Source-grounded research assistant: document ingestion, hybrid retrieval (BM25 fused with local embeddings), answers from the Claude API through a server-side gateway, and rejection of citation labels that don't map to a retrieved source. Ships with an [eval harness](https://github.com/CHARITHA6969/neurotrial/blob/main/backend/evals/README.md) gated in CI: it found BM25 missing paraphrased questions, and hybrid retrieval raised their recall from 0.60 to 1.00 | Active prototype |
| [**GradeFlow**](https://github.com/CHARITHA6969/gradeflow) | React + FastAPI assessment workflow with scrypt password hashing, role-based access, Alembic migrations, and deterministic rubric validation ([architecture](https://github.com/CHARITHA6969/gradeflow/blob/main/docs/ARCHITECTURE.md)) | Active prototype |
| [**Retail event correlator**](https://github.com/CHARITHA6969/CHARITHA6969/blob/main/projects/vision-based-retail-shrink-prevention.md) | Side exploration: correlating synthetic camera, RFID, and shelf-sensor events, with a runnable Python prototype and unit tests | Prototype + design notes |

[![Neurotrial CI](https://github.com/CHARITHA6969/neurotrial/actions/workflows/neurotrial-ci.yml/badge.svg)](https://github.com/CHARITHA6969/neurotrial/actions/workflows/neurotrial-ci.yml)
[![GradeFlow CI](https://github.com/CHARITHA6969/gradeflow/actions/workflows/gradeflow-ci.yml/badge.svg)](https://github.com/CHARITHA6969/gradeflow/actions/workflows/gradeflow-ci.yml)
[![Retail correlator tests](https://github.com/CHARITHA6969/CHARITHA6969/actions/workflows/project-tests.yml/badge.svg)](https://github.com/CHARITHA6969/CHARITHA6969/actions/workflows/project-tests.yml)

## What I work with

- **LLM applications:** Claude API integration, RAG, embeddings and vector databases, document extraction and classification, source attribution, RAG evaluation (faithfulness, answer relevancy, context precision and recall).
- **Backend:** Python, FastAPI, SQLAlchemy, PostgreSQL, REST APIs, webhooks, authentication, asynchronous workflows.
- **Data:** SQL, Pandas, dbt, Snowflake, Apache Kafka, ETL/ELT, data validation and root-cause analysis of failed runs.
- **Delivery:** Docker, GitHub Actions, pytest, AWS (S3, Lambda, EC2, API Gateway).

## How I work

Small, testable increments; explicit trade-offs; credentials kept server-side; and documentation that lets another engineer clone a project and run it.

## Get in touch

[Email](mailto:charitha696969@gmail.com) · [LinkedIn](https://www.linkedin.com/in/charitha-p-2ab35119a) · [Portfolio](https://charitha6969.github.io/charithapittala.github.io/)
