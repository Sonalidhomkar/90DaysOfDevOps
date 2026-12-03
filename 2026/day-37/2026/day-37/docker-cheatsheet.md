# Docker Cheat Sheet – Day 37

## 1. Container Commands

| Command | Description |
|---|---|
| `docker run -it ubuntu bash` | Run an interactive container |
| `docker run -d nginx` | Run container in detached mode |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop <container>` | Stop a container |
| `docker start <container>` | Start a stopped container |
| `docker rm <container>` | Remove a container |
| `docker exec -it <container> bash` | Access a running container |
| `docker logs <container>` | View container logs |

## 2. Image Commands

| Command | Description |
|---|---|
| `docker images` | List images |
| `docker pull nginx` | Download an image |
| `docker build -t myapp:v1 .` | Build a custom image |
| `docker tag myapp:v1 username/myapp:v1` | Tag an image |
| `docker push username/myapp:v1` | Push image to Docker Hub |
| `docker rmi <image>` | Remove an image |

## 3. Volume Commands

| Command | Description |
|---|---|
| `docker volume create myvolume` | Create a named volume |
| `docker volume ls` | List volumes |
| `docker volume inspect myvolume` | Inspect a volume |
| `docker volume rm myvolume` | Remove a volume |

## 4. Network Commands

| Command | Description |
|---|---|
| `docker network create mynetwork` | Create a network |
| `docker network ls` | List networks |
| `docker network inspect mynetwork` | Inspect network |
| `docker network connect mynetwork <container>` | Connect container to network |

## 5. Docker Compose Commands

| Command | Description |
|---|---|
| `docker compose up -d` | Start services |
| `docker compose down` | Stop and remove services |
| `docker compose ps` | List Compose services |
| `docker compose logs` | View service logs |
| `docker compose build` | Build services |
| `docker compose down -v` | Remove services and associated named volumes |

## 6. Cleanup Commands

| Command | Description |
|---|---|
| `docker system df` | Check Docker disk usage |
| `docker container prune` | Remove stopped containers |
| `docker image prune` | Remove unused images |
| `docker volume prune` | Remove unused volumes |
| `docker network prune` | Remove unused networks |
| `docker system prune` | Clean unused Docker resources |

## 7. Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Defines the base image |
| `RUN` | Executes commands during image build |
| `COPY` | Copies files into the image |
| `ADD` | Copies files and supports additional features |
| `WORKDIR` | Sets the working directory |
| `EXPOSE` | Documents the application port |
| `ENV` | Sets environment variables |
| `CMD` | Provides the default command |
| `ENTRYPOINT` | Defines the main executable |

## 8. Important Concepts

- **Image:** Read-only template used to create containers.
- **Container:** Running instance of an image.
- **Volume:** Persistent storage managed by Docker.
- **Bind Mount:** Maps a host directory or file into a container.
- **Network:** Enables communication between containers.
- **Docker Compose:** Manages multi-container applications.
- **Multi-stage Build:** Reduces final image size by separating build and runtime stages.
- **Healthcheck:** Checks the health status of a container.

---

**Day 37 Complete – Docker Revision & Cheat Sheet**

#90DaysOfDevOps | #DevOpsKaJosh | #TrainWithShubham
