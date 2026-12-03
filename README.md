# Fixora

Campus maintenance, without the WhatsApp group. Students and staff report an issue in one short form; the maintenance team works a live queue; admins see what keeps breaking and where.

**Live:** [fixora-issues-in-solution-out.vercel.app](https://fixora-issues-in-solution-out.vercel.app)

<!-- Add a screenshot here: ![Fixora](docs/screenshot.png) -->

## What it does

- **Report** — title, category, location, priority and description in one form
- **Track** — every issue has a status timeline (open → in progress → resolved)
- **Triage** — admin dashboard with filters, priorities and maintenance-team view
- **Understand** — analytics across categories and locations; campus announcements

## Architecture

```
frontend/   React 19 + Vite ──► Firebase Firestore (live issue feed)
backend/    Spring Boot 3.2 REST API ──► H2 (local) / PostgreSQL (prod)
            Dockerised, deployed on Render
```

### API

| Method | Path | |
|:--|:--|:--|
| `GET` | `/api/health` | health check |
| `GET` | `/api/issues` | list issues |
| `GET` | `/api/issues/{id}` | one issue |
| `POST` | `/api/issues` | create |
| `PUT` / `PATCH` | `/api/issues/{id}` | update / partial update |
| `DELETE` | `/api/issues/{id}` | delete |
| `POST` | `/api/auth/login` | admin login |

## Stack

`React 19` `Vite` `Firebase` · `Java 21` `Spring Boot` `Spring Data JPA` · `PostgreSQL` `H2` · `Docker` `Render` `Vercel`

## Run locally

**Backend**

```bash
cd backend
./mvnw spring-boot:run          # http://localhost:8080, in-memory H2
# or
docker build -t fixora-api . && docker run -p 8080:8080 fixora-api
```

For PostgreSQL set `DATABASE_URL`, `DB_DRIVER=org.postgresql.Driver`, `DB_USERNAME`, `DB_PASSWORD`. Allowed origins come from `CORS_ORIGINS`.

**Frontend**

```bash
cd frontend
npm install
cp .env.example .env            # Firebase config
npm run dev                     # http://localhost:5173
```
