# DevOps Capstone Project

A simple static website containerized with Docker and automated using GitHub Actions and Jenkins.

## What this project does
This project serves a simple HTML page using an nginx web server running inside a Docker container. GitHub Actions checks that the Docker image builds on every push, and Jenkins builds and deploys the container automatically.

## How to run locally

1. Clone the repository:

        git clone https://github.com/ahsannawaztajjal/devops-capstone-AHSAN.git
        cd devops-capstone-AHSAN

2. Build the Docker image:

        docker build -t devops-capstone:1.0 .

3. Run the container:

        docker run -d -p 8080:80 --name capstone devops-capstone:1.0

4. Open http://localhost:8080 in your browser.

## Tools used
Git, GitHub, Linux, Docker, GitHub Actions, Jenkins

## Author
Ahsan
