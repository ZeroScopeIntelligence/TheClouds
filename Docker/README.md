# Docker on Microsoft Azure

Learn how to build container images with Docker, store them in Azure Container Registry (ACR), and understand the Azure services that can run containers.

## Learning objectives

- Build and run a Docker image locally.
- Understand Azure Container Registry.
- Compare Azure container hosting options.
- Apply basic image, identity, networking, and cost controls.

## Azure container services

| Service | Purpose |
| --- | --- |
| Azure Container Registry (ACR) | Private registry for container images |
| Azure Container Apps | Managed platform for containerized applications |
| Azure Kubernetes Service (AKS) | Managed Kubernetes service |
| Azure Container Instances (ACI) | Run containers without managing VMs |

## Suggested labs

| Lab | Exercise | Status |
| --- | --- | --- |
| 01 | Install Docker and run a sample container locally | Planned |
| 02 | Build a small application image using a Dockerfile | Planned |
| 03 | Create an ACR registry and push a test image | Planned |
| 04 | Deploy a container to Azure Container Apps | Planned |
| 05 | Review logs, health, access, and cleanup | Planned |

## Safety and cost

- Use a dedicated lab subscription and least-privilege identity.
- Never put credentials in a Dockerfile or image.
- Prefer managed identity for registry and service access where supported.
- Do not expose container management interfaces to the public internet.
- Review registry storage, compute, networking, logging, and data-transfer pricing before deploying.
- Delete lab-created apps, environments, registries, images, and related resources when finished; verify dependencies and billing.

## Official documentation

- [Docker documentation](https://docs.docker.com/)
- [Azure Container Registry](https://learn.microsoft.com/azure/container-registry/)
- [Azure Container Apps](https://learn.microsoft.com/azure/container-apps/)
- [Azure Kubernetes Service](https://learn.microsoft.com/azure/aks/)
- [Azure Container Instances](https://learn.microsoft.com/azure/container-instances/)
