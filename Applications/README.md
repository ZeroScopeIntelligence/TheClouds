# Application Deployment on Microsoft Azure

Learn how to deploy and operate applications on Azure, including web applications, APIs, and containerized workloads.

## Application hosting options

| Service | Typical use |
| --- | --- |
| Azure App Service | Managed hosting for web apps and APIs |
| Azure Container Apps | Managed hosting for containerized applications |
| Azure Kubernetes Service (AKS) | Kubernetes orchestration for container workloads |
| Azure Virtual Machines | Run and manage the operating system and application runtime |
| Azure Functions | Event-driven serverless functions |

## Suggested labs

| Lab | Exercise | Status |
| --- | --- | --- |
| 01 | Identify application components and deployment requirements | Planned |
| 02 | Deploy a sample web app to Azure App Service | Planned |
| 03 | Deploy a containerized application to Azure Container Apps | Planned |
| 04 | Configure health checks, logs, and basic monitoring | Planned |
| 05 | Review deployment versions and practice a rollback | Planned |

## Deployment checklist

- Keep source code, configuration, and secrets separate.
- Use a dedicated lab identity with least-privilege access.
- Configure HTTPS and restrict inbound network access.
- Use health checks and review application logs.
- Check hosting, storage, networking, and data-transfer costs.
- Remove lab-created application services and supporting resources after the exercise.

## Official documentation

- [Azure App Service](https://learn.microsoft.com/azure/app-service/)
- [Azure Container Apps](https://learn.microsoft.com/azure/container-apps/)
- [Azure Kubernetes Service](https://learn.microsoft.com/azure/aks/)
- [Azure Functions](https://learn.microsoft.com/azure/azure-functions/)
