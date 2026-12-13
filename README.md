# AWS EC2 Networking with Custom ENIs, Private IPs and Route 53 Private DNS

## Project Overview

I configured a Linux server and a Windows server in the same Amazon VPC. Each EC2 instance uses a custom Elastic Network Interface (ENI) with a manually selected private IPv4 address. The goal was to administer both servers from a laptop while keeping Windows Remote Desktop off the public internet.

The Linux instance acts as a bastion host. I connect to it over SSH and use local port forwarding to reach the Windows desktop. Route 53 private DNS lets the Linux server find Windows by name inside the VPC.

**Region** — Asia Pacific (Mumbai) · `ap-south-1`  
**VPC** — `172.16.0.0/16`  
**Subnet** — `172.16.1.0/24`

## Server Configuration

| Setting | Linux | Windows |
| --- | --- | --- |
| Instance name | Linux-Server | Windows-Server |
| Operating system used in the guide | Amazon Linux 2023 | Windows Server 2022 Base |
| Primary interface | Linux-ENI | Windows-ENI |
| Device index | 0 | 0 |
| Private IPv4 | `172.16.1.10` | `172.16.1.20` |
| Private DNS name | `linux.lab.cloudharbor.in` | `windows.lab.cloudharbor.in` |
| Public IPv4 | Elastic IP | None |
| Security group | Linux-SG | Windows-SG |
| Remote access | SSH on TCP 22 | RDP on TCP 3389 through Linux |

## AWS Services and Technologies

| Service or tool | Purpose |
| --- | --- |
| Amazon VPC | Provides the address range, subnet, routing and DNS settings |
| Amazon EC2 | Runs the Linux and Windows servers |
| Elastic Network Interfaces | Hold the private IP addresses and security group associations |
| Internet gateway and Elastic IP | Provide the public SSH entry point on Linux |
| Amazon Route 53 | Resolves the two private names inside the associated VPC |
| Security groups and Windows Firewall | Control access to the servers |
| OpenSSH and Remote Desktop | Forward a local connection to the Windows RDP service |

## Architecture

```mermaid
flowchart TD
    PC["Laptop · Remote Desktop to 127.0.0.1:13389"]
    PC -->|"SSH tunnel · TCP 22 to Linux Elastic IP"| IGW
    subgraph VPC["Project4-VPC · 172.16.0.0/16"]
        IGW["Internet gateway"]
        subgraph SN["Project4-Subnet · 172.16.1.0/24"]
            L["Linux-ENI · 172.16.1.10"] --> B["Linux bastion"]
            B -->|"Private RDP · TCP 3389"| W["Windows-ENI · 172.16.1.20"]
            W --> S["Windows Server"]
        end
        IGW --> L
        B -.->|DNS query| R["VPC Resolver · 172.16.0.2"]
        S -.->|DNS query| R
    end
    R -.-> Z["Route 53 private hosted zone · lab.cloudharbor.in"]
```

Both servers share a subnet with a route to the internet gateway. Only Linux has a public IPv4 address. Windows can communicate inside the VPC, but it has no direct IPv4 internet access in this setup. The SSH tunnel forwards RDP traffic only.

## Deployment Configuration

### 1. Create the VPC and subnet

1. In the Mumbai region, create `Project4-VPC` with IPv4 CIDR `172.16.0.0/16`.
2. Under **Actions → Edit VPC settings**, enable **DNS resolution** and **DNS hostnames**. Use the Amazon-provided DNS resolver.
3. Create `Project4-Subnet` with CIDR `172.16.1.0/24`. Use the same Availability Zone for the interfaces and their instances.
4. Create `Project4-IGW` and attach it to the VPC.
5. Create `Project4-RT`, associate it with the subnet and check the routes below.

| Destination | Target | Purpose |
| --- | --- | --- |
| `172.16.0.0/16` | Local | Communication between private addresses in the VPC |
| `0.0.0.0/0` | Project4-IGW | Internet route for the Linux instance with its Elastic IP |

### 2. Configure security groups

Create both groups in the same VPC. The table shows the lab's inbound rules. Keep the default outbound rules for this exercise.

| Security group | Type | Port | Source | Purpose |
| --- | --- | --- | --- | --- |
| Linux-SG | SSH | TCP 22 | My IP (`/32`) | Laptop access to the bastion |
| Linux-SG | SSH | TCP 22 | `172.16.1.20/32` | Optional SSH port test from Windows |
| Linux-SG | All ICMP – IPv4 | All | `172.16.1.0/24` | Ping tests from the subnet |
| Windows-SG | RDP | TCP 3389 | Linux-SG | Forwarded RDP connections |
| Windows-SG | All ICMP – IPv4 | All | `172.16.1.0/24` | Ping tests from the subnet |

