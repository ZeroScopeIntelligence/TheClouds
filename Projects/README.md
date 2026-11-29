# Cloud Projects and Estimated Costs

Welcome to the **Cloud Projects** section of TheClouds. These projects are designed to help you practice containers, application hosting, website deployment, security monitoring, AI integrations, and cloud infrastructure.

The cost labels below describe the expected software or starter-lab cost. They are not guarantees that every deployment will remain free. Cloud providers can charge for compute, storage, networking, public IP addresses, data transfer, managed services, and usage beyond free quotas.

## Project cost overview

| Project | What You Will Build | Estimated Starter Cost |
| --- | --- | --- |
| [Docker Container Lab](#1-docker-container-lab) | Build images, run containers, and use Docker Compose | **Free** when run locally |
| [Deploy Your Own Application](#2-deploy-your-own-application) | Package and deploy an application using containers | **Free** locally; hosting may cost extra |
| [Deploy Your Own Website](#3-deploy-your-own-website) | Publish a static website using a free hosting option | **Free** with a suitable free host; custom domain may cost extra |
| [Wazuh SIEM Home Lab](#4-wazuh-siem-home-lab) | Collect and review security events using Wazuh | **Free** software; infrastructure may cost extra |
| [AI-Powered Projects](#5-ai-powered-projects) | Build an application that connects to an AI model or API | **Paid** when using paid APIs; local models may be free to run |
| [Serverless Function and API](#6-serverless-function-and-api) | Build and publish a small serverless endpoint | **Free-tier / usage-based** |
| [Infrastructure as Code](#7-infrastructure-as-code) | Provision and manage lab infrastructure using code | **Tools are free**; deployed resources may cost extra |
| [Cloud Monitoring Dashboard](#8-cloud-monitoring-dashboard) | Collect metrics and create a monitoring dashboard | **Free locally**; managed hosting or cloud resources may cost extra |

## Understanding the cost labels

- **Free:** The project can be completed using free software on hardware you already have, without purchasing a hosted service.
- **Free-tier / usage-based:** A provider may offer a free allowance, but charges can apply when usage exceeds its limits or when a resource is not covered.
- **Paid:** The project normally uses a paid API, hosted service, or other metered resource. A local alternative may reduce or eliminate service fees.

Always check the current provider pricing page before creating resources. Free tiers, quotas, eligibility, and regional availability can change. Set billing alerts where available, monitor usage, and remove resources when finished. Alerts are not necessarily spending caps.

---

## 1. Docker Container Lab

<badge>Free locally</badge>

**Goal:** Learn how to package and run applications in containers.

### What you will build

- Install Docker Engine or Docker Desktop.
- Pull and run a public container image.
- Build a custom image using a Dockerfile.
- Map container ports to your local machine.
- Store persistent data using volumes.
- Use Docker Compose to run a multi-container application.

### Skills you will practice

- Images and containers.
- Dockerfiles and image builds.
- Port mapping and container networking.
- Volumes and persistent storage.
- Container logs and troubleshooting.

**Estimated cost:** $0 when using free Docker tooling on a computer you already own. A cloud VM or paid container service would add infrastructure costs.

## 2. Deploy Your Own Application

<badge>Free locally</badge>

**Goal:** Take an application you created and make it available to users.

### What you will build

- Choose a small application, such as a Python, Java, or Node.js project.
- Prepare its runtime configuration.
- Build a Docker image for the application.
- Run and test it locally.
- Optionally publish the image to a container registry.
- Deploy it to a hosting platform or cloud compute service.

### Skills you will practice

- Application configuration and environment variables.
- Container builds and deployment.
- Application ports and networking.
- Logs, health checks, and troubleshooting.
- Keeping secrets out of source code and GitHub.

**Estimated cost:** $0 for a local deployment using free tools. A public cloud deployment may incur charges for compute, storage, registry usage, networking, or data transfer. Never assume a hosted service is free without checking its pricing and quotas.

## 3. Deploy Your Own Website

<badge>Free option available</badge>

**Goal:** Publish a website and make it accessible through a public URL.

### What you will build

- Create a basic HTML, CSS, and JavaScript website.
- Organize the website source in a Git repository.
- Publish the site using a static hosting service with a free plan, such as GitHub Pages when the repository and site meet its current requirements.
- Test the site on desktop and mobile.
- Optionally connect a custom domain.

### Skills you will practice

- HTML, CSS, and JavaScript.
- Git and GitHub.
- Static website hosting.
- DNS and domain basics.
- Deployment workflows.

**Estimated cost:** $0 using an eligible free static hosting option and the provider's included URL. A custom domain usually costs extra, and other hosting choices may have usage limits or charges.

## 4. Wazuh SIEM Home Lab

<badge>Free software</badge>

**Goal:** Build a security monitoring environment and review events from systems you own or are authorized to monitor.

### What you will build

- Install Wazuh using its official installation documentation.
- Set up the Wazuh server components and web interface.
- Connect one or more lab endpoints using Wazuh agents.
- Review endpoint and security events.
- Explore dashboards, alerts, and basic detection rules.

### Skills you will practice

- SIEM concepts and security event monitoring.
- Agent and server architecture.
- Log collection and analysis.
- Alert review and investigation.
- Basic security monitoring workflows.

**Estimated cost:** Wazuh is open-source software and can be used without a software license fee. Running it on a local lab computer can cost $0 beyond hardware and electricity you already use. Hosting it on a cloud VM, or adding paid storage and networking, can create charges.

Use only lab devices and systems you are authorized to monitor. Keep the management interface private and protected.

Official documentation: https://documentation.wazuh.com/

## 5. AI-Powered Projects

<badge color="warning">Paid API use</badge>

**Goal:** Build an application that uses an AI model to answer questions, summarize information, or assist with a specific workflow.

### Project ideas

- AI-powered documentation assistant.
- Chatbot for a sample website.
- Application log summarizer.
- Cloud resource explanation assistant.
- AI assistant that summarizes authorized lab security findings.

### What you will build

- Create a small application with a clear purpose.
- Connect to an AI provider API or a locally hosted model.
- Store API keys outside source code using environment variables or a secrets manager.
- Add input validation, error handling, and usage limits.
- Track API usage and costs.

### Skills you will practice

- API integration and authentication.
- Prompt and response handling.
- Application architecture.
- Usage monitoring and cost controls.
- Privacy and safe handling of data.

**Estimated cost:** Paid APIs generally charge based on the model and usage. A local model may avoid API charges, but still uses your computer's hardware and electricity. Check the provider's current pricing before making API calls. Do not submit passwords, private keys, personal information, or confidential data to an AI service.

## 6. Serverless Function and API

<badge>Free-tier / usage-based</badge>

**Goal:** Create a small API endpoint that runs in response to a request without managing a full-time server.

### What you will build

- Write a simple function, such as a status endpoint or text-processing API.
- Deploy it using a serverless platform.
- Configure an HTTP trigger or API gateway.
- Test requests and responses.
- Review invocation logs and usage metrics.
- Remove the function and related resources after the lab.

### Skills you will practice

- Serverless computing.
- HTTP methods and API basics.
- Function configuration and environment variables.
- Logging and monitoring.
- Usage limits and cost awareness.

**Estimated cost:** Some providers offer free allowances, but limits and eligibility vary. API gateways, requests, execution time, networking, and related services may be billable. Check pricing before deployment.

## 7. Infrastructure as Code

<badge>Free tools; resources may cost</badge>

**Goal:** Define and deploy repeatable infrastructure using configuration files.

### What you will build

- Choose a tool such as OpenTofu, Terraform, or provider-native templates.
- Define a small lab network or virtual machine configuration.
- Review the proposed changes before applying them.
- Deploy only the resources required for the exercise.
- Update the configuration and observe the changes.
- Destroy lab-created resources when finished.

### Skills you will practice

- Infrastructure as Code concepts.
- Variables and configuration files.
- Resource dependencies.
- Change review and repeatable deployments.
- State management and cleanup.

**Estimated cost:** The tools can be used without a software license fee, but the cloud resources they create may be billable. Start with a small lab and review the plan before applying changes.

## 8. Cloud Monitoring Dashboard

<badge>Free locally</badge>

**Goal:** Collect system metrics and display them in a dashboard.

### What you will build

- Run a local monitoring stack using open-source tools such as Prometheus and Grafana.
- Collect metrics from a test system.
- Create a dashboard showing CPU, memory, disk, and service health.
- Configure a basic alert for a test condition.
- Review metrics and logs during a controlled lab exercise.

### Skills you will practice

- Metrics and observability.
- Dashboards and visualization.
- Alerting concepts.
- Monitoring agents and exporters.
- Troubleshooting system performance.

**Estimated cost:** $0 when running the open-source tools locally on existing hardware. Hosted monitoring platforms, cloud VMs, storage, and data ingestion may incur charges.

---

## Recommended project order

For a gradual learning path, work through the projects in this order:

1. **Docker Container Lab** — learn the basics of containers.
2. **Deploy Your Own Application** — package and run an application.
3. **Deploy Your Own Website** — publish a website.
4. **Wazuh SIEM Home Lab** — build a security monitoring environment.
5. **Cloud Monitoring Dashboard** — learn metrics, dashboards, and alerts.
6. **Serverless Function and API** — explore managed cloud execution.
7. **Infrastructure as Code** — automate repeatable infrastructure.
8. **AI-Powered Projects** — integrate an AI model or API after learning application deployment and API basics.

## Cost and cleanup checklist

Before starting a project:

- Check the current pricing page for the provider and services you plan to use.
- Identify which resources are free, free-tier, or usage-based.
- Set a budget or billing alert where available. Remember that alerts may not stop spending.
- Use a dedicated lab environment and test data.
- Keep API keys and credentials out of GitHub.
- Review resources while the project is running.
- Delete lab-created cloud resources and revoke temporary credentials when finished.
- Check the billing dashboard after cleanup for any remaining usage or charges.

See the repository's [Lab Cleanup Guide](../LAB-CLEANUP-GUIDE.md) for additional guidance.

---

**Keep learning:** Build locally first when possible, then move the project to a cloud provider when you are ready to practice cloud deployment.
