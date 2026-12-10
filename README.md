# CI/CD Foundation

A CI/CD pipeline for a sample Flask application.

## Pipeline flow
GitHub Actions / Jenkins -> Docker build -> Amazon ECR -> Amazon ECS

## Run locally
    cd app
    pip install -r requirements.txt
    python app.py

Open http://localhost:5000 and http://localhost:5000/health

## Branching
- `main`: production, protected, changes only through pull requests
- `develop`: integration branch
- `feature/*`: individual work, merged into `develop` by pull request
