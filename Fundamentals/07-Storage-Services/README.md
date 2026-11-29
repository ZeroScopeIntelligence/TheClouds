# 07 – Storage Services

Cloud storage is commonly grouped into object, block, and file storage.

| Type | How it works | Common use |
| --- | --- | --- |
| Object | Stores data as objects with metadata in a flat namespace or bucket/container structure. | Images, backups, static website assets |
| Block | Provides block devices that can be attached to compute instances. | VM disks and databases |
| File | Provides shared files through a file-system interface. | Shared application files and team directories |

## Important considerations

- Durability and availability are different properties.
- Choose access controls carefully; avoid public access unless explicitly required.
- Consider encryption, versioning, retention, and backup needs.
- Review performance tiers, retrieval charges, and data transfer costs.
- Define lifecycle and deletion policies.

## Provider examples

- AWS: [Amazon S3](https://docs.aws.amazon.com/s3/), [EBS](https://docs.aws.amazon.com/ebs/), [EFS](https://docs.aws.amazon.com/efs/)
- Azure: [Blob Storage](https://learn.microsoft.com/azure/storage/blobs/), [Managed Disks](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview), [Azure Files](https://learn.microsoft.com/azure/storage/files/)
- Google Cloud: [Cloud Storage](https://cloud.google.com/storage/docs), [Persistent Disk](https://cloud.google.com/compute/docs/disks), [Filestore](https://cloud.google.com/filestore/docs)
