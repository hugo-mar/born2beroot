*This project has been created as part of the 42 curriculum by hugo-mar.*

# Born2beroot

A Linux system administration project that introduces virtualization, server configuration, access control, automated monitoring and web infrastructure through a Debian virtual machine.

| Project information | |
|---|---|
| School | 42 Lisboa |
| Curriculum | Common Core — Rank 1 |
| Completed | 15 June 2024 |
| Project type | Individual |
| Final grade | 121% (100% mandatory + 21% bonus) |
| Environment | Debian on Oracle VM VirtualBox |
| Repository | Retrospective technical documentation |

## Description

The goal of Born2beroot is to learn how to set up and administer a Linux server according to a set of technical and security requirements.

For this project, I created a virtual machine in VirtualBox, installed Debian from an ISO image, configured its storage and network access, and set up system administration and monitoring tools.

The bonus work included an extended LVM storage layout and a functional WordPress website supported by Lighttpd, PHP and MariaDB.

Unlike my earlier C projects, Born2beroot focused primarily on configuring an operating system and understanding how its components and services work together.

## System Architecture

```mermaid
flowchart TD
    subgraph Host["Host computer"]
        Client["SSH client / web browser"]
        subgraph VBox["VirtualBox"]
            Forward["Port forwarding"]
            subgraph VM["Debian guest"]
                Admin["Administration services and security"]
                Storage["Disk and LVM"]
                Monitor["Scheduled system monitoring"]
                Web["Lighttpd / PHP / WordPress"]
                DB["MariaDB"]
                Web --> DB
            end
        end
        Client --> Forward
        Forward --> Admin
        Forward --> Web
    end
```

This diagram represents the confirmed functional components of the project, not a reconstruction of its exact network settings or service configuration. The specific forwarded ports and their mappings are no longer available.

For a more detailed explanation of the virtual machine, logical storage and web stack, see the [system architecture](docs/architecture.md).

## Mandatory Configuration

### Linux Installation and Administration

- Created a virtual machine and installed Debian from an ISO image.
- Configured the disk and manually created and sized logical volumes using LVM.
- Installed packages using APT.
- Created and configured Linux users and groups.
- Configured administrative privileges with `sudo` and password policies.
- Worked with Linux services and system configuration through the command line.

### Network Access and Security

The original work included SSH, UFW, AppArmor and VirtualBox port forwarding.

The project requirements called for an SSH service on a non-default port (4242), restricted remote root access, firewall rules and specific account and privilege policies. These requirements guided the configuration and evaluation. Exact historical configuration files and individual settings are not included here.

AppArmor provided the context for learning about mandatory access control. This project does not claim the development of custom AppArmor profiles or a production security audit.

### System Monitoring and Automation

I configured a Bash-based system monitoring mechanism with periodic execution through cron and terminal broadcasts using `wall`.

The monitoring requirements covered operating system information, processor counts, memory and disk usage, CPU utilization, uptime-related information, LVM, network connections, logged-in users and privileged command activity.

Working with utilities such as `awk` and `grep` provided an introduction to processing command-line output, extracting relevant information and calculating system metrics.

The original monitoring script is not included in this repository. The [technical notes](docs/technical-notes.md) describe the concepts and provide clearly identified illustrative commands.

## Bonus — Storage and Web Infrastructure

### Extended LVM Layout

The bonus configuration used a manually organized LVM layout based on the partitioning structure specified in the assignment, separating the root filesystem, swap, user data and directories such as `/var`, `/srv`, `/tmp` and `/var/log`.

This work introduced the relationship between partitions, logical volumes, filesystems and mount points, as well as the practical reasons for separating different types of system data.

The precise sizes, filesystem types and encryption configuration of the original machine are not independently recoverable.

### WordPress Deployment

I installed and configured a functional WordPress website with the following technologies:

| Component | Role |
|---|---|
| Lighttpd | Web server |
| PHP | Server-side runtime for WordPress |
| WordPress | Content management system |
| MariaDB | Relational database |

