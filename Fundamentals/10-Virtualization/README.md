# 10 – Virtualization

Virtualization uses software to create logical versions of computing resources on physical hardware.

## Virtual machines

A virtual machine (VM) behaves like a computer with virtual CPU, memory, storage, and network interfaces. It runs its own operating system.

## Hypervisors

A hypervisor creates and manages virtual machines.

- **Type 1:** Runs directly on host hardware.
- **Type 2:** Runs as an application on a host operating system.

## Containers

Containers package an application and its dependencies while sharing the host operating system kernel. They are generally lighter than full virtual machines, but provide a different isolation model.

## Comparison

| Feature | Virtual machine | Container |
| --- | --- | --- |
| Operating system | Each VM has its own guest OS | Shares host kernel |
| Typical footprint | Usually larger | Usually smaller |
| Isolation | Virtualized hardware boundary | OS-level isolation |
| Common use | Full OS environments | Portable application workloads |

## Further reading

- [Microsoft – What is virtualization?](https://azure.microsoft.com/resources/cloud-computing-dictionary/what-is-virtualization/)
- [Docker – What is a container?](https://www.docker.com/resources/what-container/)
