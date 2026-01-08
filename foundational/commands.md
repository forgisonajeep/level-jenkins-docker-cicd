# Foundational (CLI) — Jenkins in Docker + Persistent Volume

## Goal
Run Jenkins in Docker, persist data with a named volume, recreate container and confirm data persists.

## Commands
docker pull jenkins/jenkins:lts-jdk17

docker volume create jenkins-data
docker volume ls | grep jenkins-data

docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins-data:/var/jenkins_home jenkins/jenkins:lts-jdk17
docker ps

docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# UI steps:
# - http://localhost:8080
# - unlock
# - install suggested plugins
# - create admin user

# Persistence proof:
docker rm -f jenkins
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins-data:/var/jenkins_home jenkins/jenkins:lts-jdk17
docker ps

## Validation
- After recreation, Jenkins showed the Login page and I could sign in with the user created earlier.
