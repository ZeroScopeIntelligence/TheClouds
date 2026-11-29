# Application Deployment Fundamentals

## Overview

Application deployment is the process of making software available in an environment where users or other systems can access it. Applications may run directly on virtual machines, in containers, or on managed application platforms.

This lesson introduces the deployment lifecycle and the choices involved in publishing and operating an application in the cloud.

## Learning objectives

- Describe the basic components of a web application.
- Explain the difference between application code, runtime, configuration, and data.
- Compare VM-based, container-based, and managed application hosting.
- Understand development, testing, staging, and production environments.
- Identify basic deployment, availability, monitoring, and rollback practices.

## Application components

A typical web application may include:

- **Frontend:** The user interface delivered to a browser or client.
- **Backend:** Application logic and APIs.
- **Runtime:** The environment used to execute the application, such as Python, Java, or Node.js.
- **Database:** Persistent application data.
- **Configuration:** Environment-specific settings such as endpoints and feature flags.
- **Secrets:** Credentials and sensitive values that must be stored separately from source code.
- **Observability:** Logs, metrics, traces, and alerts used to understand application health.

## Common hosting approaches

| Approach | Description | Considerations |
| --- | --- | --- |
| Virtual machine | Install and operate the application on a VM | More operating-system administration |
| Container platform | Package the application into an image and run containers | Requires image, runtime, and orchestration knowledge |
| Managed application platform | Provider manages much of the runtime and infrastructure | Less infrastructure maintenance, but service-specific limits and pricing |
| Kubernetes | Orchestrate containerized workloads across a cluster | Powerful, but adds operational complexity and cost |

## Deployment lifecycle

1. Develop the application and store source code in version control.
2. Build and test the application in a development environment.
3. Package the application, often as a container image.
4. Store build artifacts in a controlled registry or artifact repository.
5. Deploy to a test or staging environment.
6. Validate application behavior, access controls, and configuration.
7. Promote a known version to the intended environment.
8. Monitor health and performance; roll back when a deployment is unhealthy.

## Deployment and security practices

- Keep development, test, and production environments separate.
- Use least-privilege identities for deployments and runtime access.
- Store secrets in an approved secret manager, not source code or container images.
- Use HTTPS for application traffic.
- Validate input and apply appropriate authentication and authorization.
- Keep dependencies and base images updated.
- Log deployment activity and monitor application health.
- Use health checks and a documented rollback plan.
- Review hosting, storage, network, logging, and data-transfer costs before deployment.

## Knowledge check

1. What is the purpose of a staging environment?
2. Why should application secrets be stored separately from source code?
3. When might managed application hosting be preferable to a VM?
4. What is a rollback?
5. Which application components may continue to incur charges after an application is stopped?

## Further reading

- [AWS application hosting](https://aws.amazon.com/products/compute/)
- [Azure App Service](https://learn.microsoft.com/azure/app-service/)
- [Google Cloud Run](https://cloud.google.com/run/docs)
- [The Twelve-Factor App](https://12factor.net/)
