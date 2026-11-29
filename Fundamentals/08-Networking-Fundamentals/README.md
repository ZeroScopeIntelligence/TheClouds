# 08 – Networking Fundamentals

Cloud networking connects workloads and controls how traffic moves between resources and users.

## Core concepts

- **Virtual network:** An isolated logical network, such as a VPC or VNet.
- **Subnet:** A smaller IP network within a virtual network.
- **Route table:** Rules that determine where network traffic is forwarded.
- **Internet gateway / public connectivity:** A mechanism for connecting supported resources to the internet.
- **Firewall rules:** Controls that allow or deny network traffic.
- **DNS:** Translates domain names into network records such as IP addresses.
- **Load balancer:** Distributes traffic across multiple targets.

## Provider terminology

| Concept | AWS | Azure | Google Cloud |
| --- | --- | --- | --- |
| Virtual network | VPC | Virtual Network (VNet) | VPC network |
| Network segment | Subnet | Subnet | Subnet |
| Instance-level traffic control | Security Group | Network Security Group | Firewall rules |
| Traffic distribution | Elastic Load Balancing | Azure Load Balancer / Application Gateway | Cloud Load Balancing |

## Safe design principles

- Use private subnets for resources that do not need direct internet exposure.
- Allow only required ports and source ranges.
- Avoid exposing administrative services to the entire internet.
- Use private connectivity and VPN options where appropriate.
- Document IP ranges and routing to prevent overlap.
- Log and review network activity.

## Further reading

- [AWS VPC documentation](https://docs.aws.amazon.com/vpc/)
- [Azure Virtual Network documentation](https://learn.microsoft.com/azure/virtual-network/)
- [Google Cloud VPC documentation](https://cloud.google.com/vpc/docs)
