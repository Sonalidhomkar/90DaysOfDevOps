# Day 40 – My First GitHub Actions Workflow 🚀

As part of the **#90DaysOfDevOps Challenge by TrainWithShubham**, I successfully explored GitHub Actions and created my first CI/CD workflow.

Today, I learned how to automate tasks using GitHub Actions and execute workflows on GitHub-hosted runners.

## 🎯 Objective

To create and execute my first GitHub Actions workflow that automatically triggers whenever code is pushed to the repository.

## 🛠️ Technologies Used

- Git & GitHub
- GitHub Actions
- YAML
- Linux (Ubuntu Runner)
- Shell Commands

## 📁 Project Structure

```text
github-actions-practice/
│
├── .github/
│   └── workflows/
│       └── hello.yml
│
└── 2026/
    └── day-40/
        └── day-40-first-workflow.md
```

## ⚙️ GitHub Actions Workflow

File: `.github/workflows/hello.yml`

```yaml
name: Hello GitHub Actions

on:
  push:

jobs:
  greet:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Print Greeting
        run: echo "Hello from GitHub Actions!"

      - name: Display Current Date and Time
        run: date

      - name: Display Branch Name
        run: echo "Branch: ${{ github.ref_name }}"

      - name: List Repository Files
        run: ls -la

      - name: Display Runner Operating System
        run: echo "Runner OS: $RUNNER_OS"
```

## 📚 Understanding Workflow Components

| Component | Description |
|---|---|
| `on:` | Defines the event that triggers the workflow. |
| `jobs:` | Defines the jobs to be executed. |
| `runs-on:` | Specifies the runner environment. |
| `steps:` | Defines individual tasks inside a job. |
| `uses:` | Uses an existing GitHub Action. |
| `run:` | Executes shell commands. |
| `name:` | Gives a readable name to a workflow, job, or step. |

## 🧪 Practical Tasks Completed

1. Created a public GitHub repository.
2. Configured the `.github/workflows/` directory.
3. Created my first YAML workflow.
4. Configured the workflow to trigger on every push.
5. Executed shell commands using GitHub-hosted Ubuntu runners.
6. Displayed the current date, branch name, repository files, and runner OS.
7. Practiced intentionally failing a workflow using `exit 1`.
8. Fixed the error and triggered another workflow run.

## ❌ Understanding Pipeline Failure

When a command fails, GitHub Actions marks the corresponding step and job as failed.

- Red cross (❌): Workflow or job failed.
- Green check (✅): Workflow completed successfully.
- Yellow indicator: Workflow is in progress or waiting.

I learned how to inspect failed steps, read error messages, identify issues, and fix them.

## 📸 Workflow Execution Screenshot

Add your successful GitHub Actions workflow screenshot here:

`![Successful GitHub Actions Workflow](./screenshots/day-40-success.png)`

## 💡 Key Learnings

- Understood the fundamentals of GitHub Actions.
- Learned how CI workflows are triggered by Git events.
- Understood GitHub-hosted runners.
- Practiced writing YAML workflow files.
- Executed Linux shell commands inside GitHub Actions.
- Learned basic pipeline failure troubleshooting.

## 🎯 Conclusion

This hands-on exercise helped me understand how GitHub Actions automates repetitive development tasks and forms an important part of a CI/CD pipeline.

**Learning by doing, improving every day!**

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham #GitHubActions #CICD #DevOps #Automation
