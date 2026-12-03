# Day 37 – Docker Revision & Self-Assessment

## Objective

Today I revised Docker concepts covered from Day 29 to Day 36 as part of the #90DaysOfDevOps challenge.

The objective was to strengthen my practical understanding of Docker and consolidate important commands and concepts.

## Self-Assessment Checklist

Update each status honestly after testing it practically.

| No. | Topic | Status |
|---|---|---|
| 1 | Run interactive and detached containers | To Verify |
| 2 | List, stop and remove containers and images | To Verify |
| 3 | Understand image layers and caching | To Verify |
| 4 | Write a Dockerfile from scratch | To Verify |
| 5 | Understand CMD vs ENTRYPOINT | To Verify |
| 6 | Build and tag custom images | To Verify |
| 7 | Create and use named volumes | To Verify |
| 8 | Use bind mounts | To Verify |
| 9 | Create custom Docker networks | To Verify |
| 10 | Write Docker Compose files | To Verify |
| 11 | Use environment variables and .env files | To Verify |
| 12 | Create multi-stage Dockerfiles | To Verify |
| 13 | Push images to Docker Hub | To Verify |
| 14 | Configure healthchecks and depends_on | To Verify |

## Quick-Fire Questions & Answers

### 1. What is the difference between an image and a container?

An image is a read-only template, whereas a container is a running instance of that image.

### 2. What happens to data inside a container when you remove it?

Data stored only in the container's writable layer is deleted. Data stored in persistent volumes remains available.

### 3. How do two containers on the same custom network communicate?

They communicate using container names or service names through Docker's built-in DNS.

### 4. Difference between docker compose down and docker compose down -v?

- `docker compose down`: Stops and removes containers and networks.
- `docker compose down -v`: Also removes associated named and anonymous volumes.

### 5. Why are multi-stage builds useful?

They reduce final image size by separating build dependencies from runtime dependencies.

### 6. Difference between COPY and ADD?

- COPY: Copies files and directories into an image.
- ADD: Supports copying files and automatically extracting local tar archives, among other features.

### 7. What does -p 8080:80 mean?

It maps host port 8080 to container port 80.

### 8. How do you check Docker disk usage?

```bash
docker system df
```

## Key Learnings

- Docker container lifecycle management.
- Docker image creation and management.
- Dockerfile instructions and best practices.
- Persistent storage using volumes and bind mounts.
- Container communication using custom networks.
- Multi-container application management using Docker Compose.
- Multi-stage builds and image optimization.
- Docker Hub image publishing.
- Container healthchecks and service dependencies.

## Conclusion

Day 37 was a revision day focused on strengthening my Docker fundamentals through command revision, conceptual understanding, and practical self-assessment.

Consistent practice and revision are important steps toward becoming a skilled DevOps Engineer.

**Learning never stops!**

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham #Docker #DevOps
