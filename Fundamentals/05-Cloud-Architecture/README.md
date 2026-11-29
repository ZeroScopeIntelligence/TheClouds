# 05 – Cloud Architecture

## Core concepts

Cloud providers operate globally distributed infrastructure. The names and exact design differ by provider, but common concepts include:

- **Region:** A geographic area containing cloud infrastructure.
- **Availability zone:** An isolated location or group of data centers within a region, designed to improve fault isolation.
- **Edge location / point of presence:** Infrastructure closer to users that can support content delivery and other edge services.
- **Data center:** A physical facility containing compute, storage, networking, power, and cooling systems.

## Why regions and zones matter

Selecting a region can affect latency, data residency, available services, resilience design, and cost. Deploying across multiple availability zones can reduce the impact of a failure in one zone, but does not automatically make an application highly available.

## Architecture planning checklist

- Select a region based on user location, requirements, and service availability.
- Check data residency and regulatory requirements.
- Identify dependencies and potential single points of failure.
- Plan backups and recovery separately from availability.
- Review inter-zone and cross-region data transfer costs.
- Verify the provider's current terminology and service design.

## Provider documentation

- [AWS global infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [Azure geographies](https://azure.microsoft.com/explore/global-infrastructure/geographies/)
- [Google Cloud locations](https://cloud.google.com/about/locations)
