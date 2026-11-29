# 01 – Introduction to Cloud Computing

## Learning objectives

By the end of this lesson, you should be able to:

- Define cloud computing in your own words.
- Explain how cloud computing differs from owning and operating on-premises infrastructure.
- Identify common cloud characteristics, benefits, and trade-offs.
- Recognize everyday and business uses of cloud services.

## What is cloud computing?

Cloud computing is the on-demand delivery of computing resources over a network. Instead of buying and maintaining every server, storage device, and networking component yourself, you can provision services from a cloud provider and manage them through a web console, command-line interface, API, or automation.

Examples of cloud resources include:

- Virtual machines and application platforms.
- Object, file, and block storage.
- Virtual networks, firewalls, and load balancers.
- Managed databases.
- Identity, security, monitoring, and analytics services.

## Traditional infrastructure vs. cloud computing

| Traditional on-premises | Cloud computing |
| --- | --- |
| Organization purchases and maintains physical hardware. | Provider operates the underlying cloud infrastructure. |
| Capacity planning often requires purchasing hardware in advance. | Resources can often be provisioned and adjusted on demand. |
| Organization manages the data center facilities and hardware. | Provider manages facilities; customer responsibilities depend on the service. |
| Costs include equipment, facilities, power, and maintenance. | Costs depend on service, usage, pricing model, and configuration. |

Cloud does not automatically mean cheaper, safer, or easier. Poor configuration, unused resources, data transfer, and unexpected demand can increase costs or risk.

## Common characteristics

1. **On-demand self-service:** Users can provision supported resources when needed.
2. **Broad network access:** Services are accessible through standard network mechanisms.
3. **Resource pooling:** Providers serve multiple customers using logically separated infrastructure.
4. **Rapid elasticity:** Capacity can often expand or contract as demand changes.
5. **Measured service:** Usage can be monitored and billed according to the service's pricing model.

## Benefits and trade-offs

### Potential benefits

- Faster provisioning and experimentation.
- Access to managed services and global infrastructure.
- Flexible capacity for changing workloads.
- Reduced need to operate physical data-center hardware.
- Automation and repeatable deployments.

### Considerations

- Costs require monitoring and governance.
- Services depend on network connectivity and provider availability.
- Misconfigured identities or network rules can expose resources.
- Moving data or applications between providers can be complex.
- Customers retain responsibilities for their data, identities, and configurations.

## Example: Hosting a website

Imagine a small organization wants to publish a website. It could use cloud services to:

1. Host the website files in object storage or deploy an application to a compute service.
2. Connect the service to a domain name using DNS.
3. Protect traffic with HTTPS.
4. Restrict administrative access through identity and network controls.
5. Monitor availability and application activity.
6. Review usage and costs.

This example combines several cloud concepts that will be explored in later lessons.

## Key terms

| Term | Definition |
| --- | --- |
| Cloud provider | Company that offers cloud services, such as AWS, Microsoft Azure, or Google Cloud. |
| Workload | An application, service, or set of tasks running on infrastructure. |
| Provisioning | Creating and configuring a resource for use. |
| Scalability | Ability to increase or decrease capacity to meet demand. |
| Elasticity | Ability to adjust resources as demand changes, often automatically. |
| On-premises | Infrastructure operated at an organization's own site or data center. |
| Consumption-based pricing | Pricing based on measured usage for a service. |

## Knowledge check

1. What is cloud computing?
2. Name three types of resources a cloud provider can offer.
3. What is one difference between on-premises infrastructure and cloud computing?
4. Does moving to the cloud guarantee lower costs? Explain.
5. Give one example of a workload that could run in the cloud.

<details>
<summary>Answer guide</summary>

1. On-demand delivery of computing resources over a network.
2. Examples include compute, storage, networking, databases, and identity services.
3. On-premises organizations operate their own physical infrastructure, while cloud providers operate the underlying cloud infrastructure.
4. No. Costs depend on usage, configuration, data transfer, service choices, and resource cleanup.
5. Examples include a website, database, application, backup system, or analytics workload.

</details>

## Further reading

- [AWS – What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/)
- [Microsoft Azure – What is cloud computing?](https://azure.microsoft.com/resources/cloud-computing-dictionary/what-is-cloud-computing/)
- [Google Cloud – What is cloud computing?](https://cloud.google.com/learn/what-is-cloud-computing)
