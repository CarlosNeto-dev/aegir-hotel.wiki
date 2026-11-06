# Aegir Hotel

**Aegir** is a fictional luxury beachfront hotel on the coast of Bahia, Brazil, shaped like a U that opens toward the sea. The website tells the hotel's story section by section, and every photo opens the place in 3D.

The project is a team assignment for the Systems Analysis and Design course at **UNIESP**. The platform lets guests browse accommodations, book and pay via PIX on their own, and gives the receptionist tools to manage bookings, check-in and check-out. An AI agent serves the customer through chat, cites the sources it used, and can hand the conversation over to a receptionist.

[Versão em português](../../../tarefas/00-main/Home)

## The hotel

- 8-story building, with terraced wings that step down to the beach.
- 54 × 32 m courtyard with an infinity pool.
- Suites overlooking the sea, the dunes and the terrace.
- Garden spa, beach restaurant, lobby and a pergola lookout.
- 14 3D scenes: rooms, ground floor plan, a 1:100 scale model and the façade.

## Technologies

| Layer | Technologies |
|---|---|
| Front-end | Next.js, React, TypeScript, Sass (SCSS Modules), GSAP, React Three Fiber and Three.js |
| 3D modeling | Blender |
| Back-end | Python 3.15, FastAPI and Pydantic |
| Database | PostgreSQL 18, SQLAlchemy 2, Psycopg 3 and Alembic |
| Authentication | JWT in HttpOnly cookies |
| Quality | Vitest on the front-end; pytest, Testcontainers, Ruff and basedpyright on the back-end |
| Infrastructure | Docker, Docker Compose, GitHub Actions and GitHub Projects |

## Project status

| Area | Status |
|---|---|
| Requirements | Done |
| Use cases (actors and descriptions) | Done |
| Diagrams (use case, class and activity) | Under review |
| Conceptual model | In progress |
| Logical model | In progress |
| Front-end and 3D | In development |
| Back-end | In development |

## Where to start

1. [Functional Requirements](../01-requirements/EN-01-Functional-Requirements): what the system does.
2. [Non-Functional Requirements](../01-requirements/EN-02-Non-Functional-Requirements): how it must behave (performance, security, availability, LGPD).
3. Diagrams: [use case](../02-diagrams/EN-03-Use-Case-Diagram), [class](../02-diagrams/EN-04-Class-Diagram) and [activity](../02-diagrams/EN-05-Activity-Diagram).
4. [Conceptual model](../03-model/EN-06-Conceptual-Model) and [logical model](../03-model/EN-07-Logical-Model).

## How to read the requirements

Every requirement has a fixed ID:

- **RF-001**: functional requirement.
- **RNF-001**: non-functional requirement.
- **C-001**: use case, which points to the requirements it fulfills.

The IDs keep their Portuguese prefixes (RF, RNF) so they match the issues and the code.

Priority has three levels, **from highest to lowest**:

| Level | Meaning |
|---|---|
| Important | Fundamental. The system cannot go to production without it, and no workaround is accepted |
| Desirable | Part of the scope, but does not block production. It can be done later or worked around for a while |
| Essential | The lowest priority. The system meets its goal without it, and it is left for the future, if possible |

The level names are a team decision. In this project, "Essential" is the **lowest** level, not the highest.

## How the documentation connects to the work

Each requirement becomes an issue with the same ID in its title, and the GitHub Projects board shows its progress (Triage, Todo, In progress, In review and Done). When the Pull Request that resolves the issue is merged, the card moves to Done automatically. This way you can go from a requirement to the task that implements it, and back.

The full workflow for branches, issues, pull requests and releases is in the [contributing guide](https://github.com/CarlosNeto-dev/aegir-hotel/blob/HEAD/.github/CONTRIBUTING.md).

## Team

| Person | Role |
|---|---|
| Carlos Neto | Project lead, front-end and 3D |
| João Pedro Brunet | Back-end |
| Vinícius Gonçalves | Back-end |
| Ian Fontanive | Back-end |
| Jacques Nethow | Back-end |

## Links

- [Aegir Hotel repository](https://github.com/CarlosNeto-dev/aegir-hotel)