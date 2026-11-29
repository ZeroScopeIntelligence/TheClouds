# Docker and Container Fundamentals

## Overview

Docker is a platform and toolset for building, packaging, and running applications in containers. A container packages an application with its dependencies so it can run consistently across supported environments.

Containers are different from virtual machines: containers share the host operating-system kernel, while virtual machines run their own guest operating systems on a hypervisor.

## Learning objectives

- Explain images, containers, registries, and Dockerfiles.
- Build and run a simple container image.
- Understand ports, environment variables, volumes, and networks.
- Use Docker Compose for multi-container development.
- Apply basic image and container security practices.
- Explain how container images can be deployed to cloud services.

## Core concepts

| Concept | Meaning |
| --- | --- |
| Image | A packaged, read-only template used to create containers |
| Container | A running or stopped instance of an image |
| Dockerfile | Instructions used to build an image |
| Registry | A service that stores and distributes images |
| Volume | Persistent storage mounted into a container |
| Network | Connectivity between containers and other systems |
| Compose | A declarative way to define and run multi-container applications |

## Suggested learning sequence

1. Install Docker Desktop or Docker Engine in an approved local lab environment.
2. Run a trusted sample image and inspect the resulting container.
3. Write a simple Dockerfile for a small sample application.
4. Build an image and run it with a non-privileged configuration.
5. Map an application port and test it locally.
6. Use a volume for data that must persist beyond a container's lifecycle.
7. Define a small multi-container application with Docker Compose.
8. Tag an image and learn how registries are used to store it.

## Security basics

- Use trusted base images and keep them updated.
- Do not put passwords, API keys, or tokens in Dockerfiles or image layers.
- Use environment variables or an approved secret manager for runtime configuration; do not commit secret values.
- Avoid running containers as root when the application does not require it.
- Expose only the ports the application needs.
- Scan images where appropriate and remove unused lab images, containers, networks, and volumes.
- Do not mount sensitive host directories into containers unnecessarily.

## Knowledge check

1. What is the difference between an image and a container?
2. What role does a Dockerfile play?
3. Why might an application need a volume?
4. Why should secrets not be baked into an image?
5. How do containers differ from virtual machines?

## Further reading

- [Docker documentation](https://docs.docker.com/)
- [Docker getting started](https://docs.docker.com/get-started/)
- [Docker Compose](https://docs.docker.com/compose/)
