# Damage Report Forms — Backend

A Spring Boot REST backend built for a **US-based client**. Field crews submit **pipeline damage reports** through a web form (location, pipe size and material, operating pressure, damaging equipment, excavator details, ticket number, repair materials, etc.), and the reports are stored in MongoDB for the office team to review.

🖥️ **Frontend:** [hardik8909/google-form-frontend](https://github.com/hardik8909/google-form-frontend) · [live form](https://google-form-frontend-murex.vercel.app)

## Tech stack

Java 17 · Spring Boot · Spring Web MVC · Spring Data MongoDB · Lombok · Docker (multi-stage build)

## API

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/damage/submit` | Submit a damage report |
| `GET` | `/damage/all` | List all submitted reports |

Example payload:

```json
{
  "date": "2026-05-18",
  "location": "Main St & 5th Ave",
  "pipeSize": "2 in",
  "pipeMaterial": "PE",
  "opPressure": "60 psi",
  "damagingEquipment": "Backhoe",
  "ticketNumber": "A12345",
  "damageDescription": "Gouge on service line"
}
```

## Run locally

```bash
export MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/forms"
./mvnw spring-boot:run          # PORT defaults to 8080

# Docker
docker build -f DockerfIle -t forms-backend .
docker run -p 8080:8080 -e MONGODB_URI="$MONGODB_URI" forms-backend
```

Configuration comes only from environment variables (`MONGODB_URI`, `PORT`), so the app deploys cleanly on platforms like Render.

## Project structure

```
src/main/java/com/example/forms/
├── controller/   DamageReportController (REST endpoints)
├── Service/      Business logic
├── Repository/   MongoDB repository
├── entity/       DamageReport document
└── config/       CORS configuration
```

## Author

**Hardik Dang**, Backend Developer (Java · Spring Boot)
[LinkedIn](https://www.linkedin.com/in/hardik-dang-a8564427a/) · [GitHub](https://github.com/hardik8909)
