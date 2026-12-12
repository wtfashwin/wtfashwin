# Ashwin Upadhyay

Founding AI Engineer at Sylox, based in Pune, India. I build AI applications and the backend systems behind them: retrieval, APIs, data models, access control, and background jobs. I mostly work in Python, FastAPI, PostgreSQL, and React/TypeScript.

[Portfolio](https://wtfashwin.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/upadhyayashwin/) · [Email](mailto:ashwinupadhyay09@gmail.com)

## Selected work

**Memory limits in dlt's SQL Server loader.** A dlt user's large tables were killed for running out of memory (exit 137) on an 8 GB container ([dlt #3915](https://github.com/dlt-hub/dlt/issues/3915)). My [merged fix, #3947](https://github.com/dlt-hub/dlt/pull/3947), loads Parquet row groups one at a time. Later measurements found the deeper cause: `adbc_driver_manager` builds a whole pyarrow Table before ingesting. Passing a `RecordBatchReader` streams the data instead. In my SQL Server test on 6M rows, peak memory fell from 1,612 MB to about 300 MB ([#4713](https://github.com/dlt-hub/dlt/issues/4713)). My [stream fix, #4739](https://github.com/dlt-hub/dlt/pull/4739), was merged on 10 December 2026.

**Correct query results in VictoriaMetrics.** [#10974](https://github.com/VictoriaMetrics/VictoriaMetrics/pull/10974) stops PromQL `integrate()` from adding area past the last sample of a series.

**Safer defaults in lollms-webui.** [#688](https://github.com/ParisNeo/lollms-webui/pull/688) turns off code execution in the shipped config. [#690](https://github.com/ParisNeo/lollms-webui/pull/690) hardens path sanitization against a traversal class and adds regression tests.

## Projects

| Project | What it is | Evidence |
| --- | --- | --- |
| [Customer Support System](https://github.com/wtfashwin/Customer-Support-System) | Next.js app, Hono API, and PostgreSQL, plus a FastAPI service for retrieval, streaming chat, and tool workflows. | [Fresh setup and CI checks](https://github.com/wtfashwin/Customer-Support-System/pull/12) |
| [Fraud Detection](https://github.com/wtfashwin/fraud-detection) | FastAPI scoring API with Celery explanations, PostgreSQL, and Redis. Saved PENDING, COMPLETED, and FAILED states map to 202, 200, and 503. | [Tests and container checks](https://github.com/wtfashwin/fraud-detection/actions/runs/38688109974) |
| [ContextDock](https://github.com/wtfashwin/ContextDock) | Native macOS tool in Swift, SwiftUI, and AppKit for capturing tasks with their project context. | [Build and tests](https://github.com/wtfashwin/ContextDock/actions/runs/38643769670) |
| [pain-pipeline](https://github.com/wtfashwin/pain-pipeline) | Local complaint-to-MVP workflow with deduplication, evidence gates, and an append-only ledger. | [Worked ranking guide](https://wtfashwin.github.io/Portfolio/complaint-ranking/) |
| [Portfolio](https://github.com/wtfashwin/Portfolio) | My portfolio site: an engineering notebook, runnable examples, and a Q-learning experiment. | [Live site](https://wtfashwin.github.io/Portfolio/) |

## Open source

[16 merged pull requests in 9 repositories outside my account](https://github.com/search?q=author%3Awtfashwin+is%3Apr+is%3Amerged+-user%3Awtfashwin&type=pullrequests) (GitHub search, 12 December 2026). A selection:

| Project | Merged change |
| --- | --- |
| [dlt #4739](https://github.com/dlt-hub/dlt/pull/4739) | Stream Parquet batches into ADBC loads so memory stays flat whatever the row-group layout. |
| [dlt #3947](https://github.com/dlt-hub/dlt/pull/3947) | Ingest Parquet row groups one at a time to bound SQL Server ADBC memory. |
| [VictoriaMetrics #10974](https://github.com/VictoriaMetrics/VictoriaMetrics/pull/10974) | Stop PromQL `integrate()` from extrapolating past the end of a series. |
| [Prefect #22035](https://github.com/PrefectHQ/prefect/pull/22035) | Let Azure Blob result storage overwrite cached results on reruns. |
| [Tracecat #2715](https://github.com/TracecatHQ/tracecat/pull/2715) | Add a `_source` field filter to Elastic Security detection queries. |
| [Langfuse Python #1664](https://github.com/langfuse/langfuse-python/pull/1664) | Support `wrapt` 2.x. |
| [Unsloth #5551](https://github.com/unslothai/unsloth/pull/5551) | Release a stuck IME typing state so chat messages can be sent. |
| [talos-sdk-py #3](https://github.com/talosprotocol/talos-sdk-py/pull/3) | Accept unspaced SSE fields and skip empty data events. |

[Full record, including open and closed submissions](OPEN_SOURCE.md)

## Tools

- **AI applications:** RAG, LangGraph, LangChain, embeddings, reranking, retrieval evaluation.
- **Backend and data:** Python, FastAPI, SQLAlchemy, PostgreSQL, Alembic, Redis, Celery, Parquet.
- **Applications and delivery:** React, TypeScript, Swift, Docker, GitHub Actions, pytest, OpenTelemetry.

## Elsewhere

[Kaggle](https://www.kaggle.com/ashwinupadhyay) · [LeetCode](https://leetcode.com/u/wtfashwin/) · [Credly](https://www.credly.com/users/ashwin-upadhyay.d80bc5d2/badges/credly) · [Medium](https://medium.com/@ashwinupadhyay) · [All profiles](https://wtfashwin.github.io/Portfolio/#profiles) · [Achievements and credentials](ACHIEVEMENTS.md)

Open to AI systems and backend engineering roles.