I created a database and a database user in MariaDB and configured the connection between WordPress and the database.

This introduced the integration of web serving, application execution, database configuration and Linux file permissions within the same system.

I also worked with NGINX during the project. Its exact role in the original configuration is no longer available, so it is not shown as part of the confirmed WordPress request path.

## Technologies and Technical Skills

| Area | Technologies and concepts |
|---|---|
| Virtualization | VirtualBox, virtual machines, host and guest systems |
| Operating systems | Debian, Linux administration |
| Storage | Manual partitioning, LVM, filesystem hierarchy |
| Administration | APT, user and group management, sudo |
| Networking and security | SSH, port forwarding, UFW, AppArmor, password policies |
| Automation | Bash, cron, wall, shell pipelines, AWK, Grep |
| Monitoring | System resource metrics and scheduled reporting |
| Web infrastructure | Lighttpd, PHP, WordPress, MariaDB; initial practical exposure to NGINX |
| Validation | Requirements-driven configuration, practical verification and peer evaluation |

## Testing and Evaluation

The project was prepared for peer evaluation by studying the technical requirements and practising the procedures needed to demonstrate and explain the system configuration.

The final academic result was **121%**. The extended partitioning and WordPress components were validated by all three evaluators.

The original evaluation records, test outputs and virtual disk are not included. The grade reflects the academic assessment at the time, rather than a guarantee of production readiness or independently verified security.

## Learning Experience

Born2beroot marked a transition from using Linux as a development environment to administering the operating system itself.

The project helped me understand the relationship between virtualized hardware resources, storage, user permissions, network services and applications. It also introduced a different type of troubleshooting: investigating a running system rather than debugging the source code of a C program.

During the project, I studied package management, privileged command execution, service configuration and the processing of system metrics. Discussions about web server modules, file ownership and WordPress permissions also helped me understand the dependencies between different components of a web stack.

This experience provided foundations for later projects such as Inception, where I returned to web infrastructure and database integration in a containerized environment.

## Repository Structure and Scope

```text
born2beroot/
├── README.md
└── docs/
    ├── architecture.md
    └── technical-notes.md
```

- [architecture.md](docs/architecture.md) — Virtualization, storage, networking and web service architecture.
- [technical-notes.md](docs/technical-notes.md) — Administration concepts, monitoring, troubleshooting and verification examples.

This is a documentation-only repository prepared in December 2026 to describe my academic work completed in June 2024. The original virtual disk, configuration files and monitoring script are not available for inspection in this repository.

The documentation is based on the project requirements, the academic result, my recollections and partially recovered learning discussions from 2024. Illustrative examples are explicitly identified; they are not presented as recovered implementation files or original command outputs.

There is no application build or VM image to download from this repository.

## Official 42 Project Classification

**Description:** The project introduces students to virtualization.

**Skills**

- Network & system administration
- Rigor

## Resources

Useful technical references for understanding the project include:

- 42 Born2beroot project subject (historical public copy and later version 5.3).
- [Debian documentation](https://www.debian.org/doc/).
- [VirtualBox documentation](https://www.virtualbox.org/manual/).
- Linux manual pages: `lvm`, `lsblk`, `apt`, `sudo`, `sshd_config`, `ufw`, `crontab`, `wall`, `awk` and `grep`.
- [AppArmor documentation](https://gitlab.com/apparmor/apparmor/-/wikis/home).
- [Lighttpd documentation](https://redmine.lighttpd.net/projects/lighttpd/wiki).
- [MariaDB documentation](https://mariadb.com/docs/).
- [PHP documentation](https://www.php.net/manual/en/).
- [WordPress documentation](https://wordpress.org/documentation/).

These references are suggested for further reading; they are not a complete record of the resources consulted during the original project.

### AI Usage

During the original project, I used ChatGPT as a learning aid to clarify Linux commands, understand system administration concepts and investigate configuration problems.

AI assistance was also used in December 2026 to organize the retrospective technical documentation, explain the architecture, and prepare clearly labelled illustrative examples. No original VM or configuration files were reconstructed for this repository.
