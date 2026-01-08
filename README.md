# Continuous Development and Deployment with Docker and Jenkins
**Level Up Solutions — Foundational → Advanced → Complex (3 Tiers)**

This project demonstrates three progressive ways to run **Jenkins in Docker** with an emphasis on **persistent volumes** so Jenkins data (users, configs, plugins, build history) survives container recreation.

You will prove the same outcome three ways:

1. **Foundational (CLI):** `docker run` + named volume
2. **Advanced (Docker Compose):** same workflow via `docker compose`
3. **Complex (Dockerfile):** build a custom Jenkins image, run it, then fully remove container + volume + image

---

## Business Goals and Strategic Outcomes
- **Enhanced Productivity:** Docker reduces setup and configuration time for Jenkins
- **Consistent and Reliable Operations:** containers keep Jenkins consistent across environments
- **Scalability and Efficiency:** quickly spin up Jenkins instances when needed
- **Persistent Data:** named volumes preserve Jenkins data even if containers are removed
- **Cost-Effective:** multiple containers can share the same host efficiently
- **Streamlined Version Control and Updates:** images can be versioned and rolled back

---

## Prerequisites (MacBook)
- Docker Desktop installed and running
- Access to Jenkins UI at `http://localhost:8080`
- Terminal (macOS Terminal or VS Code terminal)

> **Port note:** Only one container can bind to `8080` at a time.  
> When switching tiers, stop/remove the previous tier’s Jenkins container first.

---

## Repo Structure (Recommended)
This is how to structure the project so all 3 tiers are clearly proven in GitHub and Medium:

    levelup-jenkins/
        README.md
        foundational/
            commands.md
        advanced/
            docker-compose.yml
            commands.md
        complex/
            Dockerfile
            commands.md
        images/
            foundational/
            advanced/
            complex/

---

# Foundational Tier (CLI)

## Objective
Use Docker CLI to:
1) pull Jenkins LTS  
2) create a persistent Docker volume  
3) run Jenkins with correct ports and volume mount  
4) retrieve admin password  
5) create a Jenkins user  
6) recreate the container using the same volume and confirm persistence

---

## Step 1 — Pull Jenkins LTS image
    docker pull jenkins/jenkins:lts-jdk17

Optional verification:
    docker images | grep jenkins

---

## Step 2 — Create a Docker volume for Jenkins persistence
    docker volume create jenkins-data
    docker volume ls | grep jenkins-data

---

## Step 3 — Run the container with the volume and correct ports
    docker run -d \
      --name jenkins \
      -p 8080:8080 \
      -p 50000:50000 \
      -v jenkins-data:/var/jenkins_home \
      jenkins/jenkins:lts-jdk17

Verify it is running:
    docker ps

Open Jenkins:
- http://localhost:8080

---

## Step 4 — Retrieve the Admin password
    docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

---

## Step 5 — Login and create a new user
In the Jenkins Setup Wizard:
- Paste the admin password
- Install **Suggested plugins**
- Create the first admin user
- Confirm you reach the Jenkins dashboard

---

## Step 6 — Recreate the Jenkins container and verify persistence
Remove the container (keep the volume):
    docker rm -f jenkins

Run a NEW Jenkins container using the same volume:
    docker run -d \
      --name jenkins \
      -p 8080:8080 \
      -p 50000:50000 \
      -v jenkins-data:/var/jenkins_home \
      jenkins/jenkins:lts-jdk17

Verify:
    docker ps

Validation:
- Visit http://localhost:8080
- Confirm you see the **Login** screen
- Log in with the user you created earlier

---

# Advanced Tier (Docker Compose)

## Objective
Repeat the Foundational workflow using Docker Compose:
1) create a volume  
2) run Jenkins using `docker-compose.yml`  
3) verify persistence by bringing the stack down/up  
4) confirm the volume mount using `docker inspect`

> **Tip:** Use a separate volume name to keep proof clean and independent from Foundational.

---

## Step 1 — Create a Docker volume for Compose persistence
    docker volume create jenkins-home-compose
    docker volume ls | grep jenkins-home-compose

---

## Step 2 — Create `advanced/docker-compose.yml`
Create a file at `advanced/docker-compose.yml` with the content below:

    services:
      jenkins:
        image: jenkins/jenkins:lts-jdk17
        container_name: jenkins-compose
        ports:
          - "8080:8080"
          - "50000:50000"
        volumes:
          - jenkins-home-compose:/var/jenkins_home
        restart: unless-stopped

    volumes:
      jenkins-home-compose:
        external: true

