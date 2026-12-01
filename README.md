<div align="center">

# TMX Athletics

### Athlete Performance & Training Management Platform

**Commercial software engineering case study**

[![Explore the live demo](https://img.shields.io/badge/EXPLORE_LIVE_DEMO-READ_ONLY-176B52?style=for-the-badge)](https://faketmx.up.railway.app/)

**[Live interactive demo](https://faketmx.up.railway.app/)** · [Engineering overview](#engineering-overview) · [Data integrity](#data-integrity-and-analysis)

Python · Flask · SQLite · JavaScript · HTML/CSS · Railway

</div>

> **Public portfolio demonstration:** The demo uses fictional athlete and testing records and displays a read-only notice. No sign-in is required to browse. The commercial application source code and real client data remain private. The demo may take a moment to load after inactivity.

## Overview

TMX Athletics is a paid client software development project focused on athlete testing, performance analysis and training workflows. As an independent developer, I translate requirements and client feedback into a structured web application that supports the management of athlete records, longitudinal testing and performance reporting.

| Project | Details |
| --- | --- |
| Engagement | Paid independent software development |
| Domain | Sports performance and training management |
| Role | Full-stack development, data engineering, testing and deployment support |
| Technology | Python, Flask, SQLite, HTML, CSS and JavaScript |
| Hosting | Railway |
| Public access | Separate fictional-data demonstration; proprietary source remains private |

## Explore the application

The live portfolio demo provides a way to inspect the application rather than simply read about it. Its public notice identifies the records as synthetic and states that saving, editing, imports, exports and account administration are disabled.

| Workspace | What to explore |
| --- | --- |
| **Athlete management** | Athlete profiles, searchable directories and reusable profile categories |
| **Testing workflows** | Exercise and test libraries, defined metrics, units and recording setup |
| **Performance analysis** | Historical results, paired measurements and performance comparisons |
| **Training management** | Training programs, scheduling and workout history |
| **Reporting** | Athlete progress and performance reporting |
| **Data quality** | Consistency of measurement identity, historical records and validation |

These are application capabilities; individual views may depend on the available synthetic records and public-demo restrictions.

[Open the fictional-data demonstration →](https://faketmx.up.railway.app/)

## The engineering challenge

Repeated testing introduces challenges that go beyond storing numbers in a database: preserving athlete identity across sessions, comparing compatible measurements, maintaining consistent units, and keeping historical results meaningful when test definitions evolve.

The project translates these requirements into structured software workflows, helping centralize testing records, analysis and reporting.

## Engineering overview

The following is a conceptual representation, not the production database schema or deployment configuration.

```mermaid
flowchart LR
    A["Athlete & testing records"] --> B["Web application"]
    B --> C["Validation & organization"]
    C --> D["Structured storage"]
    D --> E["Performance analysis"]
    D --> F["Training workflows"]
    E --> G["Dashboards & reporting"]
    F --> G
```

The application combines a Python/Flask backend, relational storage in SQLite and a browser-based interface. Development involves evolving data models, application logic and user interfaces together while maintaining consistency across testing and analysis workflows.

## Data integrity and analysis

A central challenge in a longitudinal testing system is ensuring that calculations refer to the correct records. Valid individual values can produce misleading comparisons when associated with different athletes, sessions, units or measurement contexts.

My work includes organizing testing data, investigating inconsistencies, implementing validation checks and improving the reliability of historical and paired comparisons.

### Illustrative example — session-aware measurements

The following values are invented solely to explain the engineering problem.

| Athlete | Session | Left measurement | Right measurement |
| --- | --- | ---: | ---: |
| Demo A | Session 01 | 40 | 42 |
| Demo A | Session 02 | 44 | 45 |
| Demo B | Session 01 | 36 | 38 |

A paired comparison for Demo A in Session 02 should use **44 and 45**, not measurements drawn from different sessions. Preserving the identity and context of a record is essential for meaningful downstream analysis.

## Responsibilities

| Area | Contribution |
| --- | --- |
| Product development | Translate client requirements and feedback into application features |
| Backend | Implement application behavior and data-processing functionality |
| Data engineering | Organize records, validate inputs and investigate inconsistencies |
| Frontend | Build browser interfaces for athlete testing, analysis and training |
| Quality assurance | Debug defects, perform browser checks and regression testing |
| Delivery | Support deployments, maintenance and iterative improvements |

## Portfolio scope and data protection

The public repository is a documentation showcase, not an open-source release or an installation package.

- Production source code, real athlete records, credentials, private configuration, proprietary algorithms and internal business rules are excluded.
- The linked demonstration is separate from the client-preview service and presents a fictional-data, read-only notice.
- No production screenshots, quantified business impact claims or formal security certifications are included.

---

<div align="center">

**Lucas Matheson** — Independent Software Developer

[GitHub](https://github.com/mathesonlj16-eng) · [LinkedIn](https://www.linkedin.com/in/lucas-matheson-251521349/)

</div>
