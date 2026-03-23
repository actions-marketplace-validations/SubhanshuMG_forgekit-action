# ForgeKit Action

[![CI](https://github.com/SubhanshuMG/forgekit-action/actions/workflows/ci.yml/badge.svg)](https://github.com/SubhanshuMG/forgekit-action/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-ForgeKit-blue?logo=github)](https://github.com/marketplace/actions/forgekit)
[![License](https://img.shields.io/badge/license-Apache%202.0-green)](LICENSE)

Scaffold production-ready projects inside your GitHub Actions workflows. One step gives you a fully wired project with the right stack, Dockerfile, CI/CD, tests, and environment config, with nothing left as a placeholder.

Powered by [ForgeKit](https://github.com/SubhanshuMG/ForgeKit).

---

## Usage

```yaml
- uses: SubhanshuMG/forgekit-action@v1
  with:
    template: web-app
    name: my-app
```

### Full example

```yaml
name: Scaffold and test

on: [push]

jobs:
  scaffold:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Scaffold project
        id: forge
        uses: SubhanshuMG/forgekit-action@v1
        with:
          template: web-app
          name: my-app
          output-dir: generated
          skip-install: 'false'

      - name: Run tests on scaffolded project
        working-directory: ${{ steps.forge.outputs.project-path }}
        run: |
          npm install
          npm test
```

---

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `template` | Template ID to scaffold. See [templates](#templates) below. | Yes | |
| `name` | Name of the project to scaffold. Alphanumeric, hyphens, and underscores only. | Yes | |
| `output-dir` | Directory to scaffold into, relative to the workspace root. | No | `.` |
| `skip-install` | Skip `npm install` or `pip install` after scaffolding. | No | `false` |
| `version` | Version of `forgekit-cli` to use. | No | `latest` |

## Outputs

| Output | Description |
|--------|-------------|
| `project-path` | Absolute path to the scaffolded project directory. |

---

## Templates

| Template | Stack | Use Case |
|----------|-------|----------|
| `web-app` | Node.js + React + TypeScript + Express + Vite | Full-stack web application |
| `api-service` | Python + FastAPI + PostgreSQL + SQLAlchemy | REST API service |
| `ml-pipeline` | Python + Jupyter + MLflow + scikit-learn | Machine learning workflow |
| `next-app` | Next.js + TypeScript + Tailwind CSS | Full-stack Next.js application |
| `go-api` | Go + Gin + PostgreSQL | High-performance REST API |
| `serverless` | TypeScript + AWS Lambda + Serverless Framework | Serverless functions |

---

## Examples

### Scaffold a Next.js app

```yaml
- uses: SubhanshuMG/forgekit-action@v1
  with:
    template: next-app
    name: my-next-app
```

### Scaffold a Python API and run smoke tests

```yaml
- name: Scaffold API
  id: forge
  uses: SubhanshuMG/forgekit-action@v1
  with:
    template: api-service
    name: my-api
    skip-install: 'true'

- name: Install and test
  working-directory: ${{ steps.forge.outputs.project-path }}
  run: |
    pip install -r requirements.txt
    pytest
```

### Scaffold into a subdirectory

```yaml
- uses: SubhanshuMG/forgekit-action@v1
  with:
    template: go-api
    name: backend
    output-dir: services
```

Project is created at `services/backend/` inside the workspace.

### Pin to a specific CLI version

```yaml
- uses: SubhanshuMG/forgekit-action@v1
  with:
    template: web-app
    name: my-app
    version: '0.4.1'
```

### Matrix scaffold across multiple templates

```yaml
strategy:
  matrix:
    template: [web-app, api-service, next-app]

steps:
  - uses: SubhanshuMG/forgekit-action@v1
    with:
      template: ${{ matrix.template }}
      name: test-${{ matrix.template }}
      skip-install: 'true'
```

---

## Telemetry

Telemetry is disabled automatically in all CI environments. No data is collected when this action runs.

---

## License

Apache 2.0. See [LICENSE](LICENSE).
