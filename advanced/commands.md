# Advanced (Docker Compose) — Jenkins + External Named Volume

## Goal
Repeat the foundational setup using Docker Compose and confirm the volume mount.

## Commands
docker volume create jenkins-home-compose
docker volume ls | grep jenkins-home-compose

docker compose up -d
docker compose ps

docker inspect jenkins-compose --format '{{json .Mounts}}'

# Persistence proof:
docker compose down
docker compose up -d
docker compose ps

## Validation
- http://localhost:8080 showed Login after restart
- docker inspect confirmed jenkins-home-compose mounted to /var/jenkins_home
