# Day 43 – Jobs, Steps, Environment Variables & Conditionals

## Overview

As part of the **#90DaysOfDevOps Challenge by TrainWithShubham**, I explored advanced GitHub Actions concepts and learned how to manage workflow execution in CI/CD pipelines.

Today's hands-on practice focused on multi-job workflows, environment variables, job outputs, conditional execution, and building a smart CI/CD pipeline.

## Tasks Completed

### Task 1: Multi-Job Workflow
- Created a workflow with three jobs: Build, Test, and Deploy.
- Used `needs:` to establish job dependencies.
- Configured Test to run only after Build succeeds.
- Configured Deploy to run only after Test succeeds.

**Execution Flow:**

`Build → Test → Deploy`

### Task 2: Environment Variables
Implemented environment variables at three levels:

- Workflow Level: `APP_NAME=myapp`
- Job Level: `ENVIRONMENT=staging`
- Step Level: `VERSION=1.0.0`

Also practiced GitHub context variables:

- `${{ github.sha }}` – Retrieves the commit SHA.
- `${{ github.actor }}` – Retrieves the username that triggered the workflow.

### Task 3: Job Outputs
- Generated the current date in one job.
- Stored the value using `$GITHUB_OUTPUT`.
- Passed the output to another job using `outputs:`.
- Retrieved the value using `needs.<job>.outputs.<name>`.

**Key Learning:** Job outputs allow different jobs to share information and avoid repeating operations.

### Task 4: Conditionals
Practiced conditional execution using:

- `if:` – Executes steps based on conditions.
- `github.ref` – Checks the current branch.
- `failure()` – Runs a step when a previous step fails.
- `github.event_name` – Identifies the triggering event.
- `continue-on-error: true` – Allows workflow execution to continue even if a step fails.

### Task 5: Smart CI/CD Pipeline
Created `smart-pipeline.yml` with the following jobs:

1. **Lint:** Performs code quality checks.
2. **Test:** Runs independently in parallel with Lint.
3. **Summary:** Runs after both jobs complete and displays branch information and commit message.

The workflow triggers on push events to any branch.

## Key GitHub Actions Concepts

| Concept | Description |
|---|---|
| `jobs` | Defines workflow jobs |
| `steps` | Defines individual tasks |
| `needs` | Manages job dependencies |
| `env` | Defines environment variables |
| `outputs` | Passes data between jobs |
| `if` | Controls conditional execution |
| `failure()` | Checks for failure |
| `continue-on-error` | Continues execution after an error |

## What I Learned

- How to create and manage multi-job workflows.
- How to control job execution using dependencies.
- How to define environment variables at different levels.
- How to share data between jobs using outputs.
- How to implement conditional execution.
- How to execute jobs in parallel.
- How to build flexible CI/CD pipelines using GitHub Actions.

## Conclusion

Day 43 improved my practical understanding of GitHub Actions and CI/CD workflow management.

Through hands-on implementation, I learned how to control pipeline execution, manage dependencies, share information between jobs, and build smarter automation workflows.

Continuing my journey towards becoming a **DevOps & Cloud Engineer**.

---

**Challenge:** #90DaysOfDevOps

**Learning Initiative:** TrainWithShubham

**Hashtags:** #90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham #GitHubActions #DevOps #CICD #AWS #CloudComputing
