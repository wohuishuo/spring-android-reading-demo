<div align="center">

<p><a href="README.md">简体中文</a> · <b>English</b></p>

# Spring + Android Reading Platform (Teaching Demo Archive)

**Archived full-stack multi-service learning project combining an Android Jetpack Compose reader, Spring Boot microservices, RabbitMQ event streaming, RAG-based reading Q&A, PRDs, ADRs, and a VitePress engineering handbook.**

[![Status](https://img.shields.io/badge/Status-Archived_Teaching_Demo-64748b?style=for-the-badge)](https://github.com/wohuishuo/spring-android-reading-demo)
[![Last Commit](https://img.shields.io/github/last-commit/wohuishuo/spring-android-reading-demo?style=for-the-badge&color=fed766)](https://github.com/wohuishuo/spring-android-reading-demo/commits/main)

</div>

> **Archive Notice**: On 2026-11-28, five earlier (June 2026) standalone teaching/practice repositories were consolidated into this single archive for reference. Active feature development is closed.

## Consolidated Repository Layout

| Directory | Role | Original Last Commit |
| --- | --- | --- |
| [`/`](.) | Root PRDs, ADRs, Gherkin features, and local orchestration scripts | — |
| [`services/br-library-service/`](services/br-library-service/) | Public-domain book catalog & chapter/paragraph REST API (Spring Boot) | `72ab50e` |
| [`services/br-event-stats/`](services/br-event-stats/) | RabbitMQ event consumer & reading-progress analytics service | `b89de36` |
| [`services/br-ai-service/`](services/br-ai-service/) | Passage-grounded book summary & RAG Q&A service (DeepSeek) | `8a452cf` |
| [`clients/br-reader-app/`](clients/br-reader-app/) | Android Jetpack Compose bookshelf, reader, highlights & AI Q&A client | `f98fed2` |

> Identity and JWT authentication for this teaching platform were provided by the companion repository [user-center-team-project](https://github.com/wohuishuo/user-center-team-project).

## Architecture Overview

```text
                    Login (JWT)      ┌───────────────────────┐  UserLogin event
        ┌──────────────────────────▶ │  User Center Service  │ ─────────────┐
        │                            └───────────────────────┘              ▼
 ┌─────────────┐   Books/Chapters    ┌───────────────────────┐       ┌──────────────┐
 │ Android App │ ──────────────────▶ │  Library Service      │       │   RabbitMQ   │
 │  (Compose)  │                     └───────────────────────┘       └──────┬───────┘
 │             │   AI Summary/Q&A    ┌───────────────────────┐              │ Fanout
 └─────────────┘ ──────────────────▶ │  AI RAG Service       │       ┌──────▼───────┐
        │          Progress (HTTP)   └───────────────────────┘       │ Event Stats  │
        └──────────────────────────────────────────────────────────▶ └──────────────┘
```

## Documentation & Local Preview

- **Specifications** ([`docs/product/index.md`](docs/product/index.md)): 18 PRDs, 11 ADRs, Gherkin feature specs, UI rules, and verification harness notes.
- **Local VitePress Book Preview**:
  ```powershell
  npm install
  npm run docs:dev
  ```
- **Local Multi-Service Scripts** (for reference): `start-platform.ps1` and `test-platform.ps1`.
