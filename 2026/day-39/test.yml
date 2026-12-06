# Day 39 – Understanding CI/CD | Continuous Integration & Continuous Delivery

## 90 Days of DevOps Challenge

**Topic:** CI/CD Fundamentals  
**Focus:** Understanding automation in modern software delivery  
**Tools Explored:** GitHub, GitHub Actions, Jenkins, Docker  
**Learning Mode:** Research, Architecture & Documentation

---

## 1. Introduction – Why CI/CD Exists

In modern software development, multiple developers work on the same application and contribute code to a shared repository.

Imagine a team of five developers working on one project. Each developer writes code, tests it locally, pushes changes, and manually deploys the application.

This approach creates several challenges:

- Integration conflicts between developers.
- Bugs reaching production.
- Human errors during deployment.
- Inconsistent development and production environments.
- Slow release cycles.
- Difficulty identifying which code change caused a failure.

**CI/CD solves these problems by automating software integration, testing, building, and delivery.**

The main objective is to deliver reliable software faster, consistently, and with fewer manual errors.

### What does "It works on my machine" mean?

It means an application works correctly on one developer's computer but fails in another environment.

Possible reasons:

- Different operating systems.
- Different software or dependency versions.
- Missing environment variables.
- Different configurations.
- Inconsistent runtime environments.

**Solution:** Standardized environments, automated testing, dependency management, and containerization using Docker.

### How many times can a team safely deploy manually?

There is no universal safe number of manual deployments per day.

It depends on application complexity, testing, risk, and team processes. However, manual deployment becomes increasingly difficult to manage as deployment frequency increases.

Automation makes frequent and repeatable deployments more reliable.

---

## 2. Understanding CI vs CD

CI/CD represents a set of software development practices that automate the process of integrating code, validating changes, and delivering applications.

### A. Continuous Integration (CI)

Continuous Integration is the practice of frequently merging developers' code changes into a shared repository.

Whenever code is pushed or a pull request is created, automated processes can:

- Build the application.
- Run automated tests.
- Perform code quality checks.
- Detect integration issues early.

**Real-world example:**

A developer pushes new code to GitHub. GitHub Actions automatically checks out the code, installs dependencies, runs unit tests, and reports whether the changes pass.

### B. Continuous Delivery (CD)

Continuous Delivery extends Continuous Integration by automatically preparing and validating application releases.

The application is kept in a deployable state, but production deployment generally requires manual approval.

**Real-world example:**

After successful testing, a Docker image is built and deployed to a staging environment. The team reviews and approves the release before production deployment.

### C. Continuous Deployment (CD)

Continuous Deployment takes automation one step further.

Every code change that successfully passes the required automated checks is automatically deployed to production without requiring manual release approval.

**Real-world example:**

A developer merges a successfully tested feature into the main branch. The CI/CD pipeline automatically builds the Docker image and deploys the new version to production.

### Key Differences

| Feature | CI | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Code integration | Automated | Automated | Automated |
| Automated testing | Yes | Yes | Yes |
| Build process | Automated | Automated | Automated |
| Production release | Not included | Manual approval | Automatic |
| Main objective | Detect issues early | Keep releases ready | Release automatically |

**Remember:**
- CI = Integrate and test code.
- Continuous Delivery = Keep software ready for release.
- Continuous Deployment = Automatically release to production.

---

## 3. Understanding CI/CD Pipeline Anatomy

A CI/CD pipeline consists of several components that work together to automate software delivery.

### 1. Trigger

A trigger is an event that starts the pipeline.

Examples:
- Code push to GitHub.
- Pull request creation.
- New release.
- Scheduled execution.
- Manual workflow execution.

### 2. Stage

A stage is a logical phase of the pipeline.

Examples:
- Build Stage.
- Test Stage.
- Deploy Stage.

### 3. Job

A job is a collection of steps that execute together on a runner.

Example:
- Install dependencies.
- Execute unit tests.
- Generate build output.

### 4. Step

A step is an individual command or action inside a job.

Examples:
- `git checkout`
- `npm install`
- `npm test`
- `docker build`

### 5. Runner

A runner is the machine that executes pipeline jobs.

Examples:
- GitHub-hosted Ubuntu runner.
- GitHub-hosted Windows runner.
- Self-hosted Linux server.

### 6. Artifact

An artifact is an output generated during a pipeline execution.

Examples:
- Application build files.
- Test reports.
- Compiled packages.
- Docker image references.

---

## 4. CI/CD Pipeline Architecture Diagram

