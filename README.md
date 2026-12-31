# Patient Management System

A patient records backend built as Java 21 / Spring Boot microservices, using REST, gRPC and Kafka. It is a learning project and holds fake data only.

## Architecture

```mermaid
flowchart LR
    Client -->|REST :4004| GW[API Gateway]
    GW -->|login, token validation| Auth[Auth Service]
    GW -->|/api/patients| Patient[Patient Service]
    Auth --> AuthDB[(PostgreSQL)]
    Patient --> PatientDB[(PostgreSQL)]
    Patient -->|gRPC| Billing[Billing Service]
    Patient -->|Protobuf event| Kafka[[Kafka]]
    Kafka --> Analytics[Analytics Service]
```

| Service | Port | Responsibility |
|---|---|---|
| api-gateway | 4004 | Single entry point, JWT check on patient routes |
| auth-service | 4005 | Login and token validation |
| patient-service | 4000 | Patient create, read, update, delete |
| billing-service | 4001, 9001 (gRPC) | Creates a billing account (stubbed) |
| analytics-service | 4002 | Consumes patient events and logs them |

## Run locally

You need Docker with Compose.

```bash
git clone https://github.com/Ashen-Shaminda/patient-management.git
cd patient-management/infra/docker
cp .env.example .env        # then set the passwords and JWT_SECRET
touch .env.production
docker compose up --build
```

If a service exits because its database was not ready, run `docker compose up -d` again.

## Try it

Log in with the seeded test user (local use only):

```bash
curl -X POST http://localhost:4004/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"testuser@test.com","password":"password123"}'
```

Then list patients with the returned token:

```bash
curl http://localhost:4004/api/patients -H "Authorization: Bearer <token>"
```

## Design choices

- **gRPC for billing:** the patient service needs an answer from billing as part of creating a patient.
- **Kafka for analytics:** analytics does not need to answer, so it should not slow down or block the request.
- **JWT check in the gateway:** patient routes are checked in one place before traffic reaches the service.

## Known limits

- The role in the token is not checked, so any logged-in user can do everything.
- The patient service trusts its network and does no authentication itself.
- If billing fails, the patient is saved anyway and the request returns an error.
- Kafka publishing failures are not handled or retried.
- Billing is a stub.
- Test coverage is small.

## Roadmap

- [ ] CI with tests, image builds and vulnerability scanning
- [ ] AWS infrastructure with Terraform
- [ ] Deployment from GitHub Actions using OIDC
- [ ] Blue/green deployment with automatic rollback
