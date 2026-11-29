# 14 – Backup and Disaster Recovery

Backup and disaster recovery help protect data and restore services after accidental deletion, corruption, outages, or other disruptive events.

## Key concepts

- **Backup:** A recoverable copy of data or configuration.
- **Restore:** Recovering data or systems from a backup.
- **Disaster recovery (DR):** Plans and processes for restoring technology services after a major disruption.
- **Recovery Point Objective (RPO):** The maximum targeted amount of data loss measured in time.
- **Recovery Time Objective (RTO):** The target time to restore a service after disruption.

## Good practices

- Identify critical data and workloads.
- Define RPO and RTO with business stakeholders.
- Protect backups with access controls and encryption.
- Keep appropriate copies isolated from the systems they protect.
- Test restoration regularly; an untested backup may not be usable.
- Document dependencies and recovery steps.
- Review retention, storage, and restore costs.

## Further reading

- [AWS Backup documentation](https://docs.aws.amazon.com/aws-backup/)
- [Azure Backup documentation](https://learn.microsoft.com/azure/backup/)
- [Google Cloud backup and recovery](https://cloud.google.com/architecture/dr-scenarios-planning-guide)
