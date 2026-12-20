# Technical Notes

[Back to the project overview](../README.md) · [System architecture](architecture.md)

## Reading these notes

These notes document technical concepts explored in the Born2beroot project in 2024. They were organized retrospectively in December 2026.

The distinctions below apply throughout:

- **Project experience:** activities and technologies I confirmed using in the original project.
- **Historical learning discussions:** topics and commands identified in partially recovered discussions from the original development period. They establish that a topic was studied, not that every suggested command was executed.
- **Illustrative examples:** explanatory commands prepared for this documentation. They are not original scripts, recorded test results or evidence of a particular historical command sequence.

The examples are intended to explain what administrators can inspect on a Debian system. Their availability and output depend on the software installed, the configuration and the permissions of the account running them. They have not been executed against the original machine, which is not available for this review.

## 1. Linux Administration

### Users, Groups and Privileges

The original work involved creating Linux users and groups, configuring administrative access through sudo and implementing the assignment's password policies.

Linux user accounts represent individual identities, while groups provide a way to associate permissions with multiple users. File ownership, group membership and permission bits control access to filesystem objects; sudo separately provides a policy-based mechanism for privileged command execution.

Illustrative inspection commands:

```bash
id
getent group sudo
sudo -l
```

| Command | Purpose |
|---|---|
| `id` | Inspect an account's identity, primary group and supplementary groups |
| `getent group sudo` | Query the sudo group record |
| `sudo -l` | Inspect privileges permitted by the active sudo policy |

Password requirements in the assignment covered password complexity, expiration, minimum time between password changes and expiration warnings. Sudo requirements also addressed authentication attempts, logging and command execution restrictions.

The exact password policy files, PAM modules and sudo configuration of my VM have not been recovered.

### Package Management

I installed the system tools and services using APT. APT manages package repositories, dependencies and package installation on Debian.

The relationship between APT and the lower-level Debian package manager was an area of study during the project. A historical discussion included the role of `dpkg` and an investigation of repository signing tools.

Illustrative inspection commands:

```bash
apt-cache policy sudo
dpkg -l sudo
```

These illustrate how to inspect repository/package information and a package's recorded installation state. They do not reconstruct the installation procedures used in 2024.

## 2. Storage Management

I manually partitioned the virtual disk and organized LVM logical volumes according to the extended partitioning requirements.

The basic distinction between LVM objects is:

- A **physical volume (PV)** provides underlying block storage to LVM.
- A **volume group (VG)** pools available capacity from physical volumes.
- A **logical volume (LV)** allocates capacity from the volume group.
- A **filesystem** organizes files on a storage device.
- A **mount point** makes that filesystem accessible at a particular location in the Linux directory hierarchy.

Illustrative commands for inspecting an existing system:

```bash
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINT
sudo pvs
sudo vgs
sudo lvs
df -h
```

`lsblk` displays block devices and their relationships. The LVM tools inspect the physical volumes, groups and logical volumes. `df` reports filesystem usage, which is a different view from the raw block-device layout.

A discussion from 31 May 2024 referred to installing LVM2 and checking physical volumes with `pvs`. The specific data returned by the command was not recovered.

The original encryption settings cannot be confirmed and are not represented here as an implemented configuration.

## 3. Network and System Security

### SSH and Network Forwarding

I configured SSH and VirtualBox port forwarding as part of the virtual server environment.

An SSH connection involves a client, a listening server, authentication and an authorized user account. Port forwarding establishes a path between a port on the host side and a service on the guest side. The assignment's SSH service requirement specified port 4242 on the guest.

Understanding this relationship helps distinguish:

- Whether a network service is listening.
- Whether the network path reaches the guest.
- Whether a firewall permits the traffic.
- Whether authentication and account permissions allow a connection.

### UFW and AppArmor

I worked with UFW and AppArmor on Debian. UFW provides a way to manage firewall rules, while AppArmor is a mandatory access control mechanism that can restrict the operations available to processes according to policy.

Illustrative inspection commands:

```bash
ss -lnt
sudo ufw status
sudo aa-status
```

| Command | Purpose |
|---|---|
| `ss -lnt` | Inspect listening TCP sockets and local addresses |
| `ufw status` | Inspect UFW status and configured rules |
| `aa-status` | Inspect AppArmor status and loaded profiles |

The existence of a firewall rule alone does not demonstrate that a service is listening, nor does the presence of a listening socket establish that the service is reachable from a particular client.

The original VM's exact firewall rules, SSH authentication method, and AppArmor profiles are not available. These notes do not claim customized policy development.

## 4. Automation and System Monitoring

### Bash and Cron

I configured periodic system monitoring using Bash and cron. The assignment required reports at ten-minute intervals, with information broadcast to terminals using `wall`.

Cron provides a time-based scheduling mechanism. The five time fields in a user crontab represent minute, hour, day of month, month and day of week, followed by the command to run.

For illustration, the schedule expression below matches minutes divisible by ten:

```text
*/10 * * * *
```

This is only the timing expression, not a recovered crontab entry or a complete configuration.

A historical learning discussion of 14 June 2024 covered `sudo crontab -u root -e`, including the meaning of its arguments and the structure of cron schedules. An illustrative read-only alternative for inspecting the root crontab is:

```bash
sudo crontab -u root -l
```

### Data Collection and Text Processing

