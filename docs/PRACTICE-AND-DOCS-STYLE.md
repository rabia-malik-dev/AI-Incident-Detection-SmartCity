# Documentation style (public repository)

This repository is a **product and engineering specification**, not personal study material.

## Terminology

| Prefer | Avoid in public docs |
|--------|----------------------|
| **Verification** / **test cases** | Rehearsed Q&A banks, experience-level labels |
| **Stakeholders** / **operators** | Hiring or screening framing |
| **Demonstration** / **walkthrough** | “Canned answers” tone |
| **SRS chapters** | Meta docs about how to pass external assessments |

Write for someone **deploying, extending, or buying a pilot** of the system.

## When using an AI assistant on this repo

Use prompts like:

- “Explain this flow for an **operator demo**.”
- “Add **verification steps** for DB / API / ML.”
- “Document **limitations** for Chapter 9.”

## Public documentation map

| Doc | Purpose |
|-----|---------|
| [WEEK3-TEST-CASES.md](./WEEK3-TEST-CASES.md) | Verify DB, ML, backend integration |
| [API-AND-DB-ROUTES.md](./API-AND-DB-ROUTES.md) | URLs and table mapping |
| [Chapter 8](./Chapter8-ML-Detection-Pipeline.md) | ML pipeline |
| [PILOT-OFFER.md](./PILOT-OFFER.md) | Commercial pilot scope |
| Chapters 1–9 | SRS reference |

## Local-only notes

Extended Q&A or merged PDFs may exist on a developer machine but are listed in `.gitignore` and are **not** part of the public SRS.

## How to practice explaining the stack (short)

1. **30s:** Problem → microservices → Docker → detect + track + rules.  
2. **2min:** Upload path: UI → API → job → ML → SQL → dashboard.  
3. **5min:** Live demo: login, upload, poll job, show violations and snapshot.