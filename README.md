# John Desjardins

**Full-Stack Software Engineer** focused on building secure, maintainable, production-minded software across application development and interactive systems.

My primary experience is in TypeScript application development with React, Vue, Node.js, NestJS, and Express, alongside cross-ecosystem work in Python/FastAPI and Java/Spring. I also explore game development through Godot, with an emphasis on gameplay architecture, real-time systems, and interactive design.

---

## Applications

Application development projects focused on software architecture, maintainability, security, testing, and production readiness.

### QuickReference

**QuickReference** is a family of cross-framework reference projects exploring how consistent software-engineering principles translate across different frontend and backend technologies.

Rather than making every implementation identical, each project applies the conventions and strengths of its ecosystem while preserving the underlying engineering goals.

The family currently includes:

- **QuickAPI** — backend APIs and application services.
- **QuickFE** — frontend applications and reusable UI/application architecture.

Across the family, the projects focus on:

- Clear application and architectural boundaries.
- Explicit ownership of state and behavior.
- Validated, typed contracts where appropriate.
- Deliberate persistence and data lifecycle management.
- Security, robustness, and runtime safeguards.
- Structured logging, diagnostics, health, and observability.
- Meaningful automated testing at the appropriate layers.
- CI-enforced quality gates.
- Reproducible builds and deployment artifacts.
- Documentation of architecture, behavior, and engineering decisions.

The goal is to demonstrate how strong engineering principles can be applied across different technologies without forcing identical implementations.

### Start Here

#### [QuickAPI-NestJS](https://github.com/desjjoh/QuickAPI-NestJS) + [QuickFE-Vue3](https://github.com/desjjoh/QuickFE-Vue3)

The primary backend and frontend projects in the QuickReference family, developed as a matching application platform.

**QuickAPI-NestJS** demonstrates a larger production-oriented backend with identity, account management, sessions, authorization, auditing, background work, observability, testing, and deployment concerns.

**QuickFE-Vue3** is its frontend counterpart, with typed API integration, authentication/session behavior, reusable application and interaction primitives, localization, responsive application shells, and account-oriented workflows.

### QuickReference Projects

#### QuickAPI

Backend API and application-service reference implementations.

| Project | Status | Focus |
|---|---|---|
| [NestJS](https://github.com/desjjoh/QuickAPI-NestJS) | **Flagship / Active** | Full application backend covering identity, authorization, auditing, media, persistence, observability, testing, and hardened release delivery. |
| [Express](https://github.com/desjjoh/QuickAPI-Express) | **Advanced / Active** | Focused Express and TypeScript service demonstrating explicit middleware boundaries, MySQL persistence, migrations, operational safeguards, layered testing, and container verification. |
| [FastAPI](https://github.com/desjjoh/QuickAPI-FastAPI) | **Advanced / Active** | Async Python service applying the QuickAPI principles through Pydantic, SQLAlchemy, ASGI middleware, lifecycle management, layered tests, and container CI. |
| [Spring](https://github.com/desjjoh/QuickAPI-Spring) | **Early Development** | Early-stage Java and Spring Boot service establishing the QuickAPI principles through dependency injection, layered architecture, REST API design, persistence, validation, and testing. |

#### QuickFE

Frontend application and reusable UI/application architecture reference implementations.

| Project | Status | Focus |
|---|---|---|
| [Vue3](https://github.com/desjjoh/QuickFE-Vue3) | **Flagship / Active** | Application frontend paired with QuickAPI-NestJS, covering typed integration, secure session behavior, reusable UI architecture, accessibility, testing, and runtime delivery. |
| [React](https://github.com/desjjoh/QuickFE-React) | **Early Development** | React and TypeScript foundation focused on reusable components, design tokens, themes, localization, routing, and accessible interaction patterns. |

---

## Games

Independent game development projects exploring gameplay programming, engine architecture, real-time systems, and interactive experiences.

These projects focus on movement, input handling, state machines, animation, audio, level design, and the architecture required to build cohesive, maintainable games.

Unlike QuickReference, these projects are not tied to a common application framework or architectural template. Each game is developed according to its own technical and gameplay requirements.

### Game Projects

| Project | Status | Focus |
|---|---|---|
| [Super Mario GD](https://github.com/desjjoh/QuickGame-Super-Mario-GD) | **Advanced / Active** | Godot 4.7 platformer exploring scene ownership, finite state machines, movement and jumping, animation, audio, camera behavior, and reusable gameplay architecture. |

---

## Engineering Focus

I am particularly interested in how strong engineering principles apply across different kinds of software. I enjoy taking requirements that are still unclear and turning them into systems with clear responsibilities, predictable behavior, and boundaries that remain easy to understand as the software grows.

My work spans both application engineering and game development, with an emphasis on understanding the unique challenges of each domain rather than applying the same solutions everywhere.

I care about choosing the right level of validation, testing, documentation, and operational visibility for each project. The goal is to build software that is not only functional during development, but remains understandable and dependable as it evolves.