For the RDP rule, choose **Custom** and select the actual security group ID (`sg-…`) for Linux-SG. This permits RDP from interfaces using that group. Keep Linux-SG dedicated to the bastion. Do not open ports 22 or 3389 to the entire internet.

### 3. Create and attach the custom ENIs

1. Open **EC2 → Network Interfaces → Create network interface**.
2. Select `Project4-Subnet`. Choose a custom primary private IPv4 address.
3. Create `Linux-ENI` with `172.16.1.10` and Linux-SG.
4. Create `Windows-ENI` with `172.16.1.20` and Windows-SG.
5. Launch the Linux and Windows instances separately. Use an RSA key pair and keep the private key on the laptop.
6. Under **Network settings → Advanced network configuration**, select the corresponding existing ENI as **Network interface 1** at device index `0`. Clear any extra security group selected in the launch wizard. The existing ENI already has its group.
7. Verify that each interface shows **In-use** and the instance has the expected primary private IP. Leave DHCP enabled inside both operating systems.
8. In **EC2 → Elastic IP addresses**, allocate an Elastic IP and associate it with `Linux-ENI` at `172.16.1.10`. Leave Windows without a public address.

### 4. Configure private DNS

Create a **private hosted zone** named `lab.cloudharbor.in` in Route 53. Associate it with the VPC containing both instances in Mumbai. Add two simple A records with alias disabled.

| Record name entered | Full record name | IPv4 value | TTL |
| --- | --- | --- | --- |
| `linux` | `linux.lab.cloudharbor.in` | `172.16.1.10` | 60 seconds |
| `windows` | `windows.lab.cloudharbor.in` | `172.16.1.20` | 60 seconds |

When the console displays the zone suffix, enter only the short record name. Test the records from inside the VPC. The laptop can use the Linux Elastic IP to start SSH even when its own DNS resolver cannot resolve the private names.

## Accessing the Servers

### Linux access from the laptop

Open Git Bash in the folder containing the private key. Replace the example filename and `YOUR_LINUX_ELASTIC_IP` with the actual values.

```bash
chmod 400 Project4-Key.pem
ssh -i "Project4-Key.pem" ec2-user@YOUR_LINUX_ELASTIC_IP
```

Run the following on Linux to verify the interface, routes and private names.

```bash
whoami
hostname
ip -4 addr show
ip route
nslookup linux.lab.cloudharbor.in
nslookup windows.lab.cloudharbor.in
ping -c 4 windows.lab.cloudharbor.in
```

If `nslookup` is missing on Amazon Linux 2023, install it with `sudo dnf install -y bind-utils`.

### Windows access through the SSH tunnel

1. In **EC2 → Windows-Server → Connect → RDP client**, choose **Get password**. Use the matching RSA private key to decrypt the initial Administrator password. Keep the password and key out of Git.
2. Open a second Git Bash window **on the laptop** in the key folder. Start the tunnel and leave the window open.

```bash
ssh -i "Project4-Key.pem" -N -o ExitOnForwardFailure=yes -L 127.0.0.1:13389:windows.lab.cloudharbor.in:3389 ec2-user@YOUR_LINUX_ELASTIC_IP
```

3. On the laptop, press **Windows + R**, enter `mstsc` and connect to `127.0.0.1:13389`.
4. Verify the remote computer's identity and sign in as `Administrator` with the decrypted password.
5. After signing out of Windows, press **Ctrl+C** in the tunnel terminal to close it.

The laptop listens on local port `13389`. The Linux bastion resolves the Windows name and opens the final connection to `172.16.1.20:3389`. No inbound rule for port `13389` is needed in AWS.

## Testing and Verification

Run these commands in **PowerShell inside the Windows EC2 session**.

```powershell
whoami
hostname
ipconfig /all
nslookup linux.lab.cloudharbor.in
nslookup windows.lab.cloudharbor.in
ping linux.lab.cloudharbor.in
Test-NetConnection linux.lab.cloudharbor.in -Port 22
```

| Check | Expected result |
| --- | --- |
| Linux and Windows network configuration | `172.16.1.10` and `172.16.1.20`, respectively |
| Linux DNS lookup | `linux.lab.cloudharbor.in` resolves to `172.16.1.10` |
| Windows DNS lookup | `windows.lab.cloudharbor.in` resolves to `172.16.1.20` |
| SSH port test from Windows | `TcpTestSucceeded : True` when the optional SSH rule is enabled |
| RDP through the tunnel | Windows desktop opens through `127.0.0.1:13389` |
| Ping in each direction | Replies when AWS rules and host firewalls allow ICMP |

