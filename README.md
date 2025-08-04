# DevOps Task 1 – CI/CD Pipeline using GitHub Actions & Docker

This repository contains the completed work for Task 1 of the DevOps Internship.  
The objective of the task was to set up a CI/CD pipeline that automatically builds and deploys a Node.js web application using GitHub Actions and DockerHub.

---

## Tools Used

- GitHub & GitHub Actions
- Docker & DockerHub
- Node.js
- Git

---

## What the Project Does

Every time code is pushed to this repository:

1. GitHub Actions triggers the CI/CD workflow.
2. The workflow checks out the latest code.
3. Installs project dependencies.
4. Runs tests (if any are defined).
5. Builds a Docker image using the Dockerfile.
6. Logs into DockerHub using secure GitHub Secrets.
7. Pushes the Docker image to my DockerHub repository.

This ensures the app is automatically built and deployed without any manual intervention.

---

## Docker Image

You can view the published Docker image here:  
**[ayeshazeenat/nodejs-demo on DockerHub](https://hub.docker.com/r/ayeshazeenat/nodejs-demo)**

Tag: `latest`  
Status: Updated and pushed successfully via GitHub Actions

---

## CI/CD Pipeline Status

[![CI/CD Pipeline](https://github.com/ayeshazeenat96/node-js-sample/actions/workflows/main.yml/badge.svg)](https://github.com/ayeshazeenat96/node-js-sample/actions)

This badge shows the current status of the GitHub Actions pipeline for this project.

---

## GitHub Secrets Used

To secure DockerHub credentials, the following secrets were configured in the GitHub repository:

- `DOCKER_USERNAME` — My DockerHub username
- `DOCKER_PASSWORD` — My DockerHub password or access token

These are referenced securely in the workflow file and are never exposed in the code.

---

## About Me

I'm **Syeda Ayesha Zeenat**, currently working on DevOps-focused internship tasks.  
This project helped me understand how continuous integration and container-based deployment works using real-world tools.

- DockerHub: [ayeshazeenat](https://hub.docker.com/u/ayeshazeenat)
- GitHub: [ayeshazeenat96](https://github.com/ayeshazeenat96)
