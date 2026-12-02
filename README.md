# The Inn and the Consulate

*[Version française](https://github.com/samy623/Auberge-Consulat-Showcase)*

Course project for GLO-4002, Software quality and metrics (Université Laval, fall 2026), built by a team of 9.

> The source code belongs to the course and stays private. This repository presents the architecture, the team's practices and my contribution.

## The system

Two Java servers that model an inn between dimensions:

- **The Inn** manages the pantry, rooms and stays, evening meals, staff and the night shift. At the end of each night, it seals its log and sends it to the Consulate.
- **The Consulate** receives the night logs, holds hearings and boards travellers back to their dimension, lane by lane.

The two services only talk through `POST /night-logs`. A React front end consumes both APIs.

```mermaid
flowchart LR
  W[React front end] --> I
  W --> C
  subgraph I[Inn, port 9091]
    IR[Jersey REST] --> IA[Application] --> ID[Domain]
    IA --> II[Infrastructure: in-memory or SQLite]
  end
  subgraph C[Consulate, port 9092]
    CR[Jersey REST] --> CA[Application] --> CD[Domain]
    CA --> CI[Infrastructure: in-memory or SQLite]
  end
  II -- POST /night-logs --> CR
```

## Hexagonal architecture

Each module follows the same layers:

- `domain`: aggregates, value objects and business rules, with no technical dependency.
- `application`: services that load, delegate to the domain and save.
- `infrastructure`: in-memory or SQLite repositories, and night-log transmission.
- `interfaces/rest`: Jersey resources, DTOs, assemblers and exception handling.

Persistence is chosen at startup (`-Dpersistence=memory` or `sqlite`), and the three services start together with Docker Compose.

## Team practices

- Test-driven development with JUnit and Mockito; each test checks a single behaviour.
- Formatting (Spotless, google-java-format) and Checkstyle enforced on every build: the build fails on the slightest deviation.
- Work through merge requests, each one reviewed by at least one teammate.
- Code written in French, in the language of the domain.

## My contribution

- Created the **Consulate** service: configuration, domain services, first stories.
- **Private-room booking** end to end: domain rules (a fully free room, quadrupled rate), SQLite persistence, `privateRoom` field on `POST /stays` and a checkbox in the React form.
- **Consulate fixes** after the grader's review: `Montant` (amount) and `Audience` (hearing) value objects instead of primitive types, dependency inversion for the orchestrator, 400 responses instead of 500 for invalid input.
- **Persistence refactoring**: aggregates are rebuilt through their constructor and describe themselves to the repository, with no persistence-only state.

## Technologies

Java 25, Maven, Jersey (JAX-RS), SQLite, JUnit, Mockito, JaCoCo, Checkstyle, Spotless, React, Docker Compose, GitLab.

---

Samy Mouchrek · [Portfolio](https://samy623.github.io) · [LinkedIn](https://www.linkedin.com/in/samymouchrek/)
