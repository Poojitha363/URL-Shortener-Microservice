# URL Shortener Microservice

A production-style **URL Shortener** built with **Java 17 + Spring Boot 3**, **MySQL**, **Redis**, and **Docker Compose**. Features REST API, Redis caching, rate limiting, click analytics, and Swagger UI documentation.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.2 |
| Database | MySQL 8.0 (JPA/Hibernate) |
| Cache | Redis 7 |
| Containerization | Docker, Docker Compose |
| API Docs | Swagger / OpenAPI 3 |
| Testing | JUnit 5, Mockito, MockMvc |
| CI/CD | GitHub Actions |

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/shorten` | Shorten a URL |
| `GET` | `/{shortCode}` | Redirect to original URL |
| `GET` | `/api/analytics/{shortCode}` | Get click analytics |
| `DELETE` | `/api/urls/{shortCode}` | Delete a short URL |
| `GET` | `/api/health` | Health check |

---

## Features

- **URL shortening** with auto-generated or custom aliases
- **Redis caching** — redirect lookups cached for 24h, reducing DB hits
- **Click analytics** — tracks total redirects per short URL
- **Rate limiting** — max 10 requests/minute per IP (Redis-backed)
- **URL expiry** — optional TTL in hours
- **Global error handling** — consistent JSON error responses
- **Swagger UI** — interactive API docs at `/swagger-ui.html`
- **Docker Compose** — one command spins up app + MySQL + Redis
- **CI/CD** — GitHub Actions runs tests on every push

---

## Getting Started

### Option 1 — Docker Compose (Recommended)

```bash
# Clone the repo
git clone https://github.com/Poojitha363/url-shortener.git
cd url-shortener

# Start everything (app + MySQL + Redis)
docker-compose up --build
```

App runs at: `http://localhost:8080`  
Swagger UI: `http://localhost:8080/swagger-ui.html`

---

### Option 2 — Run Locally

**Prerequisites:** Java 17, Maven, MySQL, Redis running locally.

```bash
# 1. Create MySQL database
mysql -u root -p -e "CREATE DATABASE urlshortener;"

# 2. Update credentials in src/main/resources/application.properties

# 3. Run the app
mvn spring-boot:run
```

---

## Running Tests

```bash
# Unit + integration tests (uses H2 in-memory DB — no MySQL/Redis needed)
mvn test -Dspring.profiles.active=test
```

---

## Example Usage

### Shorten a URL
```bash
curl -X POST http://localhost:8080/api/shorten \
  -H "Content-Type: application/json" \
  -d '{"originalUrl": "https://www.github.com"}'
```

Response:
```json
{
  "success": true,
  "message": "URL shortened successfully",
  "data": {
    "shortCode": "aB3xYz",
    "shortUrl": "http://localhost:8080/aB3xYz",
    "originalUrl": "https://www.github.com",
    "createdAt": "2026-04-05T10:00:00"
  }
}
```

### Custom alias with expiry
```bash
curl -X POST http://localhost:8080/api/shorten \
  -H "Content-Type: application/json" \
  -d '{"originalUrl": "https://www.example.com", "customAlias": "mylink", "expiryHours": 48}'
```

### Get analytics
```bash
curl http://localhost:8080/api/analytics/aB3xYz
```

### Delete a URL
```bash
curl -X DELETE http://localhost:8080/api/urls/aB3xYz
```

---

## Project Structure

```
src/
├── main/java/com/poojitha/urlshortener/
│   ├── controller/       # REST controllers
│   ├── service/          # Business logic (UrlService, RateLimiterService)
│   ├── repository/       # Spring Data JPA repositories
│   ├── model/            # JPA entities
│   ├── dto/              # Request/Response DTOs
│   ├── config/           # Redis, Swagger config
│   └── exception/        # Custom exceptions + GlobalExceptionHandler
└── test/
    └── java/com/poojitha/urlshortener/
        ├── UrlServiceTest.java              # Unit tests (Mockito)
        └── UrlControllerIntegrationTest.java # Integration tests (MockMvc + H2)
```

---

## Architecture

```
Client
  │
  ▼
UrlController  ──►  RateLimiterService (Redis: count per IP/minute)
  │
  ▼
UrlService
  ├── Cache hit?  ──►  Redis  ──►  return originalUrl
  └── Cache miss? ──►  MySQL  ──►  cache in Redis  ──►  return originalUrl
```

---

## Author

**Poojitha Indirala**  
[github.com/Poojitha363](https://github.com/Poojitha363) | indiralapoojitha@gmail.com