---

## Step 3 — Stop the Foundational container (free port 8080)
    docker rm -f jenkins

---

## Step 4 — Start Jenkins with Compose
Run from inside the `advanced/` folder:

    cd advanced
    docker compose up -d
    docker compose ps

Open Jenkins:
- http://localhost:8080

If Jenkins prompts for unlock:
- retrieve password:
    docker exec jenkins-compose cat /var/jenkins_home/secrets/initialAdminPassword
- create a user if needed

---

## Step 5 — Prove the volume mount (Compose evidence)
    docker inspect jenkins-compose --format '{{json .Mounts}}'

Expected to include:
- Name: `jenkins-home-compose`
- Destination: `/var/jenkins_home`

---

## Step 6 — Compose persistence test (down/up without deleting volumes)
    docker compose down
    docker compose up -d
    docker compose ps

Validation:
- Refresh http://localhost:8080
- Confirm **Login** still appears and your user still works

---

# Complex Tier (Dockerfile)

## Objective
1) write a Dockerfile to define a custom Jenkins image  
2) build the image  
3) run Jenkins from the custom image with a persistent volume  
4) retrieve admin password and create a user  
5) remove the container AND its volume AND the custom image (full cleanup)

> **Tip:** Use a new volume name for the Complex tier.

---

## Step 1 — Create `complex/Dockerfile`
Create a file at `complex/Dockerfile` with the following:

    FROM jenkins/jenkins:2.528.3-jdk21
    USER root

    RUN apt-get update && apt-get install -y lsb-release ca-certificates curl && \
        install -m 0755 -d /etc/apt/keyrings && \
        curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc && \
        chmod a+r /etc/apt/keyrings/docker.asc && \
        echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
        https://download.docker.com/linux/debian $(. /etc/os-release && echo \"$VERSION_CODENAME\") stable" \
        | tee /etc/apt/sources.list.d/docker.list > /dev/null && \
        apt-get update && apt-get install -y docker-ce-cli && \
        apt-get clean && rm -rf /var/lib/apt/lists/*

    USER jenkins
    RUN jenkins-plugin-cli --plugins "blueocean docker-workflow json-path-api"

---

## Step 2 — Stop the Compose container (free port 8080)
Run from the `advanced/` folder:

    cd ../advanced
    docker compose down

(Or remove by name from anywhere:)
    docker rm -f jenkins-compose

---

## Step 3 — Build your custom image
Run from inside the `complex/` folder:

    cd ../complex
    docker build -t levelup-jenkins:custom-1 .
    docker images | grep levelup-jenkins

---

## Step 4 — Create a Docker volume for Complex persistence
    docker volume create jenkins-home-custom
    docker volume ls | grep jenkins-home-custom

---

## Step 5 — Run Jenkins from your custom image (ports + volume)
    docker run -d \
      --name jenkins-custom \
      -p 8080:8080 \
      -p 50000:50000 \
      -v jenkins-home-custom:/var/jenkins_home \
      levelup-jenkins:custom-1

Verify:
    docker ps --filter "name=jenkins-custom"

---

## Step 6 — Retrieve Admin password (if needed) and create a user
    docker exec jenkins-custom cat /var/jenkins_home/secrets/initialAdminPassword

Open Jenkins:
- http://localhost:8080

Complete the wizard and create a user if prompted.

---

## Step 7 — Remove the container, its associated volume, and the custom image (Cleanup)
Remove the container:
    docker rm -f jenkins-custom

Remove the volume:
    docker volume rm jenkins-home-custom

Remove the custom image:
    docker rmi levelup-jenkins:custom-1

Verification (should show nothing for these):
    docker ps -a | grep jenkins
    docker volume ls | grep jenkins-home-custom
    docker images | grep levelup-jenkins

> If you see “No such container/image/volume”, that confirms the resources are already removed.

---

# Summary
By completing all three tiers, Level Up Solutions gains a repeatable pattern for running Jenkins in a containerized CI/CD environment:

- CLI for quick setup and troubleshooting
- Docker Compose for repeatable orchestration
- Dockerfile + custom image for controlled Jenkins builds and plugin/tooling baselines
