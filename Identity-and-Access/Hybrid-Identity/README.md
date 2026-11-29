# Hybrid Identity: Active Directory to Microsoft Entra ID

This lab connects a local Windows Server Active Directory Domain Services (AD DS) environment running in VMware Workstation to Microsoft Entra ID using **Microsoft Entra Connect Sync**.

Microsoft Entra Connect Sync is the synchronization tool that bridges an on-premises AD DS directory and a Microsoft Entra tenant. It is not a remote-desktop connector and it does not turn the VMware VM into an Azure VM.

> **Lab scope:** Use a dedicated test tenant, fictional test identities, and a domain you own and are authorized to verify. Do not connect a school, employer, family, or production directory without the directory owner's explicit approval. Follow account age, tenant, identity-verification, and licensing requirements; do not bypass them.

## What you will build

    Internet (outbound only)
             |
       VMware NAT network
             |
      +------+----------------+
      |                       |
    DC01                    SYNC01
    Windows Server          Windows Server
    AD DS + DNS              Domain-joined member server
      |                      Entra Connect Sync
      +----------+------------+
                 |
          Microsoft Entra ID
          Dedicated test tenant

- **DC01:** Hosts the lab Active Directory domain and DNS.
- **SYNC01:** A separate, domain-joined Windows Server VM that runs Microsoft Entra Connect Sync.
- **Microsoft Entra ID:** The cloud identity directory that receives synchronized test users and groups.

For a small lab, use a single AD DS forest. Microsoft recommends Windows Server 2025 or Windows Server 2022 for the Connect Sync server. The server must be domain-joined and have a full Desktop Experience (GUI); Server Core is not supported for this installation. Review the current Microsoft prerequisites before building the VM.

## Learning objectives

By the end of the lab, you should be able to:

- Explain the difference between on-premises AD DS and Microsoft Entra ID.
- Configure a Windows Server domain controller and DNS in VMware.
- Join a separate Windows Server VM to the domain.
- Prepare a dedicated Microsoft Entra test tenant and verified domain.
- Install and configure Microsoft Entra Connect Sync.
- Synchronize selected test identities and verify the result.
- Review synchronization status and safely remove the lab configuration.

## Prerequisites

