# OttenTrips — Data Engineering Case Study

**OttenTrips** is a hospitality SaaS concept: a data and revenue layer that lets
independent hotels re-engage their own past guests, welcome guests who arrive through
online travel agencies (OTAs) into an ongoing relationship, and route them into a local
experience marketplace — instead of losing that relationship to a third-party booking
platform after a single stay.

This repository is a **generalized architecture write-up**, published for portfolio
purposes. It documents the design of a real system I've been building, with all business
terms, customer data, and proprietary specifics replaced by illustrative examples. It is
**not the production codebase** and contains **no real customer or partner data**.

The most interesting engineering problem in this project turned out to be a data one:
building a reliable guest-data pipeline with **no API access to any hotel's property
management system (PMS) or to any OTA** — only inconsistent CSV/Excel exports and
forwarded confirmation emails. The docs below focus on how that pipeline is built.

## Why this is a data problem, not just an integration problem

A hotel's guest history typically lives in a PMS export whose column names, language,
and file structure vary by vendor, by version, and sometimes by which report the hotel's
front-desk software happens to generate. There is no OTA API for reading a *specific*
guest's contact details either — what's available is a stream of confirmation and
cancellation emails per booking. None of this data can be trusted as clean, complete, or
even internally consistent — the pipeline has to assume it isn't, and be built
accordingly.

## What's in this repo

| Doc | Covers |
|---|---|
| [`data-pipeline.md`](docs/data-pipeline.md) | End-to-end shape: sources → bronze → silver → gold |
| [`schema-resolution.md`](docs/schema-resolution.md) | Mapping unknown, heterogeneous column schemas onto a canonical model |
| [`identity-resolution.md`](docs/identity-resolution.md) | Deduplicating the same guest across visits and sources |
| [`data-quality.md`](docs/data-quality.md) | Validation, consent gating, and treating bad data as a first-class outcome |
| [`pipeline-observability.md`](docs/pipeline-observability.md) | Catching silent pipeline failures on a lean budget |
| [`product-context.md`](docs/product-context.md) | The business context the pipeline serves, kept brief |
| [`decisions/`](docs/decisions/) | Short ADRs for the trade-offs that mattered most |

## Stack

Python (FastAPI, SQLAlchemy) for ingestion services · PostgreSQL · dbt for
transformation and testing · Next.js/React and React Native for the product surfaces
this pipeline feeds · Stripe Connect for the payment split it informs.

---

*This is a portfolio artifact, not a working product. Numbers throughout are
illustrative.*
