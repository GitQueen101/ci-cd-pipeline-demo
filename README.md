# ci-cd-pipeline-demo

Full CI/CD pipeline: lint, test, Docker build, push to registry.

![CI/CD](https://github.com/GitQueen101/ci-cd-pipeline-demo/actions/workflows/pipeline.yml/badge.svg)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)

## Overview

A complete CI/CD pipeline demonstration using GitHub Actions. A simple Flask API is linted, tested, containerized, and pushed to Docker Hub on every merge to main -- showcasing end-to-end pipeline design.

## Pipeline Stages

```
push to main
    |
    v
[1] Lint (flake8)
    |
    v
[2] Unit Tests (pytest)
    |
    v
[3] Docker Build
    |
    v
[4] Push to Docker Hub
```

## Tech Stack

- Python + Flask (sample application)
- flake8 (linting)
- pytest (unit tests)
- Docker (containerization)
- GitHub Actions (pipeline orchestration)
- Docker Hub (container registry)

## Project Structure

```
ci-cd-pipeline-demo/
├── .github/
│   └── workflows/
│       └── pipeline.yml    # Full CI/CD pipeline definition
├── app/
│   ├── main.py             # Flask API
│   └── tests/
│       └── test_main.py    # Unit tests
├── Dockerfile
├── .flake8                 # Linting config
├── requirements.txt
└── README.md
```

## How to Run Locally

```bash
pip install -r requirements.txt
python app/main.py
```

## Pipeline Setup

To use this pipeline in your own fork, add these GitHub Secrets:
- `DOCKER_USERNAME` -- your Docker Hub username
- `DOCKER_PASSWORD` -- your Docker Hub access token

---

Part of the [GitQueen101 DevOps portfolio](https://github.com/GitQueen101).
