# Docker on Google Cloud

Learn how to build Docker images, store them in Artifact Registry, and understand the Google Cloud services that can run containerized workloads.

## Learning objectives

- Build and run a Docker image locally.
- Understand Artifact Registry.
- Compare Google Cloud container hosting options.
- Apply basic image, identity, networking, and cost controls.

## Google Cloud container services

| Service | Purpose |
| --- | --- |
| Artifact Registry | Store and manage container images and other build artifacts |
| Cloud Run | Run containerized applications on a managed platform |
| Google Kubernetes Engine (GKE) | Managed Kubernetes service |
| Compute Engine | Run containers on virtual machines when direct VM control is needed |

## Suggested labs

| Lab | Exercise | Status |
| --- | --- | --- |
| 01 | Install Docker and run a sample container locally | Planned |
| 02 | Build a small application image using a Dockerfile | Planned |
| 03 | Create an Artifact Registry repository and push a test image | Planned |
| 04 | Deploy a container image to Cloud Run | Planned |
| 05 | Review logs, health, access, and cleanup | Planned |

## Safety and cost

- Use a dedicated lab project and least-privilege IAM permissions.
- Never put credentials in a Dockerfile or image.
- Prefer service identities and short-lived credentials over downloaded service-account keys.
- Do not expose container management interfaces to the public internet.
- Review registry storage, compute, networking, logging, and data-transfer pricing before deploying.
- Delete lab-created services, clusters, repositories, images, and related resources when finished; verify dependencies and billing.

## Official documentation

- [Docker documentation](https://docs.docker.com/)
- [Artifact Registry](https://cloud.google.com/artifact-registry/docs)
- [Cloud Run](https://cloud.google.com/run/docs)
- [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/docs)
