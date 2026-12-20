# Virtualization Lab – Windows Server 2022

A hands-on virtualization project using **Oracle VirtualBox** and **Windows Server 2022**. This repository documents my learning journey through virtual machine creation, Windows Server deployment, network configuration, and connectivity testing.

The project is part of my practical IT Support and Networking learning journey.

## Project Objectives

- Understand virtualization and Type 2 hypervisors.
- Install and configure Oracle VirtualBox.
- Create and manage virtual machines.
- Deploy Windows Server 2022.
- Configure NAT and Host-only networking.
- Perform basic network connectivity and DNS resolution tests.
- Practice Windows Server administration fundamentals.
- Document technical procedures and results.

## Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Hypervisor | Oracle VirtualBox 7.2.24 |
| Guest Operating System | Windows Server 2022 Standard Evaluation |
| Installation Type | Desktop Experience |
| VM Name | WS1 |
| Server Hostname | DC01 |
| Allocated RAM | 4 GB |
| Allocated CPU | 2 CPUs |
| Network | NAT and Host-only |

## Network Configuration

The virtual machine uses two network adapters to provide internet access and host-to-VM communication.

| Adapter | Mode | IPv4 Address |
|---|---|---|
| Adapter 1 | NAT | 10.0.2.15 |
| Adapter 2 | Host-only | 192.168.56.10 |

**Host-only Network:**
- Subnet Mask: `255.255.255.0`
- Default Gateway: Not configured
- IP Assignment: Static

**Time Zone:** Singapore Standard Time (UTC+08:00)

## Project Progress

### Virtualization Setup

- Installed Oracle VirtualBox 7.2.24.
- Verified hardware virtualization support.
- Explored the VirtualBox interface and virtual machine settings.
- Learned basic virtualization concepts.

### Windows Server Deployment

- Downloaded the Windows Server 2022 evaluation ISO.
- Created a virtual machine named `WS1`.
- Configured virtual machine resources.
- Installed Windows Server 2022 Standard Evaluation with Desktop Experience.
- Successfully accessed Windows Server and Server Manager.

### Server and Network Configuration

- Verified server hostname: `DC01`.
- Configured NAT and Host-only network adapters.
- Assigned a static Host-only IP address.
- Configured the system time zone.
- Completed Windows Updates.
- Tested network connectivity and DNS resolution.

## Network Testing

The following PowerShell commands were used to verify network connectivity and DNS resolution:

```powershell
# Check server hostname
hostname

# Display network configuration
ipconfig /all

# Test NAT gateway connectivity
ping 10.0.2.2

# Test external IP connectivity
ping 1.1.1.1

# Test host-only network connectivity
ping 192.168.56.1

# Test DNS resolution
nslookup google.com
```

**Result:** All reported ping and DNS resolution tests completed successfully.

## Skills Practiced

- Virtualization and Virtual Machine Management
- Oracle VirtualBox
- Windows Server 2022 Installation
- Windows Server Configuration
- IPv4 Addressing
- NAT and Host-only Networking
- PowerShell Fundamentals
- Network Connectivity Testing
- DNS Resolution Testing
- Technical Documentation

## Future Learning

This project establishes the foundation for more advanced infrastructure labs, including:

- Active Directory Domain Services (AD DS)
- DNS Server Configuration
- DHCP Server Configuration
- Windows Client Domain Joining
- Group Policy Management
- User and Computer Administration

These topics will be developed as separate projects.

**Author:** IT Support and Networking Learner

**Tools:** Oracle VirtualBox | Windows Server 2022 | PowerShell | GitHub