- Completed the [VMware Workstation: Windows Server 2025 Lab](https://github.com/ZeroScopeIntelligence/TheClouds/blob/main/VirtualMachines/VMware-Workstation.md).
- A supported Windows Server installation for DC01 and SYNC01. Check Microsoft's current lifecycle and support guidance before choosing an OS version.
- VMware Workstation with enough host resources to run the VMs.
- A private VMware NAT network shared by both VMs. Avoid bridged networking for this exercise.
- A dedicated Microsoft Entra tenant that you are authorized to administer.
- A custom domain that you own and can verify in that tenant. Do not connect identities until the domain and tenant prerequisites are satisfied.
- Authorized administrative access for the lab only.

## Lab 1: Build the local Active Directory environment

1. Create the DC01 Windows Server VM in VMware Workstation.
2. Connect it to a private VMware NAT network. The VM needs outbound internet only when downloading updates; it does not need any inbound internet exposure.
3. Assign DC01 a static private IP address appropriate for the VMware network.
4. Configure the server's preferred DNS resolver to its own static IP after DNS is installed.
5. Install the **Active Directory Domain Services** and **DNS Server** roles.
6. Promote DC01 to a new forest using a lab-only domain name. Use a domain name you control if it will later be synchronized to Entra ID; plan the DNS/UPN suffix deliberately.
7. Restart and verify that AD DS and DNS are healthy.
8. Create a small set of fictional test users and a test group. Do not use real people's names, passwords, or personal information.

Record the domain name, DC01 IP address, and test account names in local notes. Do not commit passwords or other secrets to GitHub.

## Lab 2: Build the Microsoft Entra Connect server

1. Create a second Windows Server VM named SYNC01.
2. Connect SYNC01 to the same VMware NAT network as DC01.
3. Configure SYNC01 to use DC01's static IP address as its DNS server. This is essential so the member server can locate the AD domain.
4. Confirm that SYNC01 can resolve the AD domain and reach DC01.
5. Join SYNC01 to the lab AD domain.
6. Restart and sign in with an authorized domain account.
7. Apply Windows updates and verify that TLS 1.2 and the current .NET prerequisites are available.
8. Keep the VM on a private/NAT network. Do not expose RDP, LDAP, SMB, or other directory services to the public internet.

Microsoft's current prerequisite guide lists a minimum of 6 GB RAM and 70 GB disk for a Connect Sync server with fewer than 10,000 directory objects. Allocate resources based on your host's capacity and the current official requirements.

## Lab 3: Prepare Microsoft Entra ID

1. Use a dedicated test tenant, not a personal or production tenant.
2. Confirm that you are authorized to manage the tenant and that the required administrator role is available.
3. Add and verify a custom domain that you own. Follow Microsoft's domain verification process.
4. Ensure the user sign-in name suffix in the local AD matches a verified domain in the tenant.
5. Create or select a small OU containing only the fictional lab users you intend to synchronize.
6. Review the Microsoft Entra Connect prerequisites and account permissions before installation.

If you do not have an authorized tenant or a domain you can verify, stop here. You can still complete the local AD DS and domain-join exercises without enabling cloud synchronization.

## Lab 4: Install Microsoft Entra Connect Sync

1. On SYNC01, sign in with an authorized local administrator account.
2. Open the Microsoft Entra admin center and obtain the current Microsoft Entra Connect Sync installer from Microsoft's official download location.
3. Verify the installer source and review the current release notes and prerequisites.
4. Run the installer on SYNC01.
5. For a simple single-forest lab, review whether Express settings fit your environment. Use Custom settings only when you understand the additional configuration choices.
6. During setup, provide the required Microsoft Entra Hybrid Identity Administrator credentials and the required on-premises AD DS Enterprise Admin credentials when prompted. These are privileged setup operations: use only authorized lab accounts and never paste credentials into notes, scripts, or GitHub.
7. Select **Password Hash Synchronization** only if it is the intended sign-in method for this lab and is available for your tenant configuration.
8. Review the selected forest, domain, and OU filtering carefully. Synchronize only the test OU.
9. Review the configuration summary before selecting Install.
10. When setup finishes, confirm that the wizard reports a successful configuration.

Microsoft's Express settings documentation describes the common single-forest Password Hash Synchronization scenario. Follow Microsoft's current wizard and documentation rather than relying on screenshots from older versions.

## Lab 5: Verify synchronization

1. Open the Microsoft Entra admin center and navigate to the users list.
2. Confirm that only the intended fictional test users appear.
3. Open a test user's properties and review the source/on-premises synchronization indicators.
4. On SYNC01, open Synchronization Service Manager and review connector status and synchronization operations.
5. Make a harmless change to a lab test user's display name in AD DS.
6. Wait for the synchronization cycle, then verify that the change appears in Microsoft Entra ID.
7. Record the result without including passwords, tokens, tenant secrets, or personal information.

Do not test sign-in using someone else's account. Use only test identities you created and are authorized to use.

## Lab 6: Troubleshooting checklist

| Symptom | What to review |
| --- | --- |
| SYNC01 cannot find the domain | Confirm its DNS server points to DC01 and that the domain name resolves. |
| Domain join fails | Check the VMware network, IP configuration, DNS, time synchronization, and domain credentials. |
| Connect Sync cannot reach Microsoft Entra ID | Check outbound connectivity, DNS resolution, proxy/firewall policy, TLS 1.2, and Microsoft's current endpoint requirements. |
| Users are not appearing | Review OU filtering, UPN suffixes, verified domain status, duplicate attributes, and Synchronization Service Manager. |
| Synchronization reports errors | Review connector errors and Microsoft Entra Connect troubleshooting guidance before changing permissions or sync rules. |

Do not solve errors by granting broad permissions, disabling security controls, opening inbound internet access, or synchronizing the entire directory.

## Lab 7: Cleanup

1. Disable or remove synchronization for the lab only by following Microsoft's documented decommissioning procedure. Do not casually uninstall or delete a sync server that manages a real directory.
2. Remove the fictional test users and groups from the lab directory after confirming they are no longer needed.
3. Remove the lab tenant/domain configuration only if you own it, understand the consequences, and no other services depend on it.
4. Shut down and delete the lab VMs, virtual disks, and snapshots when finished.
5. Review the Microsoft Entra tenant and any applicable billing or subscription usage.
6. Keep sanitized notes only. Never save administrator passwords, recovery codes, access tokens, or private keys in the repository.

## Official Microsoft documentation

- [Microsoft Entra Connect prerequisites and hardware](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-install-prerequisites)
- [Get started with Microsoft Entra Connect Sync using Express settings](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-install-express)
- [Microsoft Entra Connect accounts and permissions](https://learn.microsoft.com/entra/identity/hybrid/connect/reference-connect-accounts-permissions)
- [Password Hash Synchronization](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization)
- [Troubleshoot Password Hash Synchronization](https://learn.microsoft.com/entra/identity/hybrid/connect/tshoot-connect-password-hash-synchronization)

## Important version note

Microsoft's current prerequisites page states that Microsoft Entra Connect Sync must be upgraded to version **2.6.84.0 or later** and configured for application-based authentication by **April 7, 2027**. Check that page before installation and again before using the lab; requirements and installer versions can change.

---

**ZeroScope Solutions**  
Stay Curious. Stay Sharp. Stay Secure.
