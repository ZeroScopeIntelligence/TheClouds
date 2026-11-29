# Firewall Rules: UFW and iptables

## Purpose

Learn how to control inbound and outbound traffic on a Linux virtual machine with a host-based firewall. This lesson uses **UFW** for the main walkthrough and provides equivalent **iptables** examples.

A Linux host firewall is different from Google Cloud network controls:
- **VPC firewall rules** control traffic to and from VM network interfaces in a VPC network.
- **UFW/iptables** filter traffic inside the Linux operating system.

Use VPC firewall rules and host-based firewall rules as complementary layers. A host firewall does not replace VPC firewall rules.

## Lab 01: Inspect and configure UFW

### Prerequisites

- A Linux VM in a dedicated lab environment that you are authorized to administer.
- A working recovery path, such as an approved serial console or another management method.
- Your current public IP address in CIDR notation (usually `YOUR_PUBLIC_IP/32` for one IPv4 address).
- If connecting over SSH, keep your current session open while testing a second connection.

Do not perform this exercise on a production or shared system. Incorrect firewall rules can interrupt remote access.


### Before applying firewall rules, identify your Linux machine's IP address

Use the recommended command:

```bash
ip addr
```

Alternatively, use `ifconfig`. It requires the `net-tools` package:

```bash
sudo apt update
sudo apt install net-tools
ifconfig
```

### 1. Update package lists and make sure UFW is installed

Before running any UFW configuration commands, update the package lists and install UFW. On Debian- or Ubuntu-based systems, run:

```bash
sudo apt update
sudo apt install ufw
```

If UFW is already installed, the package manager will report that it is up to date. Verify that the command is available:

```bash
ufw --version
```

These `apt` commands apply to Debian- and Ubuntu-based distributions. For other distributions, use the package manager documented by that distribution.

### 2. Check firewall status

```bash
sudo ufw status verbose
```

### 3. Add required access before enabling UFW

Replace the example CIDR with the public IP address you will connect from:

```bash
sudo ufw allow from YOUR_IP/32 to any port 22 proto tcp
```

If the lab intentionally hosts a web service, add only the ports required:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Do not open web ports if the VM does not need them.

### 4. Set defaults and enable the firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status numbered
```

Confirm that the SSH allow rule is present before enabling the firewall. Keep a recovery path available in case the connection is interrupted.

### 5. Remove a rule

List numbered rules and delete only the lab rule you intend to remove:

```bash
sudo ufw status numbered
sudo ufw delete NUMBER
```

## Lab 02: Equivalent iptables rules

UFW uses iptables or the system's configured packet-filtering backend on many Linux distributions. The following is an alternative learning example; do not apply both configurations without understanding how they interact.

Set the source range first:

```bash
ADMIN_CIDR="YOUR_PUBLIC_IP/32"
```

Add loopback, established-connection, and SSH allow rules before considering a restrictive default policy:

```bash
sudo iptables -I INPUT 1 -i lo -j ACCEPT
sudo iptables -I INPUT 2 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -I INPUT 3 -p tcp -s "$ADMIN_CIDR" --dport 22 -j ACCEPT
```

If the lab VM is intentionally serving HTTP or HTTPS, add only the required ports:

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

Inspect the active rules:

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

**Important:** Changing the default INPUT policy to DROP can lock you out or interrupt services that need other inbound traffic. Do not change the policy on a remote VM unless you have reviewed all required traffic, confirmed console recovery access, and tested the allow rules. Do not flush existing rules as a shortcut. IPv6 uses a separate ruleset; review it separately rather than assuming IPv4 rules protect IPv6.

## Validation

- Confirm the expected rules appear in `ufw status numbered` or `iptables -L`.
- Test SSH from the approved source address using a second terminal.
- If a web service is part of the lab, test only the ports you explicitly allowed.
- Confirm that an unapproved test source cannot reach services that should be restricted, without testing systems you do not own.
- Record the result and any troubleshooting steps.

## Cleanup

- Remove only the rules created for this lab.
- Restore any firewall configuration changed during the exercise.
- Verify that required remote administration access still works.
- Review Google Cloud VPC firewall rules separately; remove only lab-created rules that are no longer needed.

Do not delete shared or production firewall rules. Review Google Cloud billing if the lab used billable resources; deleting resources does not erase charges already incurred.

## Google Cloud references

- [VPC firewall rules](https://cloud.google.com/firewall/docs/firewalls)
- [Compute Engine serial console](https://cloud.google.com/compute/docs/troubleshooting/troubleshooting-using-serial-console)
