# TMX Athletics — Software Engineering Case Study

**Custom athlete testing and performance analytics web application**

Paid client engagement · Independent software developer · 2026–present

This repository is a public portfolio case study of my work developing a custom web application for TMX Athletics. The application addresses the practical challenge of managing athlete testing records, analyzing performance over time, and moving spreadsheet-based workflows into a structured software system.

> **Portfolio showcase only.** The production application, proprietary source code, athlete records and client-specific implementation details are not distributed here. The diagrams and sample records below are illustrative, not extracts from the live system.

## Project at a glance

| | |
| --- | --- |
| Engagement | Paid independent software development |
| Domain | Sports performance and athlete testing |
| My role | Independent developer — requirements, implementation, data handling, testing and deployment support |
| Core technologies | Python, Flask, SQLite, HTML, CSS, JavaScript |
| Development and deployment | Git, GitHub, Railway |
| Public repository | Documentation and illustrative examples only |

## The problem

Athlete testing involves repeated measurements, multiple testing sessions and comparisons across time. Spreadsheet-based workflows can make it difficult to consistently associate measurements with the correct athlete and session, maintain historical records and produce reliable performance comparisons.

The project focused on centralizing these workflows in a custom web application that supports structured data entry, analysis and reporting.

## Product capabilities

- Structured athlete profiles and testing records
- Testing-session and historical performance tracking
- Performance dashboards and reporting
- Current-versus-previous performance comparisons
- Left-versus-right measurement comparisons
- Data validation and integrity checks

## Engineering overview

The following diagram presents a simplified conceptual workflow. It is not a production infrastructure diagram or database schema.

```mermaid
flowchart LR
    A["Athlete testing records"] --> B["Web application"]
    B --> C["Validation and organization"]
    C --> D["Structured data storage"]
    D --> E["Performance analysis"]
    E --> F["Dashboards and reporting"]
    F --> G["Review and feedback"]
```

The engineering work combines a Python/Flask backend, relational data storage in SQLite, and a browser-based interface built with HTML, CSS and JavaScript. Development involves translating client requirements into application features, debugging data and interface behavior, and maintaining the application through testing and deployment support.

## Data engineering and integrity

A central challenge in a longitudinal testing application is ensuring that comparisons are based on the correct records. Values can be individually valid but still produce misleading results if they are associated with different sessions or measurement contexts.

My work included organizing testing records, resolving data inconsistencies, implementing validation checks and improving the reliability of historical and paired comparisons.

### Example: matching measurements to their testing session

The following fictional data illustrates why record identity matters. These are invented values and identifiers, not client or athlete data.

| Athlete | Session | Left measurement | Right measurement |
| --- | --- | ---: | ---: |
| Demo A | Session 01 | 40 | 42 |
| Demo A | Session 02 | 44 | 45 |
| Demo B | Session 01 | 36 | 38 |

A valid paired comparison for Demo A in Session 02 uses the values **44 and 45**, rather than mixing a measurement from Session 01 with a measurement from Session 02.

This is an example of the kind of data-integrity problem that requires attention to record identity and regression testing, beyond simply presenting numbers in a dashboard.

## Software development and delivery

My responsibilities span the software development lifecycle:

| Area | Work |
| --- | --- |
| Requirements | Translate direct client feedback and domain workflows into software features |
| Backend | Develop application behavior and data-processing functionality |
| Data | Organize structured records, validate inputs and investigate inconsistencies |
| Frontend | Build browser-based interfaces for testing, analysis and reporting |
| Quality | Debug defects, perform browser checks and regression testing |
| Deployment | Support application deployments and ongoing maintenance |

The project demonstrates the practical difference between building a standalone technical prototype and maintaining software around an external client's requirements.

## What this project demonstrates

- Full-stack web application development
- Relational data modeling and data quality
- Applied analytics and historical comparisons
- Debugging and regression testing
- Direct client communication and iterative software development
- Responsible handling of sensitive application data

## Public disclosure boundary

This case study deliberately excludes the production codebase, database contents, athlete identities and measurements, credentials, deployment configuration, internal business rules and proprietary algorithms. No production screenshots or client branding assets are included.

No claims about quantified business impact, production usage levels or formal security certifications are made here. The public repository is not an installation package, a live client demo, or an open-source release of the application.

---

**Developer:** [Lucas Matheson](https://github.com/mathesonlj16-eng) · [LinkedIn](https://www.linkedin.com/in/lucas-matheson-251521349/)

*Independent commercial software development portfolio.*
