# Cloud Expense Tracker API

**Repo name:** `cloud-expense-tracker`  
**Description:** Production-ready expense tracking REST API with Spring Boot, PostgreSQL, AWS (S3, Lambda), Docker & GitHub Actions. Handles authentication, reporting, CI/CD, and scheduled serverless jobs.

---

## 🚀 Resume-ready Highlights
- RESTful backend using Spring Boot 3 and PostgreSQL
- JWT authentication and RBAC
- Generates monthly/daily expense reports with AWS Lambda + S3
- Dockerized services, automated CI/CD via GitHub Actions
- Monitored with CloudWatch

---

## 📦 Tech Stack
- Java 17, Spring Boot, Spring Security, Spring Data JPA
- PostgreSQL (RDS for cloud)
- AWS S3, Lambda, IAM
- Docker & Docker Compose
- GitHub Actions
- JUnit 5, Mockito, Testcontainers

---

## Features
- User registration / login (JWT)
- CRUD for transactions, categories
- Filters, pagination, summaries
- Daily scheduled expense report to S3
- Role-based API access (USER, ADMIN)
- Automated tests and CI/CD pipeline

---

## System Architecture
```
[Client] -> [Spring Boot API] -> [PostgreSQL (RDS)]
            |
            |--[AWS Lambda triggers daily]
            |--[AWS S3 reports]
            |--[CloudWatch alerts]
```

---

## Getting Started

### Prerequisites
- Java 17+, Maven 3.8+
- Docker (for DB and app)
- PostgreSQL (local or Docker)
- AWS account (for Lambda/S3 features)

### .env Example
```
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/expense_db
SPRING_DATASOURCE_USERNAME=expense_user
SPRING_DATASOURCE_PASSWORD=change_me
JWT_SECRET=replace_with_a_secret
AWS_S3_BUCKET=my-expense-reports
AWS_REGION=ap-south-1
```

### Run Locally
**With Docker Compose**
```bash
docker-compose up --build -d
```

**With Maven**
```bash
./mvnw clean spring-boot:run
```

---

## API Endpoints (sample)

**Auth:**  
POST /api/v1/auth/register  
POST /api/v1/auth/login

**Transactions:**  
GET /api/v1/transactions  
POST /api/v1/transactions  
PUT /api/v1/transactions/{id}  
DELETE /api/v1/transactions/{id}

**Reports:**  
GET /api/v1/reports/monthly
GET /api/v1/reports/{id}

---

## CI/CD Pipeline (GitHub Actions example)
- Build, test, Dockerize app
- Push Docker image
- Optionally deploy/release

```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: 17
      - run: ./mvnw -B test
      - run: ./mvnw -B package
```

---

## Testing
- Run: `./mvnw verify` for unit/integration tests (JUnit, Testcontainers)

---

## Security & Best Practices
- Secrets via AWS Secrets Manager/GitHub Secrets
- Use HTTPS in prod
- IAM roles least privilege

---

## Contribution
- Fork, branch, PR with tests/docs

---

## Suggested Resume Line
"Built & deployed secure Spring Boot API with serverless reporting (Lambda+S3), JWT, and cloud-native CI/CD."

---

## License
MIT