### Scenario

A developer pushes application code to GitHub. The application is tested, packaged into a Docker image, and deployed to a staging server.

```text
        DEVELOPER
            |
            | Git Push
            v
     +--------------+
     |    GitHub    |
     |  Repository  |
     +--------------+
            |
            | Trigger
            v
  =========================
       STAGE 1: CI
  =========================
            |
            v
     +--------------+
     | Checkout Code|
     +--------------+
            |
            v
     +--------------+
     | Install      |
     | Dependencies |
     +--------------+
            |
            v
     +--------------+
     | Run Tests    |
     +--------------+
            |
            v
      Tests Passed?
        /       \
      No         Yes
      |           |
      v           v
    FAILED    ===================
             STAGE 2: BUILD
             ===================
                    |
                    v
              +-------------+
              | Docker Build|
              +-------------+
                    |
                    v
              +-------------+
              | Docker Image|
              |   Created   |
              +-------------+
                    |
                    v
             ===================
              STAGE 3: DEPLOY
             ===================
                    |
                    v
              +-------------+
              | Deploy to   |
              | Staging     |
              +-------------+
                    |
                    v
              +-------------+
              | Verify App  |
              | Health      |
              +-------------+
                    |
                    v
              +-------------+
              | Deployment  |
              | Successful  |
              +-------------+
```

### Pipeline Flow Explained

1. Developer pushes code to GitHub.
2. GitHub detects the push event and triggers the workflow.
3. CI stage checks out the source code and installs dependencies.
4. Automated tests verify application functionality.
5. If tests fail, the pipeline stops and reports the failure.
6. If tests pass, the build stage creates a Docker image.
7. The deployment stage deploys the image to the staging server.
8. A final health check verifies the application.

**Important:** A failed pipeline is useful feedback. It prevents unverified changes from progressing further.

---

## 5. Explore CI/CD in a Real-World Repository

### Repository: FastAPI

GitHub Repository: https://github.com/fastapi/fastapi

Workflow Directory:
https://github.com/fastapi/fastapi/tree/master/.github/workflows

### Workflow Analyzed: test.yml

File:
https://github.com/fastapi/fastapi/blob/master/.github/workflows/test.yml

### Observations

**1. What triggers the workflow?**

The workflow contains three triggers:

- `push` to the `master` branch.
- `pull_request` events.
- `schedule` – a weekly scheduled run on Monday.

**2. How many jobs does it have?**

The workflow defines six top-level jobs:

- `changes`
- `test`
- `benchmark`
- `regression-test`
- `coverage-combine`
- `test-alls-green`

**3. What does the workflow do?**

Based on the workflow configuration, it:

- Detects changes in relevant source files.
- Runs tests across different operating systems and Python versions.
- Executes performance benchmarks.
- Performs regression testing.
- Combines coverage reports.
- Checks whether required jobs have completed successfully.

### Key Learning

Large open-source projects use CI automation to validate code across multiple environments before changes are accepted.

This helps maintain application stability and software quality.

---

## 6. Popular CI/CD Tools

| Tool | Purpose |
|---|---|
| GitHub Actions | Automation directly within GitHub |
| Jenkins | Open-source automation server |
| GitLab CI/CD | Built-in GitLab pipeline automation |
| CircleCI | Continuous integration and delivery |
| Azure DevOps | Software development and deployment automation |

These tools implement CI/CD practices. CI/CD itself is a software delivery approach, not a specific tool.

---

## 7. Key Takeaways

After completing Day 39, I understand:

- Why CI/CD is important in modern DevOps.
- The problems associated with manual integration and deployment.
- The differences between CI, Continuous Delivery, and Continuous Deployment.
- The responsibilities of triggers, stages, jobs, steps, runners, and artifacts.
- How a GitHub Actions workflow is triggered.
- How automated testing, Docker builds, and staging deployments fit into a pipeline.
- How real-world open-source projects use automated workflows.

### Final Understanding

CI/CD is not simply about writing pipeline scripts.

It is about creating a reliable and repeatable process that moves code from development to deployment with confidence.

**Automate repetitive tasks. Detect failures early. Deliver software continuously.**

---

## 8. What's Next?

**Day 40 – Understanding GitHub Actions / CI/CD Pipeline Fundamentals**

The next step is to move from understanding pipeline architecture to exploring how pipeline automation works in practice.

---

## Hashtags

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham #CICD #ContinuousIntegration #ContinuousDelivery #GitHubActions #Jenkins #Docker #DevOpsLearning
