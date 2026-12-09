<div align="center">

# Facundo Escalante

**Desarrollador full-stack + DevOps.** TypeScript, React y Node.js. Me interesa cada vez más cómo se entrega y se mantiene lo que construyo: Docker, CI/CD, observabilidad y seguridad.

Formosa, Argentina · Abierto a roles junior, part-time o freelance · Remoto (UTC-3)

[![Portfolio](https://img.shields.io/badge/Portfolio-escalantefacundo.netlify.app-000000?style=flat-square&logo=netlify&logoColor=white)](https://escalantefacundo-portfolio.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Facundo_Escalante-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/facundo-escalante)
[![Email](https://img.shields.io/badge/Email-facundoescalante.dev@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:facundoescalante.dev@gmail.com)

</div>

## Sobre mí

Soy Técnico Superior en Desarrollo de Software, recién recibido. Construyo aplicaciones full-stack con **TypeScript, React y Node.js**, y también trabajo con **Python/FastAPI** cuando el problema lo pide. Hoy pongo el foco en **mantenibilidad y entrega**: tests, contenedores, pipelines y documentación para que otra persona pueda entender y operar el sistema.

Busco mi primer rol como desarrollador full-stack, en un equipo donde se haga code review y se despliegue seguido. Me interesa especialmente el cruce entre **desarrollo, DevOps y seguridad**.

## Proyectos destacados

### [Deckbound](https://github.com/hearty22/deckbound) · roguelite de póker con leaderboard
Roguelite de póker donde el mazo es tu vida. Motor determinístico, API y leaderboard con replay server-side.
- 75 tests del motor y 11 de API; la API reproduce cada run antes de aceptar el puntaje.
- Tienda, recompensas, descanso y leaderboard con Postgres/Neon y JWT.
- Deploy en Netlify, Vercel y Neon con CI en GitHub Actions.
- Demo en vivo: [deckbound-game.netlify.app](https://deckbound-game.netlify.app)
- [Caso de estudio](https://escalantefacundo-portfolio.netlify.app/proyectos/deckbound)

**Stack:** TypeScript · React · Fastify · PostgreSQL · Neon

### [TechSupportSA](https://github.com/caramelin-n/TechSupportSA_agent) · mesa de ayuda con agente LLM
API + SPA para gestionar tickets, con autenticación JWT, máquina de estados y un agente que ejecuta acciones con confirmación humana.
- Más de 130 tests automatizados y migraciones Alembic versionadas.
- Agente con tool-calling, memoria en PostgreSQL y confirmación obligatoria para acciones que modifican datos.
- Docker Compose para desarrollo y producción, con nginx y healthchecks.

**Stack:** FastAPI · React · PostgreSQL · LangChain · Docker

### [ProdReady](https://github.com/hearty22/prodready) · auditor de preparación para producción
CLI y GitHub Action que revisan un repositorio y devuelven un score con los problemas que impiden publicarlo.
- 12 reglas de build, documentación, seguridad y operación; 37 tests.
- Reportes en terminal, Markdown y JSON; comentario automático en pull requests y `fail-under`.
- Publicado en npm como [`@hearty22/prodready`](https://www.npmjs.com/package/@hearty22/prodready) y usado en su propio CI.

**Stack:** TypeScript · Node.js · GitHub Actions · npm

### [HiraraMonitor](https://github.com/hearty22/HiraraMonitor) · monitor de sistema nativo en Rust
Aplicación de escritorio para Linux con CPU, memoria, discos, red, procesos y sensores en tiempo real.
- Hilo de muestreo separado de la UI para sostener el frame rate.
- CI y release automatizado de binarios; instalación con un solo comando.
- Compilación sin bandeja del sistema con `--no-default-features`.

**Stack:** Rust · egui · sysinfo · GitHub Actions

### [CQRS-Architecture-Demo](https://github.com/hearty22/CQRS-Architecture-Demo) · monolito modular con CQRS
API en TypeScript con escritura en PostgreSQL, lectura en MongoDB y eventos por Redis.
- Patrón outbox para no perder eventos entre el write model y el read model.
- Separación estricta de commands, queries, worker y contratos compartidos.

**Stack:** TypeScript · Express · PostgreSQL · MongoDB · Redis

### AsI-Moodle · asistente RAG para Moodle
Asistente conversacional sobre los manuales y datos de Moodle de un organismo público de Formosa.
- Búsqueda vectorial con pgvector y caché semántico en Redis (respuestas frecuentes en menos de 50 ms).
- Agente con herramientas y fallback determinístico; feature flag para volver atrás sin deploy.
- Métricas en Prometheus y panel de administración propio.

**Stack:** FastAPI · pgvector · Redis · React · Prometheus

*Repositorio privado. Puedo mostrar la arquitectura y el código en una entrevista.*

## Otros proyectos

- [BibliotecaIPF](https://github.com/hearty22/BibliotecaIPF-ReactNative) — app móvil de biblioteca con Expo: catálogo, reservas, lista de espera y recordatorios.
- [sistema-dockerizado-moodle3.X](https://github.com/hearty22/sistema-dockerizado-moodle3.X) — entorno Docker Compose para Moodle, mapeo de API REST y análisis.

## Stack

| Área | Herramientas |
|---|---|
| Lenguajes | TypeScript · JavaScript · Python · Rust |
| Frontend | React · React Native · Expo · Tailwind CSS |
| Backend | Node.js · Express · Fastify · FastAPI |
| Datos | PostgreSQL · MongoDB · Redis · pgvector |
| Infra & DevOps | Docker · Linux · Git · GitHub Actions · Prometheus |
| Prácticas | Tests automatizados · CI · migraciones · documentación |

## Cómo trabajo

- **Antes de refactorizar, tests.** Prefiero un test de integración honesto a mocks que no prueban nada.
- **CI como puerta.** Lint, tests y build tienen que pasar antes de mergear.
- **Decisiones documentadas.** Un README que permita levantar el proyecto y explicar lo que no es obvio.
- **Secretos fuera del repo.** Configuración por variables de entorno y credenciales rotables.

## Ahora

- Manteniendo **Deckbound**, un juego full-stack con leaderboard validado por replay.
- Construyendo un pipeline **DevSecOps** sobre una app propia: SAST, SBOM, escaneo de imágenes y firmas.
- Aprendiendo observabilidad de verdad: métricas, SLOs y alertas accionables.
- Repasando OWASP Top 10 y seguridad de APIs.

## Contacto

Si tenés una búsqueda junior, un proyecto freelance o simplemente querés charlar de desarrollo y DevOps:

**facundoescalante.dev@gmail.com** · [LinkedIn](https://linkedin.com/in/facundo-escalante) 
