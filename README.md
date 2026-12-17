# CanDrive: DMN Decision Service

A DMN decision service built on Apache KIE (Kogito) and Quarkus. It answers one business question, *"Can this person drive?"*, from an applicant's age, and comes with scripts for deploying to Red Hat OpenShift.

![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk)
![Quarkus](https://img.shields.io/badge/Quarkus-3.8-4695EB?logo=quarkus&logoColor=white)
![Apache KIE](https://img.shields.io/badge/Apache%20KIE%20%2F%20Kogito-10.0-blue)
![DMN](https://img.shields.io/badge/DMN-1.5-lightgrey)
![OpenShift](https://img.shields.io/badge/OpenShift-deploy-EE0000?logo=redhatopenshift&logoColor=white)

## Overview

This repository is a small, end-to-end example of *decisions as code*. The business rule is written as a DMN decision table that a domain expert can read. Kogito compiles it into a Quarkus microservice with an auto-generated REST API, OpenAPI docs and OpenShift deployment config.

I created the project in February 2025 in the **aletyx playground** (a browser-based KIE sandbox) using the *Decisions Kogito jBPM Profile* accelerator. The accelerator supplies the Quarkus/Kogito project scaffold, the configuration and the OpenShift scripts. The decision model in `src/main/resources/dmn/CanDrive.dmn` is my own work.

## The Decision

`CanDrive.dmn` has one input and one decision:

| Element | Type | Details |
|---|---|---|
| `Age` | Input data | `number` |
| Can Drive | Decision table | Hit policy **UNIQUE**, output `string` |

| Rule | Age | Can Drive |
|---|---|---|
| 1 | `>= 16` | `"yes"` |
| 2 | `< 16` | `"no"` |

At build time, Kogito turns the DMN model into a REST endpoint. You do not write any Java controller code.

A second iteration of the same exercise lives in [candrive-workshop](https://github.com/accessallow/candrive-workshop).

## Tech Stack

| Area | Technology |
|---|---|
| Decision modelling | DMN 1.5 (FEEL), Apache KIE / Kogito 10.0 (`jbpm-with-drools-quarkus`) |
| Runtime | Quarkus 3.8.4, RESTEasy + Jackson |
| API docs | SmallRye OpenAPI, Swagger UI, SmallRye GraphQL UI |
| Persistence | PostgreSQL via Quarkus Dev Services in dev, JDBC + Flyway in prod |
| Security | Quarkus OIDC (Keycloak) in the prod profile |
| Deployment | Quarkus OpenShift extension, `Dockerfile.jvm`, shell deploy scripts |

## Project Structure

```
├── pom.xml                              # Quarkus + Kogito BOMs (kie-tools-maven-base 10.0.0)
├── src/main/resources/
│   ├── dmn/CanDrive.dmn                 # The decision model
│   └── application.properties           # CORS, OpenAPI, dev services, prod/OpenShift config
├── src/main/docker/Dockerfile.jvm
├── deploy-to-ocp.sh                     # Build and deploy to an OpenShift namespace
├── deploy-ocp-lab.sh                    # Lab deployment helper (registry credentials etc.)
└── install-oc-dev-spaces.sh             # Installs the oc CLI in OpenShift Dev Spaces
```

## Getting Started

### Prerequisites

- JDK 17+ and Maven 3.9+
- Docker or Podman (Quarkus Dev Services starts PostgreSQL automatically in dev mode)

### Run in dev mode

```bash
mvn compile quarkus:dev
```

- Dev UI: http://localhost:8080/q/dev/
- Swagger UI: http://localhost:8080/q/swagger-ui (OpenAPI spec at `/docs/openapi.json`)

Use Swagger UI to find the generated decision endpoint and send a request body such as `{"Age": 18}`.

### Package

```bash
mvn package
java -jar target/quarkus-app/quarkus-run.jar
```

### Deploy to OpenShift

```bash
oc login ...
./deploy-to-ocp.sh      # prompts for the namespace and service name
```

The prod profile reads its database, OIDC and Kogito service URLs from environment variables (`POSTGRESQL_*`, `KOGITO_*`).

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
