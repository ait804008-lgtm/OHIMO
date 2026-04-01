# CI/CD Pipeline

## Pipeline Overview

GitHub Actions-based CI/CD pipeline for automated linting, testing, building, and deployment.

## CI Workflow

Runs on: PRs and pushes to main

| Stage      | Trigger             | What it does                        |
|------------|---------------------|-------------------------------------|
| Lint       | PR, push to main    | Run linter                          |
| Test       | PR, push to main    | Run test suite                      |
| Build      | PR, push to main    | Compile/typecheck the project       |

## CD Workflow

Runs on: merge to main

| Stage      | Trigger             | What it does                        |
|------------|---------------------|-------------------------------------|
| Deploy     | merge to main       | _TBD_                               |
| Smoke Test | after deploy        | _TBD_                               |

## Environment Variables

| Variable   | Where set           | Purpose                             |
|------------|---------------------|-------------------------------------|
| _TBD_      | _GitHub Secrets_    | _..._                               |

## Deployment Targets

- **Production**: _TBD_
- **Staging**: _TBD_

## Rollback Procedure

1. Identify the failing deployment
2. Revert the merge commit or re-deploy the previous known-good commit
3. Verify rollback via smoke tests
4. Investigate root cause before re-deploying the fix
