![Status](https://img.shields.io/badge/status-active-brightgreen)
![Version](https://img.shields.io/badge/version-v1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-purple)
![Maintained](https://img.shields.io/badge/maintained-yes-success)

![Validate](https://img.shields.io/github/actions/workflow/status/Gitdigital-products/solana-compliance-registry/validate.yml?label=validate)
![Index](https://img.shields.io/github/actions/workflow/status/Gitdigital-products/solana-compliance-registry/generate-index.yml?label=generate-index)
![Build](https://img.shields.io/github/actions/workflow/status/Gitdigital-products/solana-compliance-registry/build.yml?label=build)
![Release](https://img.shields.io/github/actions/workflow/status/Gitdigital-products/solana-compliance-registry/release.yml?label=release)

![Providers](https://img.shields.io/badge/providers-20%2B-blue)
![Policies](https://img.shields.io/badge/policies-10%2B-green)
![Schema](https://img.shields.io/badge/schema-validated-orange)
![Registry](https://img.shields.io/badge/registry-auto--generated-lightgrey)

![JS SDK](https://img.shields.io/badge/sdk-js-yellow)
![Python SDK](https://img.shields.io/badge/sdk-python-blue)
![Rust SDK](https://img.shields.io/badge/sdk-rust-orange)

![Docs](https://img.shields.io/badge/docs-complete-brightgreen)
![Wiki](https://img.shields.io/badge/wiki-available-blue)
![Architecture](https://img.shields.io/badge/architecture-documented-purple)
![Governance](https://img.shields.io/badge/governance-open--community-blueviolet)
![Security](https://img.shields.io/badge/security-responsible--disclosure-red)
![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen)

![Solana](https://img.shields.io/badge/built_for-Solana-4E44CE)
![Compliance](https://img.shields.io/badge/compliance-registry-important)
![Open Source](https://img.shields.io/badge/open--source-yes-success)


![TypeScript](https://img.shields.io/badge/TypeScript-Strict-blue)
![Tests](https://img.shields.io/badge/Tests-100%25-success)

![Build](https://img.shields.io/badge/Build-Passing-brightgreen)

![Validation Engine](https://img.shields.io/badge/Validation-Deterministic-8A2BE2)


![Schema Version](https://img.shields.io/badge/Schema-1.0.0-4c1)

![Protocol Version](https://img.shields.io/badge/Protocol-1.0.0-blue)

![Security](https://img.shields.io/badge/Security-Responsible%20Disclosure-important)

![Governance](https://img.shields.io/badge/Governance-Open%20Standard-ff69b4)

![License](https://img.shields.io/badge/License-Apache--2.0-yellow)

![npm](https://img.shields.io/npm/v/@gitdigital/poc-protocol-core)

![PoC Valid](https://img.shields.io/badge/PoC%20Document-Valid-brightgreen)

![PoC Invalid](https://img.shields.io/badge/PoC%20Document-Invalid-red)


![Provider Ready](https://img.shields.io/badge/Provider-Ready-blueviolet)

![Policy Ready](https://img.shields.io/badge/Policy-Ready-blueviolet)

![GitDigital](https://img.shields.io/badge/GitDigital-Ecosystem-blue)


![Open Standard](https://img.shields.io/badge/Open%20Standard-Yes-success)




![Developer First](https://img.shields.io/badge/Developer--First-Yes-00bcd4)


![YAML](https://img.shields.io/badge/YAML-Inside-ffca28)


![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-brightgreen)

![Machine Verifiable](https://img.shields.io/badge/Machine--Verifiable-Yes-9cf)


![Protocol Version](https://img.shields.io/badge/Protocol-1.0.0-blue)
![Schema Version](https://img.shields.io/badge/Schema-1.0.0-4c1)
![Validation Engine](https://img.shields.io/badge/Validation-Deterministic-8A2BE2)
![Schema Compliant](https://img.shields.io/badge/Schema-Compliant-4c1)
![Provider Ready](https://img.shields.io/badge/Provider-Ready-blueviolet)
![Policy Ready](https://img.shields.io/badge/Policy-Ready-blueviolet)
![License](https://img.shields.io/badge/License-Apache--2.0-yellow)
![GitDigital](https://img.shields.io/badge/GitDigital-Ecosystem-blue)





![Schema Compliant](https://img.shields.io/badge/Schema-Compliant-4c1)


# Microbank

**A minimalist implementation of a banking server, exposing endpoints for the following purposes:**

- creating a banking customer
- creating an account for a particular customer using one of the accepted currencies
- transfering money between customer accounts
- retrieving all accounts created by the customer in the current session
- retrieving one account created by the customer in the current session

**Read [NOTE.md](NOTE.md) for detailed information about this project**

## Run Microbank

You can run Microbank in several different ways:

### 1. Docker Compose - (The easiest)

- Download [Docker](https://www.docker.com/products/docker-desktop/)
- Clone this repository
- Comment out the environment variables for localhost and uncomment the ones for docker compose environment in **app.env**
- Start services

```bash
docker compose up
```

### 2. Localhost (Macbook) - (Requires more installations on your machine)

Microbank implements **HTTP**, **gRPC Gateway** and **gRPC servers**

**gRPC Gateway** server serves both **HTTP** and **gRPC requests**

#### Pre-requisites

1. [Homebrew](https://brew.sh/)
2. PostgreSQL. Follow the download instructions on [the download section of the Postgres App install page](https://postgresapp.com)
3. [Go](https://go.dev/dl/)
4. golang-migrate. Run `brew install golang-migrate`
5. [gow or go watch](https://github.com/mitranim/gow)
6. Install [redis](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/)

#### Run HTTP server

- Ensure these lines of code are commented out in the **main** function

```go
go runGatewayServer(config, store)
runGrpcServer(config, store)
```

- Comment out the environment variables for docker environment and uncomment the ones for localhost in **app.env** file.

- Download all dependencies

```bash
 go mod download
```

- Start postgresql server

- Start server

```bash
make server
```

- Query the endpoints using the **microbank.rest.http** file or any rest client out there

#### Run gRPC Gateway server

- Ensure this line of code is commented out in the **main** function

```go
runGinServer(config, store)
```

- Ensure these lines of code are uncommented in the **main** function

```go
go runGatewayServer(config, store)
runGrpcServer(config, store)
```

- Comment out the environment variables for docker environment and uncomment the ones for localhost in app.env

- Download all dependencies

```bash
go mod download
```

- Start postgresql server

- Start server

```bash
make server
```

- Query the endpoints using the **microbank.gateway.http** file or any rest client out there

#### Run only gRPC server

- Ensure these lines of code are commented out in the **main** function

```go
runGinServer(config, store)
go runGatewayServer(config, store)
```

- Ensure this line of code is uncommented in the **main** function

```go
runGrpcServer(config, store)
```

- Download the [evans gRPC client](https://intelops.ai/blog/evans-cli-a-go-grpc-client/#installation-of-evans-cli) on your machine
- Run the command

```bash
make evans
```
