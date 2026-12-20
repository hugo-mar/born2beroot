# System Architecture

[Back to the project overview](../README.md)

## Scope

This document describes the architecture of my Born2beroot project completed in June 2024. It was prepared retrospectively in December 2026.

The diagrams represent functional relationships supported by the project requirements and my recollections. Exact machine settings, network mappings, configuration files and original command outputs are unavailable. The diagrams are not exported VM configurations.

## 1. Virtualization and Operating System

I created a virtual machine in Oracle VM VirtualBox and installed Debian from an ISO image. The guest operating system was configured for server administration.

```mermaid
flowchart TB
    Hardware["Physical computer"]
    Host["Host operating system"]
    VBox["VirtualBox hypervisor"]
    Guest["Debian guest operating system"]
    CPU["Virtual processors"]
    RAM["Virtual machine memory"]
    Disk["Virtual disk"]
    NIC["Virtual network interface"]
    Hardware --> Host
    Host --> VBox
    VBox --> Guest
    Guest --- CPU
    Guest --- RAM
    Guest --- Disk
    Guest --- NIC
```

Virtualization allows a guest operating system to run with virtualized hardware resources provided by a hypervisor. The guest is administered as a separate operating system without physically partitioning the host's storage for a separate installation.

The project provided practical experience creating and configuring a virtual machine, installing an operating system, and understanding the distinction between physical processors and virtual CPUs.

The original host operating system, number of vCPUs, memory allocation, virtual disk size and Debian release are not confirmed in this review.

## 2. Logical Storage

### Extended Partitioning

The extended storage layout was manually configured following the bonus structure of the project subject. The diagram below presents the functional organization of that layout, rather than a recovered partition table.

```mermaid
flowchart TB
    Disk["Virtual disk"]
    Boot["Boot partition: /boot"]
    Storage["Storage allocated to LVM"]
    PV["LVM physical volume (PV)"]
    VG["LVM volume group (VG)"]
    Disk --> Boot
    Disk --> Storage
    Storage --> PV --> VG
    VG --> Root["LV: /"]
    VG --> Swap["LV: swap"]
    VG --> Home["LV: /home"]
    VG --> Var["LV: /var"]
    VG --> Srv["LV: /srv"]
    VG --> Tmp["LV: /tmp"]
    VG --> Logs["LV: /var/log"]
```

A physical partition and a logical volume are different levels of storage abstraction. LVM groups one or more physical volumes into a storage pool, from which logical volumes can be allocated. Filesystems on those volumes can then be mounted at particular directories.

The bonus layout separates data by purpose:

| Mount point or use | Purpose |
|---|---|
| `/boot` | Files required during system boot |
| `/` | Root filesystem |
| Swap | Disk-backed support for virtual memory |
| `/home` | User data and personal configuration |
| `/var` | Variable application and system data |
| `/srv` | Data associated with services provided by the system |
| `/tmp` | Temporary files |
| `/var/log` | System and application logs |

Separating variable data and logs from the root filesystem can help contain disk-space exhaustion in one area. The layout also provides a practical way to explore Linux filesystem organization and LVM abstractions.

The original assignment required encrypted storage with LVM. That requirement is part of the curricular context, but the exact encryption arrangement cannot be confirmed from the available evidence. Accordingly, the diagram deliberately does not depict a specific encryption layer or claim a particular tool such as LUKS.

Exact volume sizes, filesystem types, volume names and the original partition-table format have not been reconstructed.

## 3. Network Access and Security

The project included the configuration of SSH, UFW and VirtualBox port forwarding.

```mermaid
flowchart LR
    Client["Client on host"]
    Forward["VirtualBox port forwarding"]
    Firewall["Guest firewall: UFW"]
    SSH["SSH service"]
    Web["Web service"]
    Account["Linux user account"]
    Client --> Forward --> Firewall
    Firewall --> SSH
    Firewall --> Web
    SSH --> Account
```

This is a conceptual network flow. It does not specify the original adapter mode, IP addresses, host port numbers, guest-side web port or detailed firewall rules.

The SSH requirements used guest port 4242 and disallowed direct root login. Additional web service access was part of the bonus work; it required coordination between network forwarding, the guest firewall and the service listener.

The security model can be understood as several distinct layers:

| Layer | Role |
|---|---|
| VirtualBox network configuration | Controls connectivity between host and guest |
| UFW | Controls permitted network traffic at the guest |
| SSH authentication | Establishes remote access to a Linux account |
| Linux users and groups | Define access and account membership |
| Sudo policy | Controls privileged command execution |
| AppArmor | Provides an additional process-level access control mechanism |

These layers address different functions; network filtering does not replace account authorization, and a password policy does not replace process-level access control.

The exact settings of the original VM, authentication method, and any individual AppArmor profiles are not available.

## 4. Scheduled System Monitoring

The monitoring task was organized around Bash, cron and terminal output.

```mermaid
flowchart TD
    Schedule["Cron scheduler"]
    Script["Bash monitoring task"]
    Sources["Linux system information"]
    Process["Text filtering and metric aggregation"]
    Broadcast["Terminal broadcast with wall"]
    Users["Logged-in terminal users"]
    Schedule --> Script
    Sources --> Script
    Script --> Process --> Broadcast --> Users
```

The scheduler triggers the monitoring task periodically. The task obtains system information and uses shell utilities to extract, aggregate and format selected values before broadcasting the report.

The assignment specified a ten-minute reporting interval and a set of system, storage, network and usage indicators. I worked with cron, Bash, AWK and Grep in this context. Historical learning discussions also covered physical and virtual CPUs, disk usage calculations and privileged command logs.

This mechanism is a local reporting task, not a distributed monitoring platform. The original Bash source and exact scheduling entries have not been recovered.

## 5. Web Application and Database

The bonus web infrastructure was configured using Lighttpd, PHP, WordPress and MariaDB.

```mermaid
flowchart LR
    Browser["Web browser"]
    Web["Lighttpd"]
    App["WordPress on PHP"]
    DB["MariaDB"]
    Browser -->|HTTP request| Web
    Web -->|Dynamic request| App
    App -->|Database access| DB
    DB -->|Query result| App
    App -->|Response| Web
    Web -->|HTTP response| Browser
```

The responsibilities of the components are distinct:

- Lighttpd accepts web requests and serves the appropriate content.
- PHP executes server-side application logic.
- WordPress uses that runtime to generate dynamic content and manage website functionality.
- MariaDB stores and retrieves the application's relational data.

I created the database and database user and configured the application's database connection.

A historical learning discussion addressed FastCGI module activation in Lighttpd. This supports the study of web server and runtime integration, but the precise PHP integration mechanism and its configuration cannot be established from the available evidence. The diagram therefore does not claim a particular CGI process manager or socket configuration.

I also worked with NGINX during the project. Its original function and relationship to the other services are unknown, so it is intentionally excluded from the request-path diagram.

## 6. Architectural Learning

At this stage of the curriculum, the objective was to understand a working server environment and its interacting components:

- Virtual hardware and operating system boundaries.
- Storage abstraction and filesystem organization.
- Different layers of network and system access control.
- Periodic automation as a system service.
- Web application and relational database integration.

The architecture is instructional and retrospective. It does not constitute a deployable specification or a production-ready reference infrastructure.
