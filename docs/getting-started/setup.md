# Local Development Setup

This guide walks you through setting up a complete MedVault development environment on your local machine. By the end, you will have all core services running and be able to make and test changes.

## Prerequisites

Install the following tools before proceeding. The listed versions are the minimum supported.

| Tool | Version | Purpose |
|------|---------|---------|
| Docker Desktop | 4.25+ | Container runtime for local services |
| Go | 1.22+ | Primary language for most services |
| Node.js | 20 LTS | Notification service and frontend portals |
| Java | 21 (Temurin) | Billing service |
| Python | 3.11+ | Analytics service and synthetic data tools |
| kubectl | 1.28+ | Kubernetes CLI (for staging/prod debugging) |
| Helm | 3.13+ | Chart management |
| Make | Any | Build automation |
| jq | 1.7+ | JSON processing in scripts |
| 1Password CLI | 2.x | Secrets management |

### macOS (Homebrew)

```bash
brew install go node@20 openjdk@21 python@3.11 kubectl helm jq
brew install --cask docker 1password-cli
```

### Linux (Ubuntu/Debian)

```bash
# Go
wget https://go.dev/dl/go1.22.4.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.4.linux-amd64.tar.gz

# Node.js (via nvm)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
nvm install 20

# Java
sudo apt install temurin-21-jdk

# Python
sudo apt install python3.11 python3.11-venv

# Other tools
sudo apt install kubectl jq
```

## Clone the Repositories

MedVault uses a monorepo-per-domain structure. Clone the repositories you need:

```bash
mkdir -p ~/medvault && cd ~/medvault

# Core services (everyone needs these)
git clone git@github.com:medvault-health/patient-svc.git
git clone git@github.com:medvault-health/clinical-svc.git
git clone git@github.com:medvault-health/scheduling-svc.git
git clone git@github.com:medvault-health/auth-svc.git

# Domain-specific (clone as needed)
git clone git@github.com:medvault-health/billing-svc.git
git clone git@github.com:medvault-health/lab-results-svc.git
git clone git@github.com:medvault-health/rx-svc.git
git clone git@github.com:medvault-health/notification-svc.git

# Frontend portals
git clone git@github.com:medvault-health/patient-portal.git
git clone git@github.com:medvault-health/clinical-portal.git
git clone git@github.com:medvault-health/admin-portal.git

# Infrastructure and tooling
git clone git@github.com:medvault-health/medvault-infra.git
git clone git@github.com:medvault-health/medvault-synthetic-data.git
```

## Start Infrastructure Services

The `medvault-infra` repository contains a `docker-compose.yml` that starts all shared infrastructure:

```bash
cd ~/medvault/medvault-infra

# Pull the latest images
docker compose pull

# Start infrastructure services
docker compose up -d
```

This starts the following services:

| Service | Port | Purpose |
|---------|------|---------|
| PostgreSQL | 5432 | Primary database |
| Redis | 6379 | Cache and session store |
| Kafka + Zookeeper | 9092 | Event bus |
| Kafka UI | 8080 | Kafka topic browser |
| OpenSearch | 9200 | Full-text search |
| OpenSearch Dashboards | 5601 | Search visualization |
| LocalStack | 4566 | AWS service emulation (S3, SES, Secrets Manager) |
| Jaeger | 16686 | Distributed tracing UI |
| Prometheus | 9090 | Metrics collection |
| Grafana | 3000 | Monitoring dashboards |

Verify that all containers are healthy:

```bash
docker compose ps
```

All services should show a status of `running (healthy)` within 60 seconds.

## Environment Variables

Each service reads its configuration from environment variables. A template is provided in each repository:

```bash
cd ~/medvault/patient-svc
cp .env.example .env
```

The default `.env.example` values are configured for the local Docker Compose stack and should work without modification. However, you need to populate secrets from 1Password:

```bash
# Authenticate with 1Password
eval $(op signin)

# Populate secrets for a specific service
make setup-secrets
```

The `make setup-secrets` target reads from the `MedVault Development` vault in 1Password and writes the values to your `.env` file. This includes database passwords, API keys for external sandbox environments, and encryption keys for field-level encryption.

!!! warning "PHI Handling"
    Never use production secrets in your local environment. The `setup-secrets` target only pulls from the development vault, which contains sandbox credentials.

## Database Migrations

Each service manages its own database schema using golang-migrate (Go services) or Flyway (Java services):

```bash
# Go services
cd ~/medvault/patient-svc
make db-create    # Creates the database if it doesn't exist
make db-migrate   # Runs pending migrations

# Java services (billing-svc)
cd ~/medvault/billing-svc
./gradlew flywayMigrate
```

Run migrations for all services you plan to work with. The recommended minimum set:

```bash
for svc in patient-svc clinical-svc scheduling-svc auth-svc; do
  cd ~/medvault/$svc
  make db-create && make db-migrate
  cd ..
done
```

## Seed Data

Load synthetic patient data for development:

```bash
cd ~/medvault/medvault-synthetic-data

# Create a virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Generate and load seed data (100 patients with full clinical history)
python generate.py --patients 100 --seed 42
python load.py --target local
```

The seed data includes:

- 100 synthetic patients with realistic demographics
- 500+ clinical encounters with conditions, observations, and notes
- 200+ lab orders and results
- 150+ prescriptions
- 1,000+ appointments across various providers
- 10 provider accounts with different specialties
- 3 organization accounts

## Running a Service

Each service can be run locally with hot-reload:

```bash
# Go services
cd ~/medvault/patient-svc
make run  # Starts with air for hot-reload

# Node.js services
cd ~/medvault/notification-svc
npm install
npm run dev

# Java services
cd ~/medvault/billing-svc
./gradlew bootRun

# Frontend portals
cd ~/medvault/clinical-portal
npm install
npm run dev  # Vite dev server on port 5173
```

## Verifying the Setup

Run the integration test suite to verify everything is connected:

```bash
cd ~/medvault/medvault-infra
make integration-test
```

This sends a series of API requests through the local stack and verifies that services can communicate with each other, Kafka events are flowing, and the database layer is operational. A successful run prints:

```
All 47 integration checks passed.
```

## Common Issues

**Docker containers fail to start with "port already in use"**: Check for existing services on the conflicting port with `lsof -i :<port>`. Stop the conflicting process or adjust the port mapping in `docker-compose.override.yml`.

**Database migration fails with "role does not exist"**: Run `make db-create` before `make db-migrate`. The create target sets up the database and role.

**Kafka consumers not receiving messages**: Verify the Kafka broker is healthy at `http://localhost:8080` (Kafka UI). Check that the topic exists and the consumer group is registered.

**1Password CLI authentication fails**: Make sure you have access to the `MedVault Development` vault. Contact your team lead if you need access provisioned.
