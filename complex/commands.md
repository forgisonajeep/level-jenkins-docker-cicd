# Complex (Dockerfile) — Custom Jenkins Image + Full Cleanup

## Goal
Build a custom Jenkins image, run it with a named volume, then remove container + volume + image.

## Build + Run
docker build -t levelup-jenkins:custom-1 .
docker images | grep levelup-jenkins

docker volume create jenkins-home-custom
docker volume ls | grep jenkins-home-custom

docker run -d --name jenkins-custom -p 8080:8080 -p 50000:50000 -v jenkins-home-custom:/var/jenkins_home levelup-jenkins:custom-1
docker ps --filter "name=jenkins-custom"

docker exec jenkins-custom cat /var/jenkins_home/secrets/initialAdminPassword

## Cleanup (Spec Requirement)
docker rm -f jenkins-custom
docker volume rm jenkins-home-custom
docker rmi levelup-jenkins:custom-1

# Verification
docker ps -a | grep jenkins
docker volume ls | grep jenkins-home-custom
docker images | grep levelup-jenkins
