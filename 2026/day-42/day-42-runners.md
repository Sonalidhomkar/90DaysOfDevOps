# Day 42 – GitHub Actions Runners: GitHub-Hosted vs Self-Hosted

## Overview

Today, I learned about **GitHub Actions Runners**, the machines responsible for executing GitHub Actions workflows.

I explored GitHub-hosted runners, different operating systems, pre-installed software, and the concept of self-hosted runners.

## 1. What is a GitHub Actions Runner?

A GitHub Actions Runner is a machine that executes jobs defined in a GitHub Actions workflow.

There are two main types:

- **GitHub-Hosted Runner:** A virtual machine managed and maintained by GitHub.
- **Self-Hosted Runner:** A physical machine, local computer, or cloud server configured and managed by the user.

## 2. GitHub-Hosted Runners

GitHub provides hosted runners with different operating systems:

- `ubuntu-latest`
- `windows-latest`
- `macos-latest`

### Advantages

- No manual server configuration.
- Automatically managed infrastructure.
- Pre-installed development tools.
- Clean environments for jobs.
- Easy integration with CI/CD pipelines.

### Workflow Example

```yaml
name: Multi-OS Runner Demo

on:
  workflow_dispatch:

jobs:
  ubuntu:
    runs-on: ubuntu-latest
    steps:
      - name: System Information
        run: |
          echo "OS: Ubuntu"
          hostname
          whoami

  windows:
    runs-on: windows-latest
    steps:
      - name: System Information
        run: |
          echo "OS: Windows"
          hostname
          whoami

  macos:
    runs-on: macos-latest
    steps:
      - name: System Information
        run: |
          echo "OS: macOS"
          hostname
          whoami
```

All three jobs can execute in parallel.

## 3. Exploring Pre-installed Software

GitHub-hosted Ubuntu runners include several commonly used development tools.

Commands:

```bash
docker --version
python3 --version
node --version
git --version
```

### Why are pre-installed tools important?

- Reduce environment setup time.
- Avoid unnecessary installation steps.
- Make CI/CD workflows faster.
- Provide a consistent development environment.

Official documentation:

https://github.com/actions/runner-images

## 4. Self-Hosted Runners

A self-hosted runner is a machine that I configure and register with my GitHub repository to execute workflow jobs.

It can run on:

- Local Linux machine
- AWS EC2 instance
- Other cloud virtual machines
- Physical servers

### Setup Steps

1. Open GitHub repository.
2. Navigate to Settings.
3. Select Actions → Runners.
4. Click New self-hosted runner.
5. Select Linux.
6. Follow GitHub's generated download and configuration commands.
7. Start the runner.

To start manually:

```bash
./run.sh
```

To install as a persistent service:

```bash
sudo ./svc.sh install
sudo ./svc.sh start
```

## 5. Using a Self-Hosted Runner

Workflow file:

`.github/workflows/self-hosted.yml`

```yaml
name: Self Hosted Runner Demo

on:
  workflow_dispatch:

jobs:
  self-hosted-job:
    runs-on: self-hosted

    steps:
      - name: Display Hostname
        run: hostname

      - name: Display Working Directory
        run: pwd

      - name: Create File
        run: |
          echo "Hello from my self-hosted runner" > runner-test.txt

      - name: Verify File
        run: |
          cat runner-test.txt
          test -f runner-test.txt
          echo "File created successfully!"
```

## 6. Runner Labels

Labels help GitHub identify and select specific self-hosted runners.

Example:

```yaml
runs-on: [self-hosted, linux, my-linux-runner]
```

### Why are labels useful?

- Identify specific operating systems.
- Target machines with specific tools.
- Manage multiple runners.
- Assign jobs to machines with required configurations.

## 7. GitHub-Hosted vs Self-Hosted Runners

| Feature | GitHub-Hosted | Self-Hosted |
|---|---|---|
| Management | GitHub | User / Organization |
| Cost | Usage-based billing, subject to plan allowances | Infrastructure and maintenance costs |
| Pre-installed tools | GitHub-provided tools | Depends on user configuration |
| Infrastructure | GitHub-managed VM | Own machine or cloud server |
| Maintenance | Managed by GitHub | Managed by user |
| Best for | Standard CI/CD workflows | Custom environments and specialized workloads |
| Security | Managed environment | Requires additional security management |

## 8. Security Considerations

**GitHub-Hosted:**
- Isolated runner environments.
- Infrastructure maintained by GitHub.
- Avoid exposing secrets in workflow logs.

**Self-Hosted:**
- Protect repository secrets.
- Restrict runner access.
- Keep the operating system updated.
- Avoid running untrusted pull request code.
- Monitor and maintain the runner machine.

## 9. Key Learnings

Today I learned:

- What GitHub Actions runners are.
- Difference between GitHub-hosted and self-hosted runners.
- How jobs execute on different operating systems.
- How to check pre-installed software.
- How self-hosted runners are configured.
- How to target runners using labels.
- Why runner security is important in CI/CD.

## Conclusion

GitHub Actions runners are an essential part of CI/CD automation. Understanding both hosted and self-hosted runners helps DevOps engineers build flexible, scalable, and efficient automation pipelines.

**Day 42 completed – #90DaysOfDevOps**

### References

- https://docs.github.com/en/actions
- https://docs.github.com/en/actions/concepts/runners
- https://github.com/actions/runner-images
