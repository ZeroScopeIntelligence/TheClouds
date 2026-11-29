# 13 – High Availability and Scalability

## High availability

High availability aims to keep a service accessible despite failures. Common techniques include redundancy, health checks, load balancing, and deployment across fault-isolated locations.

## Scalability

Scalability is the ability to handle increased or decreased workload demand.

- **Vertical scaling:** Increase or decrease the capacity of an individual resource.
- **Horizontal scaling:** Add or remove resource instances.
- **Autoscaling:** Adjust capacity automatically according to defined conditions or demand.

## Important distinctions

- Availability is not the same as backup.
- Redundancy does not eliminate every failure mode.
- Autoscaling needs limits, monitoring, and cost controls.
- Multi-zone or multi-region designs add complexity and may add cost.

## Design questions

1. What level of downtime can the workload tolerate?
2. Which components are single points of failure?
3. How will health be measured?
4. How will capacity change as demand changes?
5. How will failover be tested?

## Further reading

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Azure reliability documentation](https://learn.microsoft.com/azure/reliability/)
- [Google Cloud architecture framework](https://cloud.google.com/architecture/framework)
