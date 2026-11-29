# Application Deployment on Google Cloud

Learn how to deploy and operate web applications, APIs, and containerized workloads on Google Cloud.

## Application hosting options

| Service | Typical use |
| --- | --- |
| Cloud Run | Managed hosting for containerized applications |
| App Engine | Platform for deploying supported application runtimes |
| Google Kubernetes Engine (GKE) | Kubernetes orchestration for container workloads |
| Compute Engine | Run and manage the operating system and application runtime |
| Cloud Functions | Event-driven functions (now part of the Cloud Run functions experience) |

## Suggested labs

| Lab | Exercise | Status |
| --- | --- | --- |
| 01 | Identify application components and deployment requirements | Planned |
| 02 | Deploy a sample web app to App Engine or Cloud Run | Planned |
| 03 | Deploy a containerized application to Cloud Run | Planned |
| 04 | Configure health checks, logs, and basic monitoring | Planned |
| 05 | Review deployment versions and practice a rollback | Planned |

## Deployment checklist

- Keep source code, configuration, and secrets separate.
- Use a dedicated lab service identity with least-privilege access.
- Configure HTTPS and restrict ingress where appropriate.
- Use health checks and review application logs.
- Check hosting, storage, networking, and data-transfer costs.
- Remove lab-created application services and supporting resources after the exercise.

## Official documentation

- [Cloud Run](https://cloud.google.com/run/docs)
- [App Engine](https://cloud.google.com/appengine/docs)
- [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/docs)
- [Cloud Run functions](https://cloud.google.com/run/docs/functions/overview)
