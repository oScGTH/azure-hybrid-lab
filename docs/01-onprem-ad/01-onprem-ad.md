# On-Prem Active Directory Setup

## Overview

This document describes the setup of an on-premises Active Directory environment
used as the identity foundation for an Azure hybrid lab.

## Environment

- Hypervisor: VMware Workstation
- Domain Controller: Windows Server 2022 (DC01)
- Client Machine: Windows 11 Pro (CLIENT01)
- Domain Name: lab.local

## Virtual Machine Setup

Two virtual machines were created to simulate an on-premises environment:
- One Windows Server acting as the domain controller
- One Windows 11 client joined to the domain

### DC01 (Domain Controller)

- Installed Windows Server 2022 (Evaluation, Desktop Experience) VM
- Configured a static IPv4 address
- IP address set to 192.168.157.100
- DNS server set to 127.0.0.1

### CLIENT01

- Installed Windows 11 Pro VM
- Configured network settings
- Static IP set to 192.168.157.101
- DNS server set to the IP address of DC01 (192.168.157.100)

## Active Directory Installation

The Active Directory Domain Services (AD DS) role was installed on DC01 using Server Manager.

## Domain Controller Promotion

DC01 was promoted to a domain controller by creating a new forest with the root domain name `lab.local`.

## DNS Configuration (Basic)

After promotion, the `lab.local` zone appeared under Forward Lookup Zones in DNS Manager. External DNS forwarders were configured to allow name resolution outside the domain.

## DNS Troubleshooting

Initial DNS resolution failed on DC01 despite correct role installation. Several issues were identified and resolved, including IPv6 loopback usage, DNS service restarts, and an automatically assigned APIPA address.

The APIPA address caused DNS to bind unpredictably and break recursion. The issue was resolved by removing the APIPA address, disabling Duplicate
Address Detection (DAD), and rebooting the server.

## Client Domain Join

CLIENT01 was joined to the `lab.local` domain using domain administrator credentials and rebooted to complete the join process.

## Verification

The domain join was verified on CLIENT01 using the command: `dsregcmd /status`, confirming that the device was domain joined.

On DC01, CLIENT01 was confirmed to be present in Active Directory Users and Computers under the list of domain-joined machines.

## Status

The on-prem Active Directory environment is fully functional and ready
for hybrid integration with Microsoft Entra ID.
