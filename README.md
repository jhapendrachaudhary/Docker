# Docker Basics - Practical Examples

This repository contains hands-on Docker examples for beginners learning containerization.

## What’s Included

- `Dockerfile` – Simple example to build a custom image
- `docker-compose.yml` – Multi-container setup (e.g., app + database)
- Sample scripts to run and manage containers

>  Replace this list with your actual files!

##  Prerequisites

Make sure you have **Docker** installed:

- [Install Docker Desktop](https://www.docker.com/products/docker-desktop) (Windows/macOS)
- Or install Docker Engine on Linux:
  ```bash
  sudo apt install docker.io
  sudo systemctl start docker
  sudo usermod -aG docker $USER  # (log out & back in aftUse Docker Compose (if applicable)er this)

  docker --version

## How to Use
Build and Run a Container

# Build the image
docker build -t my-app .

# Run the container
docker run -d -p 8080:80 --name my-running-app my-app

Use Docker Compose (if applicable)
docker-compose up -d
or
docker compose up -d

docker ps 

## Stop & Remove
docker stop my-running-app
docker rm my-running-app

## Key Concepts Practiced
- Writing a Dockerfile
- Image vs. container
- Port mapping (-p)
- Environment variables
- Persistent volumes (if used)
- Networking with docker-compose
