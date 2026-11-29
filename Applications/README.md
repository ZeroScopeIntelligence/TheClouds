# Application Deployment on AWS

Learn the basic process of deploying and operating applications on AWS, from a small web application to a containerized workload.

## Application hosting options

| Service | Typical use |
| --- | --- |
| AWS Elastic Beanstalk | Deploy and manage web applications on supported platforms |
| AWS App Runner | Deploy web applications and APIs from source or container images |
| Amazon ECS with Fargate | Run containerized applications without managing EC2 container hosts |
| Amazon EC2 | Manage the virtual machine and application runtime directly |
| AWS Lambda | Run event-driven functions without managing servers |

## Suggested labs

| Lab | Exercise | Status |
| --- | --- | --- |
| 01 | Identify application components and deployment requirements | Planned |
| 02 | Deploy a small sample web application using a managed service | Planned |
| 03 | Deploy a container image to a managed container service | Planned |
| 04 | Configure health checks, logs, and basic monitoring | Planned |
| 05 | Review deployment versions and practice a rollback | Planned |

## Deployment checklist

- Keep source code, configuration, and secrets separate.
- Use a dedicated lab role with only the permissions required.
- Configure HTTPS and restrict inbound network access.
- Use health checks and review application logs.
- Check service, storage, networking, and data-transfer costs.
- Remove lab-created application services and supporting resources after the exercise.

## Official documentation

- [AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/)
- [AWS App Runner](https://docs.aws.amazon.com/apprunner/)
- [Amazon ECS](https://docs.aws.amazon.com/ecs/)
- [AWS Lambda](https://docs.aws.amazon.com/lambda/)
