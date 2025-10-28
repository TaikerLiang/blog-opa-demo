# blog-opa-demo

A demonstration project for integrating Trino with Open Policy Agent (OPA) for fine-grained access control.

## Overview

This project demonstrates how to set up Trino (a distributed SQL query engine) with OPA-based authorization. It includes:
- **Trino**: SQL query engine with OPA access control
- **OPA**: Policy engine for authorization decisions
- **CloudBeaver**: Web-based database management interface

## Getting Started

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Accessing Services

- Trino Web UI: http://localhost:8080
- CloudBeaver: http://localhost:8978
- OPA API: http://localhost:8181

## Development Workflow

For detailed development guidelines, branch naming conventions, and issue-based development workflow, please see [DEVELOPMENT.md](DEVELOPMENT.md).
