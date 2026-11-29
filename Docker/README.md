# Docker on AWS

Learn how to build and run containerized applications and understand the AWS services used to store and deploy container images.

## Learning objectives

- Build and run a Docker image locally.
- Understand Amazon Elastic Container Registry (ECR).
- Explain options for running containers on AWS.
- Apply basic image, identity, networking, and cost controls.

## AWS container services

| Service | Purpose |
| --- | --- |
| Amazon ECR | Managed registry for container images |
| Amazon ECS | Managed container orchestration |
| AWS Fargate | Serverless compute option for supported ECS and EKS workloads |
| Amazon EKS | Managed Kubernetes service |

## Suggested labs

| Lab | Exercise | Status |
| --- | --- | --- |
| 01 | Install Docker and run a sample container locally | Planned |
| 02 | Build a small application image using a Dockerfile | Planned |
| 03 | Create an ECR repository and push a test image | Planned |
| 04 | Deploy a container using an introductory ECS/Fargate workflow | Planned |
| 05 | Review logs, health, access, and cleanup | Planned |

## Safety and cost

- Use a dedicated lab account and least-privilege IAM permissions.
- Never put credentials in a Dockerfile or image.
- Use a private registry for non-public images.
- Do not expose container management interfaces to the public internet.
- Review ECR storage, compute, networking, logging, and data-transfer pricing before deploying.
- Delete lab-created services, tasks, clusters, repositories, images, and related resources when finished; verify dependencies and billing.

## Official documentation

- [Docker documentation](https://docs.docker.com/)
- [Amazon ECR](https://docs.aws.amazon.com/ecr/)
- [Amazon ECS](https://docs.aws.amazon.com/ecs/)
- [AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/userguide/what-is-fargate.html)
- [Amazon EKS](https://docs.aws.amazon.com/eks/)
