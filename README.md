<div align="center">

# Facundo Escalante

**Full-stack + DevOps Developer.** TypeScript, React and Node.js. I care about how software is delivered and maintained: Docker, CI/CD, observability and security.

Formosa, Argentina · Open to junior, part-time or freelance roles · Remote (UTC-3)

[![Portfolio](https://img.shields.io/badge/Portfolio-escalantefacundo--portfolio.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://escalantefacundo-portfolio.vercel.app/en)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Facundo_Escalante-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/facundo-escalante)
[![Email](https://img.shields.io/badge/Email-facundoescalante.dev@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:facundoescalante.dev@gmail.com)

</div>

## About me

I hold a Higher Technician degree in Multiplatform Software Development (2026). I build full-stack applications with **TypeScript, React and Node.js**, and also work with **Python/FastAPI** when the problem calls for it. I focus on maintainability and delivery: tests, containers, pipelines and documentation so someone else can understand and operate the system.

I'm looking for my first full-stack role in a team that does code review and deploys often. I'm especially interested in the intersection of **development, DevOps and security**.

English: B1 (EF SET, reading B2). I write and read technical documentation comfortably; I'm improving listening and speaking.

## Featured projects

### [Deckbound](https://github.com/hearty22/deckbound) · blackjack roguelite with a leaderboard
Endless blackjack roguelite where your deck is both your life and your shoe. Hit, stand or double against the dealer, with random 7-10 layer maps, fog of war, procedural three-phase bosses, a 3D stage, a deterministic engine and a leaderboard with server-side replay.
- 98 engine tests and 11 API tests; the API replays rounds, decisions, events and phases before accepting a score.
- 24-card deck, translucent armor cards, shops, rewards, rest, events, and procedural bosses.
- Leaderboard with Postgres/Neon and JWT.
- Deployed on Vercel and Neon with CI on GitHub Actions.
- Live demo: [deckbound-game.vercel.app](https://deckbound-game.vercel.app)
- [Case study](https://escalantefacundo-portfolio.vercel.app/en/proyectos/deckbound)

**Stack:** TypeScript · React · Fastify · PostgreSQL · Neon

### [TechSupportSA](https://github.com/caramelin-n/TechSupportSA_agent) · help desk with an LLM agent
API + SPA to manage tickets, with JWT authentication, a state machine and an agent that executes actions with human confirmation.
- My role: ticket logic and agent initialization on the backend; chat and ticket visualization on the frontend.
- Agent with tool calling, PostgreSQL memory and mandatory confirmation before changing data.
- 130+ tests, Alembic migrations and Docker Compose with nginx and healthchecks.
- [Case study](https://escalantefacundo-portfolio.vercel.app/en/proyectos/techsupportsa)

**Stack:** FastAPI · React · PostgreSQL · LangChain · Docker

### [ProdReady](https://github.com/hearty22/prodready) · production-readiness auditor
CLI and GitHub Action that audit a repository and return a score with the issues preventing release.
- 12 build, documentation, security and operations rules; 37 tests.
- Terminal, Markdown and JSON reports; automatic pull request comment and `fail-under`.
- Published on npm as [`@hearty22/prodready`](https://www.npmjs.com/package/@hearty22/prodready) and used in its own CI.
- [Case study](https://escalantefacundo-portfolio.vercel.app/en/proyectos/prodready)

**Stack:** TypeScript · Node.js · GitHub Actions · npm

### [HiraraMonitor](https://github.com/hearty22/HiraraMonitor) · native Linux system monitor in Rust
Desktop application with CPU, memory, disks, network, processes and sensors in real time.
- Sampling thread separate from the UI to sustain the frame rate.
- CI and automated binary releases; one-command install.
- Build without the system tray using `--no-default-features`.
- [Case study](https://escalantefacundo-portfolio.vercel.app/en/proyectos/hirara-monitor)

**Stack:** Rust · egui · sysinfo · GitHub Actions

### [CQRS-Architecture-Demo](https://github.com/hearty22/CQRS-Architecture-Demo) · modular monolith with CQRS
TypeScript API with PostgreSQL writes, MongoDB reads and Redis events.
- Outbox pattern to avoid losing events between the write model and the read model.
- Strict separation of commands, queries, worker and shared contracts.
- [Case study](https://escalantefacundo-portfolio.vercel.app/en/proyectos/cqrs)

**Stack:** TypeScript · Express · PostgreSQL · MongoDB · Redis

### AsI-Moodle · RAG assistant for Moodle
Conversational assistant over the manuals and Moodle data of a public organization in Formosa.
- Vector search with pgvector and semantic cache in Redis (frequent answers under 50 ms).
- Agent with tools and deterministic fallback; feature flag to roll back without deploying.
- Prometheus metrics and a custom admin panel.
- [Case study](https://escalantefacundo-portfolio.vercel.app/en/proyectos/asi-moodle)

**Stack:** FastAPI · pgvector · Redis · React · Prometheus

*Private repository. I can walk through the architecture and code in an interview.*

## Other projects

- [BibliotecaIPF](https://github.com/hearty22/BibliotecaIPF-ReactNative) — mobile library app with Expo: catalog, reservations, waitlist and reminders.
- [sistema-dockerizado-moodle3.X](https://github.com/hearty22/sistema-dockerizado-moodle3.X) — Docker Compose environment for Moodle, REST API mapping and analysis.
- [ADK Agent](https://github.com/hearty22/agente-adk-escalante-facundo) — reconnaissance agent with Google ADK and Gemini.

## Stack

| Area | Tools |
|---|---|
| Languages | TypeScript · JavaScript · Python · Rust |
| Frontend | React · React Native · Expo · Tailwind CSS |
| Backend | Node.js · Express · Fastify · FastAPI |
| Data | PostgreSQL · MongoDB · Redis · pgvector |
| Infra & DevOps | Docker · Linux · Git · GitHub Actions · Prometheus |
| Practices | Automated tests · CI · migrations · documentation |

## How I work

- **Tests before refactors.** I prefer an honest integration test to mocks that prove nothing.
- **CI as a gate.** Lint, tests and build must pass before merging.
- **Documented decisions.** A README that lets someone run the project and explains what is not obvious.
- **Secrets out of the repo.** Environment variables and rotatable credentials.

## Now

- Maintaining **Deckbound**, a full-stack game with a replay-validated leaderboard.
- Building a **DevSecOps** pipeline on one of my apps: SAST, SBOM, image scanning and signing.
- Learning real observability: metrics, SLOs and actionable alerts.
- Reviewing OWASP Top 10 and API security.

## Contact

If you're hiring a junior developer, have a freelance project, or just want to talk about development and DevOps:

**facundoescalante.dev@gmail.com** · [LinkedIn](https://linkedin.com/in/facundo-escalante) · [Portfolio](https://escalantefacundo-portfolio.vercel.app/en)