## Troubleshooting

| Issue encountered | What to check or change |
| --- | --- |
| AWS rejects a security group reference on an existing IPv4 RDP rule | Add a new RDP rule referencing Linux-SG and remove the old CIDR rule. Save the changes. |
| Launch wizard rejects an existing ENI and a security group together | Clear the separate group selection in the main network settings. Keep the group attached to the ENI. |
| Linux lookup returns `NXDOMAIN` | Check the full A record name, hosted zone type, VPC association and both VPC DNS settings. Retry after cached results expire. |
| Windows name resolves but ping shows 100% packet loss | DNS returned an address. Check the Windows-SG ICMP rule and Windows Defender Firewall separately. |
| Windows reports no internet access | Expected here. Private RDP and VPC DNS do not require public internet access on Windows. |

### Allow ping from Linux only

If ping testing is required and Windows Firewall blocks it, run the following once in **PowerShell as Administrator on Windows**. The rule permits IPv4 echo requests from the Linux server only.

```powershell
New-NetFirewallRule -DisplayName "Allow Ping from Linux" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -RemoteAddress 172.16.1.10 -Action Allow
```

Repeat the test from Linux.

```bash
ping -c 4 windows.lab.cloudharbor.in
```

A successful RDP session confirms TCP connectivity on port 3389. Ping uses ICMP, so the two tests can produce different results.

## Project Screenshots

Select a filename to view the corresponding step in the deployment.

| Screenshot | Evidence |
| --- | --- |
| [01-vpc-configuration.png](screenshots/01-vpc-configuration.png) | VPC CIDR and DNS settings |
| [02-subnet-configuration.png](screenshots/02-subnet-configuration.png) | Subnet CIDR and Availability Zone |
| [03-internet-gateway.png](screenshots/03-internet-gateway.png) | Gateway attachment |
| [04-route-table.png](screenshots/04-route-table.png) | Local route, internet route and subnet association |
| [05-linux-security-group.png](screenshots/05-linux-security-group.png) | Linux inbound rules |
| [06-windows-security-group.png](screenshots/06-windows-security-group.png) | RDP source group and ICMP rule |
| [07-custom-network-interfaces.png](screenshots/07-custom-network-interfaces.png) | Both ENIs and private IP addresses |
| [08-ec2-instances.png](screenshots/08-ec2-instances.png) | Linux and Windows instance states |
| [09-elastic-ip.png](screenshots/09-elastic-ip.png) | Elastic IP association with Linux-ENI |
| [10-private-hosted-zone.png](screenshots/10-private-hosted-zone.png) | Private zone and VPC association |
| [11-private-dns-records.png](screenshots/11-private-dns-records.png) | Both A records |
| [12-linux-ssh-connection.png](screenshots/12-linux-ssh-connection.png) | SSH session and Linux private IP |
| [13-linux-dns-testing.png](screenshots/13-linux-dns-testing.png) | DNS and connectivity tests from Linux |
| [14-windows-rdp-connection.png](screenshots/14-windows-rdp-connection.png) | RDP session and Windows private IP |
| [15-windows-dns-testing.png](screenshots/15-windows-dns-testing.png) | DNS and connectivity tests from Windows |

Optional captures include `16-ssh-tunneling.png`, `17-windows-no-internet.png` and `18-private-connectivity.png`.

## Key Learnings

- Assign predictable private IPv4 addresses through primary ENIs while keeping DHCP enabled in the operating systems.
- Use security group references to limit RDP access to the bastion.
- Separate DNS resolution, TCP connectivity and ICMP testing when diagnosing a network issue.
- Reach a Windows desktop through a local SSH tunnel without assigning Windows a public IP.

## Project Limitations

Both servers share one subnet and Availability Zone. The Linux bastion is the only remote access path to Windows. Windows has no general outbound internet path for downloading updates.

## Future Improvements

- Move Windows to a dedicated private subnet and plan controlled access to updates.
- Evaluate AWS Systems Manager Session Manager for administration without public SSH access.
- Enable VPC Flow Logs to investigate accepted and rejected network traffic.

## Lab Cleanup

After saving the evidence, remove only resources dedicated to this lab. Release the Elastic IP when it is no longer needed. Check for retained EBS volumes, unattached ENIs and the private hosted zone. Stopping the instances alone can leave billable resources allocated.

---

**Author** — Arun Kumar  
**Deployment Region** — Asia Pacific (Mumbai) · `ap-south-1`
