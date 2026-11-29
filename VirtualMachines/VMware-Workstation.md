# VMware Workstation: Windows Server 2025 Lab

This walkthrough explains how to create a Windows Server 2025 virtual machine using VMware Workstation on a Windows computer.

## Before you begin

1. Install VMware Workstation on your Windows computer.
2. Download the Windows Server 2025 evaluation ISO from the [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025).
3. On Microsoft's download page, choose the **ISO download (64-bit edition)** and follow the download instructions. Select your preferred language.
4. Create a folder named `ISO` inside your Windows **Documents** folder.
5. Save the downloaded Windows Server 2025 ISO in that folder.
6. Make sure your computer has enough free disk space, memory, and CPU resources for the VM. A 200 GB virtual disk is a suggested starting point for this lab, not a universal requirement.

> **Evaluation edition:** Microsoft's Evaluation Center states that this evaluation expires after 180 days. It also says evaluation versions must be activated over the internet within the first 10 days after installation to avoid automatic shutdowns. Review Microsoft's current evaluation terms and instructions before using it.

## Step 1: Create a new virtual machine

1. Open **VMware Workstation**.
2. Select **Create a New Virtual Machine**.
3. Choose **Typical (recommended)**, then click **Next**.
4. Select **I will install the operating system later**, then click **Next**.
5. Under Guest Operating System, select **Microsoft Windows**. If VMware asks for a version, choose the closest available Windows Server version.
6. For the virtual machine name, enter `winserver2025`.
7. Choose where you want to store the virtual machine files, then click **Next**.
8. Set the maximum disk size. For this lab, **200 GB** is a suggested starting point. Adjust it to fit your available storage and lab requirements.
9. Before selecting **Finish**, click **Customize Hardware**.

## Step 2: Attach the Windows Server ISO

1. In the Hardware settings, select **CD/DVD** or **New CD/DVD**.
2. Select **Use ISO image file**.
3. Click **Browse**.
4. Open your Documents folder, then open the `ISO` folder.
5. Select the Windows Server 2025 ISO file and confirm the selection.
6. Review your hardware settings, then click **Close**.
7. Click **Finish** to create the virtual machine.

## Step 3: Install Windows Server

Your virtual machine is now configured and the installation ISO is attached.

1. Select the new `winserver2025` VM in VMware Workstation.
2. Power on the virtual machine.
3. Follow the Windows Server setup prompts to install the operating system.
4. When setup asks for an edition, choose the edition appropriate for your lab and evaluation needs.
5. Complete the installation and initial configuration.

## Resource tips

- The VM's virtual disk size is not the same as RAM. Configure memory and CPU cores separately.
- Allocate resources according to your computer's available capacity and the guest operating system's requirements. Leave enough resources for Windows to run smoothly on the host.
- A dynamically allocated virtual disk may use less host storage initially, but it can grow up to its configured maximum.
- Take a snapshot after completing a clean installation and basic updates so you have a useful rollback point.

## Safe lab practices

- Use installation media downloaded from Microsoft's official site.
- Keep Windows and VMware Workstation updated.
- Use fictional accounts and test data in the lab.
- Use a host-only or private virtual network for isolated exercises. Use NAT when the VM needs outbound internet access for updates.
- Avoid connecting intentionally vulnerable test systems to a production or shared network.
- Do not expose remote administration services directly to the public internet.
- Remove lab VMs, virtual disks, and snapshots when they are no longer needed.

## Official download

- [Download Windows Server 2025 Evaluation ISO](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025)
- [VMware Workstation product information](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)
