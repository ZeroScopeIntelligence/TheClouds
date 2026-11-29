# 02 – Cloud Service Models

## Learning objectives

By the end of this lesson, you should be able to:

- Explain Infrastructure as a Service (IaaS), Platform as a Service (PaaS), and Software as a Service (SaaS).
- Compare what the provider manages with what the customer manages.
- Describe serverless computing and how it relates to cloud service models.
- Choose a suitable service model for a basic scenario.

## What are cloud service models?

Cloud service models describe how much of the technology stack is managed by the cloud provider and how much remains the customer's responsibility.

The three common foundational models are IaaS, PaaS, and SaaS.

## 1. Infrastructure as a Service (IaaS)

IaaS provides fundamental computing resources such as virtual machines, storage, and virtual networking.

**Customer typically manages:**
- Operating system configuration and updates.
- Installed applications and runtime components.
- Data, identities, and access permissions.
- Workload-level security configuration.

**Provider typically manages:**
- Physical data centers and hardware.
- Physical networking and storage infrastructure.
- Virtualization layer and underlying cloud infrastructure.

**Example:** A team provisions a virtual machine, installs an operating system, configures a web server, and deploys an application.

## 2. Platform as a Service (PaaS)

PaaS provides a managed application platform. Developers focus more on application code and data while the provider manages much of the underlying operating system and platform.

**Customer typically manages:**
- Application code and configuration.
- Data and access permissions.
- Application-level security and deployment settings.

**Provider typically manages:**
- Physical infrastructure.
- Operating system and managed runtime components.
- Much of the platform maintenance and scaling, depending on the service.

**Example:** A developer deploys a web application to a managed application hosting platform without administering the underlying virtual machine.

## 3. Software as a Service (SaaS)

SaaS delivers a complete application over the internet. Customers use the software while the provider operates the application and its underlying platform.

**Customer typically manages:**
- User accounts and access.
- Data they enter or store.
- Available application settings and security options.

**Provider typically manages:**
- Application hosting and maintenance.
- Operating systems and infrastructure.
- Application updates and service availability, according to the service agreement.

**Example:** An organization uses a web-based email or collaboration application.

## Comparison

| Area | IaaS | PaaS | SaaS |
| --- | --- | --- | --- |
| Physical infrastructure | Provider | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| Operating system | Customer | Provider | Provider |
| Runtime/platform | Customer | Provider | Provider |
| Application | Customer | Customer | Provider |
| Data and access configuration | Customer responsibility | Customer responsibility | Shared according to service and configuration |
| Management effort | Generally higher | Moderate | Generally lower |

The exact responsibility boundary varies by provider and service. Always consult the service's shared-responsibility documentation.

## Where does serverless fit?

Serverless is a cloud execution model in which the provider manages server provisioning and much of the infrastructure operations. Developers focus on code, events, and configuration. It does not mean servers do not exist.

Serverless offerings can include:
- Function-as-a-Service (FaaS), where code runs in response to events.
- Managed databases and storage.
- Event-driven application services.

**Example:** A function processes an uploaded file when a storage event occurs.

## Choosing a model

| Scenario | Possible fit | Why |
| --- | --- | --- |
| Need control over an operating system and installed software | IaaS | You manage the virtual machine and OS. |
| Want to deploy application code without managing the OS | PaaS | Provider manages much of the application platform. |
| Need a ready-to-use email or collaboration application | SaaS | The complete application is provided. |
| Need code to run when an event occurs | Serverless | Execution is triggered by events and infrastructure is provider-managed. |

## Knowledge check

1. What does IaaS provide?
2. Which model generally lets developers focus on application code without managing the operating system?
3. Give an example of SaaS.
4. Does serverless mean that no servers exist?
5. In an IaaS virtual machine, who is generally responsible for operating system updates?

<details>
<summary>Answer guide</summary>

1. Virtualized infrastructure such as compute, storage, and networking.
2. PaaS.
3. A web-based email or collaboration application.
4. No. Servers exist, but the provider manages the underlying infrastructure.
5. The customer, in the typical IaaS responsibility model.

</details>

## Further reading

- [AWS – Cloud computing types](https://aws.amazon.com/types-of-cloud-computing/)
- [Microsoft Azure – Shared responsibility in the cloud](https://learn.microsoft.com/azure/security/fundamentals/shared-responsibility)
- [Google Cloud – Cloud computing overview](https://cloud.google.com/learn/what-is-cloud-computing)
