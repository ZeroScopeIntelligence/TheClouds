# Desktop Virtualization: VMware and VirtualBox

This guide introduces two desktop virtualization platforms that can be used to build local learning environments for cloud, networking, Windows Server, Linux, and cybersecurity labs.

## Platforms

### Broadcom VMware Workstation Pro

VMware Workstation Pro runs multiple guest operating systems on a Windows or Linux desktop host. It is useful for creating Windows Server and Linux test machines, taking snapshots, and configuring virtual networks.

- Product information: https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion
- Broadcom support and knowledge base: https://knowledge.broadcom.com/

Check Broadcom's current product documentation, supported host operating systems, download process, and applicable licensing terms before installation or use.

### Oracle VirtualBox

Oracle VirtualBox is a cross-platform desktop virtualization platform for running guest operating systems on supported Windows, macOS, and Linux hosts.

- Official website: https://www.virtualbox.org/
- Downloads: https://www.virtualbox.org/wiki/Downloads
- User manual: https://www.virtualbox.org/manual/

Review the current VirtualBox manual and the separate Extension Pack license before installing optional components.

## Create a Windows Server 2025 VM in VMware Workstation

After installing VMware Workstation on your Windows computer, follow these steps to create a virtual machine for Windows Server 2025.

### Before you begin

1. Download the Windows Server 2025 evaluation ISO from the [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025).
2. On the download page, select the **English (United States) ISO download (64-bit edition)**, or choose another available language if preferred. Follow Microsoft's registration and download steps.
3. Create a folder named `ISO` inside your Windows Documents folder.
4. Save the downloaded Windows Server 2025 ISO in that folder.
5. Make sure your computer has enough free disk space and memory for the virtual machine. A 200 GB virtual disk is a suggested starting point for this lab, not a universal requirement.

> **Evaluation edition:** Microsoft's Evaluation Center states that this evaluation expires after 180 days. It also says evaluation versions must be activated over the internet within the first 10 days after installation to avoid automatic shutdowns. Review Microsoft's current evaluation terms and instructions before using it.

### Create the virtual machine

1. Open **VMware Workstation**.
2. Select **Create a New Virtual Machine**.
3. Choose **Typical (recommended)**, then click **Next**.
4. Select **I will install the operating system later**, then click **Next**.
5. Under Guest Operating System, select **Microsoft Windows**. Choose the closest available Windows Server version if VMware asks you to select a version.
6. For the virtual machine name, enter `winserver2025`.
7. Choose where you want to store the virtual machine files, then click **Next**.
8. Set the maximum disk size. For this lab, **200 GB** is a suggested starting point. Adjust it to fit your available storage and lab requirements.
9. Before selecting **Finish**, click **Customize Hardware**.

### Attach the Windows Server ISO

1. In the Hardware settings, select **CD/DVD** or **New CD/DVD**.
2. Select **Use ISO image file**.
3. Click **Browse**.
4. Open your Documents folder, then open the `ISO` folder.
5. Select the Windows Server 2025 ISO file and confirm the selection.
6. Review your hardware settings, then click **Close**.
7. Click **Finish** to create the virtual machine.

Your Windows Server 2025 virtual machine is now configured and the installation ISO is attached. Power on the VM to start the Windows Server setup process. Follow the installer prompts to install the operating system.

> **Resource tip:** The VM's virtual disk size is not the same as RAM. Allocate memory and CPU cores according to your computer's available resources, and leave enough for Windows to run smoothly.

## Suggested lab use cases

- Build a Windows Server VM for Active Directory Domain Services and DNS practice.
- Create Windows and Linux client VMs to test domain joining and administration.
- Prepare Linux VMs for cloud CLI tools and automation exercises.
- Test PowerShell and shell scripts in disposable guest systems.
- Practice virtual networking, routing, and client/server communication.
- Take snapshots before major changes so you can return to a known-good state.

## Virtual networking basics

Common desktop hypervisors offer network modes such as NAT, bridged networking, and host-only or private networking. Names and behavior vary by platform.

- **NAT:** Allows a guest to use the host's network connection while typically keeping the guest behind address translation.
- **Bridged:** Connects a guest to the same network as the host, subject to the network's policies.
- **Host-only / private:** Creates a network intended for communication between the host and selected guests, depending on platform configuration.

Use an isolated host-only or private network for experiments that do not need internet access. Use NAT when guests need outbound access for updates or downloads. Avoid bridging vulnerable or untrusted test machines onto a production or shared network.

## Planning VM resources

Choose CPU, memory, and storage allocations based on the host's available resources and the guest operating system's requirements. Leave enough resources for the host to remain responsive. Dynamically allocated virtual disks can reduce initial storage use, but they may still grow to their configured maximum.

## Safe lab practices

1. Use licensed and trusted installation media.
2. Keep host operating systems and hypervisor software updated.
3. Use snapshots as short-term rollback points, not as a replacement for backups.
4. Do not store real credentials, personal information, or production data in disposable lab VMs.
5. Keep intentionally vulnerable systems on isolated networks.
6. Do not expose guest management services directly to the public internet.
7. Review each platform's documentation and license terms before use.
8. Shut down and remove lab VMs, virtual disks, snapshots, and networks when they are no longer needed.

## Suggested starter topology

```text
             Desktop Host
                  |
          Virtual Hypervisor
             /         \\
            /           \\
       DC01 (Server)   CLIENT01
       AD DS / DNS     Windows
            \\           /
             \\         /
          Private Lab Network
```

This is a conceptual lab layout. Configure IP addressing, DNS, and network isolation according to the chosen hypervisor and the goals of the exercise.

## Next steps

After building a local VM environment, continue with the cloud-provider labs in this repository. Local virtual machines are useful for learning operating systems and networking, while AWS, Azure, and Google Cloud labs introduce provider-managed infrastructure and identity services.
