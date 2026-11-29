# Start Here: Desktop Virtualization

Welcome to the **Desktop Virtualization** learning area in TheClouds. Use this section to create local virtual machines for learning Windows Server, Linux, networking, cloud administration, and cybersecurity fundamentals.

## 1. Choose a virtualization platform

You can use either of these desktop hypervisors:

- **[VMware Workstation Pro](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)** — follow our [VMware Workstation guide](VMware-Workstation.md) to create a Windows Server 2025 virtual machine.
- **[Oracle VirtualBox](https://www.virtualbox.org/)** — use the [official downloads page](https://www.virtualbox.org/wiki/Downloads) and [user manual](https://www.virtualbox.org/manual/) to get started.

Check each platform's current system requirements, installation instructions, and licensing terms before installing it.

## 2. Prepare your installation media

For the Windows Server 2025 lab:

1. Open the [Microsoft Windows Server 2025 Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025).
2. Download the ISO (64-bit edition) and choose your preferred language.
3. Create a folder named `ISO` inside your Windows **Documents** folder.
4. Save the ISO file in that folder.

The VMware guide walks you through attaching this ISO to your new virtual machine.

> **Evaluation note:** The Windows Server 2025 evaluation has a limited evaluation period. Review Microsoft's current evaluation terms and activation requirements on the download page before installing.

## 3. Follow the setup guide

Start with **[VMware Workstation: Windows Server 2025 Lab](VMware-Workstation.md)** if you are using VMware Workstation. It covers creating the VM, choosing its name and disk size, attaching the ISO, and starting Windows Server setup.

## 4. Learn the basics before building more VMs

- **CPU and memory:** Allocate resources based on your host computer's capacity. Leave enough resources for Windows to run smoothly.
- **Virtual disk:** The configured disk size is separate from RAM. A 200 GB virtual disk is a suggested starting point for the Windows Server lab, not a universal requirement.
- **NAT networking:** Lets a VM use the host's network connection for outbound access.
- **Bridged networking:** Connects the VM to the same network as the host, subject to that network's policies.
- **Host-only / private networking:** Provides an isolated network for communication between selected lab systems.

Use an isolated host-only or private network for experiments that do not need internet access. Avoid connecting vulnerable test machines to a production or shared network.

## 5. Continue learning

Once your first VM is running, you can build additional Windows or Linux systems and practice:

- Windows Server administration, Active Directory, and DNS.
- Linux administration and command-line tools.
- IP addressing, subnetting, and virtual networking.
- Cloud command-line tools and automation.
- Snapshots, backups, and safe lab cleanup.

## Lab safety checklist

- Use trusted installation media and keep your host and hypervisor updated.
- Use fictional accounts and test data.
- Do not store personal, confidential, or production information in disposable VMs.
- Keep intentionally vulnerable systems isolated.
- Use snapshots as short-term rollback points, not as a replacement for backups.
- Shut down and remove lab VMs, virtual disks, and snapshots when they are no longer needed.

---

**Ready to begin?** Open the [VMware Workstation guide](VMware-Workstation.md) and create your first Windows Server 2025 VM.