The assignment specified indicators concerning the operating system, CPU, memory, storage, last reboot, LVM, network connections, logged-in users and privileged commands.

The following examples illustrate sources of information an administrator might query. They are not the original monitoring script.

| Illustrative command | Information |
|---|---|
| `uname -a` | Kernel and system information |
| `free -m` | Memory usage |
| `df -h` | Filesystem capacity and usage |
| `lscpu` | Processor and CPU topology information |
| `who` | Logged-in users |
| `ip address` | Network interfaces and addresses |

I used AWK and Grep in the original monitoring work. Shell pipelines connect one command's standard output to the standard input of the next, allowing tools to be combined for filtering, selecting fields and aggregating data.

A partially recovered discussion from 15 June 2024 concerned a pipeline using `df`, `grep` and `awk` to filter filesystem rows, sum storage figures and calculate a percentage. The complete historical expression was not recovered.

The following new example demonstrates the same general kind of text processing without claiming to reproduce that expression:

```bash
df -P | awk 'NR > 1 {print $1, $5, $6}'
```

It skips the header and prints the filesystem identifier, usage percentage and mount point from each subsequent row. It does not calculate an aggregate disk-usage percentage or implement the full monitoring assignment.

## 5. Logs and Troubleshooting

### Privileged Command Activity

A discussion on 12 June 2024 covered the following journal filter:

```bash
journalctl _COMM=sudo
```

This selects journal entries whose process command name matches sudo. It provides one way to explore privileged command activity, depending on how logging is configured and retained.

The command alone does not establish a complete audit trail or prove that every sudo input, output and invocation has been recorded. The original log output has not been recovered.

### Service Diagnostics

A practical troubleshooting approach is to distinguish a package being installed, a service being active, a configuration being valid and a client actually being able to reach the intended service.

Illustrative commands for inspecting web and database services:

```bash
systemctl status lighttpd mariadb
journalctl -u lighttpd
```

These examples inspect service status and journal entries. They are not evidence of original execution or a guarantee that every relevant log is stored in the system journal.

A historical discussion on 14 June 2024 concerned Lighttpd reporting that a FastCGI module was already enabled. The response discussed configuration validation, service reloads and checking the service's error logs. Whether every suggestion was applied cannot be established.

## 6. Web Infrastructure and Database Integration

The original bonus included the installation and configuration of WordPress with Lighttpd, MariaDB and PHP.

I created a database and a database user in MariaDB, then configured WordPress to use the database. The responsibilities of these components are:

| Component | Responsibility |
|---|---|
| Lighttpd | Receives web requests and serves content |
| PHP runtime | Executes the application logic |
| WordPress | Manages website content and application functionality |
| MariaDB | Provides persistent relational data storage |

The integration involves more than installing the packages independently. The application must be able to access the database using its configured connection details, and the web server and runtime must be able to serve the application correctly.

No database credentials or original application configuration are included in these notes.

### File Ownership and WordPress

A discussion from 15 June 2024 addressed WordPress requesting FTP credentials during plugin installation. The topics discussed included file ownership by the web service account, Linux permission management and the WordPress filesystem access mechanism.

This provided a practical context for understanding that file access depends on both permissions and the identity under which a service runs.

The historical discussion mentioned `www-data`, `chown`, `chmod` and `FS_METHOD`. The exact permissions applied and the resulting configuration were not recovered. These notes do not prescribe a retrospective permission change or assert that one particular filesystem access method was used in the original setup.

I also used NGINX during the project, but its precise role is not documented.

## 7. Historical Learning Record

The following record is based on partially recovered summaries of technical discussions dating from the original project period. Some associations with Born2beroot are contextual rather than explicit. It is not a full transcript.

| Date | Topics identified |
|---|---|
| 29 May 2024 | Debian timezone configuration using `tzdata` |
| 31 May 2024 | Missing sudo command, package installation, group membership and LVM2 inspection |
| 12 June 2024 | Physical and virtual CPUs; journal filtering for sudo activity |
| 14 June 2024 | Shell `diff`; Lighttpd module activation; Debian package management and repository signing tools; root crontab |
| 15 June 2024 | WordPress file permissions and plugin installation; disk usage processing with `df`, Grep and AWK |

The record shows the concepts and practical problems explored during the learning period. It does not establish that each suggested diagnostic or corrective command was run, nor that each issue was resolved by a particular procedure.

## 8. Functional Verification and Evaluation

I prepared for peer evaluation by studying the assessment criteria and practising the procedures and explanations required during the defense.

Examples of validation areas described by the project assessment criteria include:

| Area | Verification objective |
|---|---|
| Virtual machine | Start the guest and identify the installed operating system |
| Storage | Inspect partition and logical-volume organization |
| Account administration | Verify users, groups and policy behaviour |
| SSH and UFW | Check service access and firewall rules |
| Monitoring | Explain the reporting task and control its scheduling |
| WordPress | Demonstrate a functional website and its supporting services |

These are categories of evaluation procedures, not reconstructed historical test reports. The individual command outputs and evaluator records are not available.

My confirmed academic grade was **121%**, including successful validation of the extended storage layout and the WordPress component.

## 9. Further Reading

The resources listed in the [project overview](../README.md#resources) provide background on the tools and concepts described here.

These notes are a record of technical learning and applied academic experience. They are not a complete installation guide, an independent security audit or an operational specification for a production server.
