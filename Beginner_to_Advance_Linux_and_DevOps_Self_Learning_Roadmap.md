# Beginner to Advance Linux and DevOps Self-Learning Roadmap
### A practical, step-by-step learning guide from Linux fundamentals to advanced infrastructure, DevOps and cloud engineering

**Author:** Nuwan Kaushalya  
**LinkedIn:** [Connect with me on LinkedIn](https://www.linkedin.com/in/nuwankaushalya)

**Created as a community learning resource. Share it with learners and adapt the lab exercises to your own environment.**

---

![Linux and DevOps Self-Learning Roadmap Infographic](assets/linux-devops-roadmap-infographic.png)

## About this roadmap

This guide is designed as one continuous learning roadmap, starting with Linux fundamentals and progressing through system administration, storage, networking, security, monitoring, automation, containers, Kubernetes, cloud and advanced infrastructure engineering.

Every major subject is broken down into smaller concepts, commands, components, terminology and practical exercises. Each bullet can be used as an individual search phrase when studying.

The goal is not to memorise every command. The goal is to understand what each component does, why it is used, how it connects to the rest of the system, and how to troubleshoot it in a practical environment.

## Recommended home lab

Start with a laptop or desktop that supports hardware virtualisation. Use VirtualBox, KVM or another hypervisor to create a safe environment for practice.

- Begin with one Ubuntu Server VM and one RHEL-compatible VM such as Rocky Linux or AlmaLinux.
- Where resources allow, allocate around 2 vCPUs, 2–4 GB RAM and 25–40 GB disk to each VM.
- Use NAT for internet access and a host-only or internal network for server-to-server exercises.
- Enable SSH and practise administration remotely.
- Take VM snapshots before major configuration changes.
- Add a third VM later for monitoring, automation or Kubernetes exercises.
- Adjust VM resources to match the capacity of your computer.

```mermaid
flowchart LR
    A["Laptop / Desktop"] --> B["VirtualBox / KVM"]
    B --> C["Ubuntu Server VM"]
    B --> D["Rocky Linux / RHEL VM"]
    B --> E["Optional Monitoring / Automation VM"]
    C <-->|"SSH · DNS · HTTP · Lab network"| D
    C <-->|"Metrics · Automation"| E
    D <-->|"Metrics · Automation"| E
    classDef host fill:#e0f2fe,stroke:#0284c7,color:#082f49,stroke-width:2px
    classDef vm fill:#dcfce7,stroke:#16a34a,color:#052e16,stroke-width:2px
    class A,B host
    class C,D,E vm
```

## How to use the roadmap

Follow the sections in order. For each small topic:

1. Search the exact term and read the official documentation.
2. Write a short definition in your own words.
3. Identify the related commands, configuration files and components.
4. Practise in a disposable lab VM.
5. Complete a realistic task using the concept.
6. Introduce a safe failure and troubleshoot it.
7. Record the commands, expected output and lessons learned.
8. Add useful notes or a project README to GitHub.

---

This section expands the roadmap into smaller learning units. Each bullet is a search term or concept learners can study independently. Work through the items gradually. For each topic, understand the concept, read the documentation, practise it in a lab, and write down what happened.

---

# 01 · Introduction to Linux: detailed breakdown

## 1.1 Operating system foundations
- Operating system (OS), kernel, shell and user space
- Kernel space vs user space
- System calls and how applications request kernel services
- Hardware abstraction and device drivers
- Processes, memory, filesystems and networking as OS responsibilities
- Monolithic kernel architecture and loadable kernel modules
- GNU project, GNU utilities and Linux kernel relationship
- POSIX standards and portability
- Open-source software, source code, licensing and distributions

## 1.2 Linux distributions
- Distribution lifecycle and release models
- Upstream and downstream distributions
- Debian and Ubuntu relationship
- Fedora, RHEL, Rocky Linux and AlmaLinux relationship
- Rolling release vs fixed release
- Long-term support (LTS)
- Community vs enterprise distributions
- Package formats: DEB and RPM
- Choosing a distribution for servers, desktops and labs

## 1.3 System identification commands
```bash
cat /etc/os-release
uname -a
uname -r
hostnamectl
uptime
lscpu
lsmem
lsblk
```
Learn what each command reports and how to interpret the output.

---

# 02 · Installation and Linux lab: detailed breakdown

## 2.1 Virtualisation concepts
- Host operating system and guest operating system
- Type 1 and Type 2 hypervisors
- Virtual CPU, virtual RAM and virtual disk
- Virtual NIC and virtual switch
- NAT, bridged, host-only and internal networking
- BIOS/UEFI virtual firmware
- Snapshots, clones and linked clones
- Guest Additions and virtual machine tools
- Nested virtualisation and hardware acceleration

## 2.2 Installation concepts
- ISO image and checksum verification
- Boot order and virtual optical drive
- UEFI vs legacy BIOS installation
- Disk partitioning during installation
- Guided vs manual partitioning
- Swap configuration
- Filesystem selection
- Hostname, domain name and DNS settings
- User creation and initial administrative access
- OpenSSH server installation
- Minimal/server installation vs desktop installation
- Package mirror and repository selection

## 2.3 First boot checklist
- Log in locally and through SSH
- Confirm hostname and IP address
- Update package indexes
- Apply security updates
- Set time zone and verify time synchronisation
- Create a non-root administrator
- Confirm sudo access
- Configure a snapshot before major lab changes
- Record VM IP addresses and credentials securely

---

# 03 · Command-line fundamentals: detailed breakdown

## 3.1 Shell and command anatomy
- Terminal emulator vs shell
- Bash, sh, Zsh and Fish overview
- Command name, options, arguments and operands
- Short options and long options
- Command lookup through PATH
- Built-in commands vs external executables
- Quoting: single quotes, double quotes and escaping
- Spaces and special characters in filenames
- Tab completion and command history
- Aliases and shell functions

## 3.2 Navigation and file commands
- `pwd`: print working directory
- `ls`: list directory entries
- `ls -l`, `ls -a`, `ls -lh`, `ls -lt`, `ls -R`
- `cd`, `cd ..`, `cd ~`, `cd -`
- `mkdir`, `mkdir -p`
- `touch`
- `cp`, `cp -r`, `cp -a`, `cp -i`
- `mv`, `mv -i`
- `rm`, `rm -r`, `rm -f`, `rmdir`
- `ln` and `ln -s`
- `basename` and `dirname`
- `realpath` and `readlink`

## 3.3 Getting help
- `man`
- `info`
- `--help`
- `help` for Bash built-ins
- `whatis`
- `apropos`
- Manual sections: commands, system calls, library calls, file formats
- Searching within a man page
- Reading command examples and exit status documentation

## 3.4 Shell environment
- `env` and `printenv`
- `export`
- `PATH`, `HOME`, `USER`, `SHELL`, `LANG`
- Login shell vs non-login shell
- Interactive vs non-interactive shell
- `/etc/profile`
- `/etc/bash.bashrc` or distribution equivalent
- `~/.profile`, `~/.bash_profile`, `~/.bashrc`
- Shell aliases and prompt customisation

---

# 04 · Filesystem hierarchy: detailed breakdown

## 4.1 Important directories and what to search
- `/`: filesystem root
- `/bin`: essential user commands, often merged into `/usr/bin`
- `/sbin`: system administration commands, often merged into `/usr/sbin`
- `/boot`: kernel, initramfs and bootloader-related files
- `/dev`: device nodes
- `/etc`: system-wide configuration
- `/home`: regular users' home directories
- `/root`: root user's home directory
- `/lib`, `/lib64`: essential shared libraries and kernel modules, often merged into `/usr`
- `/media`: removable media mount locations
- `/mnt`: temporary/manual mount points
- `/opt`: optional third-party software
- `/proc`: process and kernel information filesystem
- `/run`: volatile runtime data
- `/srv`: data served by system services
- `/sys`: kernel device and subsystem information
- `/tmp`: temporary files
- `/usr`: user applications, libraries and shared data
- `/var`: variable data such as logs, spool files and caches

## 4.2 File types and metadata
- Regular files
- Directories
- Symbolic links
- Block devices
- Character devices
- Named pipes (FIFOs)
- Unix sockets
- Inode number
- File size and allocated disk blocks
- Ownership and permission bits
- Access time, modification time and change time
- Extended attributes

## 4.3 Links
- Inode relationship
- Hard link limitations
- Symbolic link behaviour
- Relative vs absolute symbolic link targets
- Broken or dangling symlinks
- `ln`, `readlink`, `stat`
- Why directories generally cannot be hard-linked by ordinary users

---

# 05 · User and account management: detailed breakdown

## 5.1 Account concepts
- Username and numeric UID
- Primary group and numeric GID
- Supplementary groups
- System accounts vs regular accounts
- Service accounts
- Login shell and non-login shell
- Home directory
- Account expiry
- Password ageing
- Locked and disabled accounts

## 5.2 Account database files
- `/etc/passwd` field structure
- `/etc/shadow` field structure
- `/etc/group` field structure
- `/etc/gshadow` purpose
- `/etc/login.defs`
- `/etc/default/useradd` where present
- `/etc/skel` and skeleton files
- Why password hashes should not be stored in `/etc/passwd`

## 5.3 User commands
- `useradd -m`
- `useradd -s`
- `useradd -G`
- `usermod -aG`
- `usermod -s`
- `usermod -L` and `usermod -U`
- `userdel` and `userdel -r`
- `passwd`
- `chage -l`, `chage -M`, `chage -E`
- `id`, `groups`, `whoami`
- `who`, `w`, `last`, `lastlog` where available
- `su - username`
- `loginctl` for session inspection

## 5.4 Practical user exercises
```bash
sudo useradd -m -s /bin/bash trainee01
sudo passwd trainee01
id trainee01
sudo usermod -aG sudo trainee01       # Ubuntu/Debian
sudo usermod -aG wheel trainee01      # RHEL-family
sudo chage -l trainee01
```
Use the appropriate administrative group for the distribution. Verify the actual sudo policy before assuming group membership grants access.

---

# 06 · Groups and permissions: complete detailed breakdown

## 6.1 Ownership model
Every ordinary Linux file has:
- An owning user (user owner)
- An owning group (group owner)
- Permission bits for the owner, group and others

Learn the difference between:
- File owner and current process user
- Primary group and supplementary groups
- Effective UID (EUID) and real UID (RUID)
- Effective GID and supplementary group list
- Root privileges and capabilities

Useful commands:
```bash
id
whoami
groups
ls -l
stat filename
namei -l /path/to/file
```

## 6.2 Read, write and execute on regular files

| Permission | Letter | Numeric value | Meaning |
|---|---|---:|---|
| Read | `r` | 4 | Read file contents |
| Write | `w` | 2 | Modify file contents |
| Execute | `x` | 1 | Execute the file as a program/script, subject to other requirements |
| None | `-` | 0 | No permission |

Examples:
- `r--` = 4: read only
- `-w-` = 2: write only
- `--x` = 1: execute only
- `rw-` = 6: read and write
- `r-x` = 5: read and execute
- `-wx` = 3: write and execute
- `rwx` = 7: read, write and execute
- `---` = 0: no permissions

## 6.3 Read, write and execute on directories

Directory permissions have different meanings from regular-file permissions:

- `r` on a directory: list directory entry names
- `w` on a directory: create, remove and rename entries, subject to execute permission and other controls
- `x` on a directory: search/traverse the directory and access entries when their names are known
- `r-x`: list and traverse
- `--x`: traverse when the entry name is known, but cannot list names
- `rw-` without `x`: generally cannot use the directory normally because it cannot be traversed
- `rwx`: list, create/remove/rename entries and traverse

Important: deleting a file is primarily controlled by permissions on its parent directory, not by the file's own write bit. Sticky-bit rules and ACLs can further restrict operations.

## 6.4 Understanding `ls -l`
Example:
```text
-rwxr-x--- 1 alice developers 1200 Dec 10 09:30 deploy.sh
```
Breakdown:
- `-`: regular file type
- `rwx`: owner `alice` can read, write and execute
- `r-x`: members of group `developers` can read and execute
- `---`: other users have no permissions
- `1`: hard-link count
- `alice`: owning user
- `developers`: owning group
- `1200`: file size in bytes
- `Dec 10 09:30`: displayed modification time
- `deploy.sh`: filename

The first character can represent `-` regular file, `d` directory, `l` symbolic link, `b` block device, `c` character device, `p` FIFO or `s` socket.

## 6.5 Numeric permission calculation

The three digits represent owner, group and others.

Example:
```text
chmod 750 deploy.sh
```
- Owner: 7 = 4 + 2 + 1 = `rwx`
- Group: 5 = 4 + 1 = `r-x`
- Others: 0 = `---`
- Final mode: `rwxr-x---`

More examples:
```bash
chmod 644 notes.txt       # rw-r--r--
chmod 600 private.txt     # rw-------
chmod 640 report.txt      # rw-r-----
chmod 755 script.sh       # rwxr-xr-x
chmod 750 admin-tool.sh   # rwxr-x---
chmod 700 private-dir     # rwx------
chmod 775 shared-dir      # rwxrwxr-x
chmod 2775 team-dir       # SGID + rwxrwxr-x
chmod 1777 shared-tmp     # sticky bit + rwxrwxrwx
```

## 6.6 Symbolic permission changes
- `u`: owner/user
- `g`: group
- `o`: others
- `a`: all
- `+`: add permission
- `-`: remove permission
- `=`: set exact permission class

Examples:
```bash
chmod u+x script.sh
chmod g-w report.txt
chmod o-rwx private.txt
chmod u=rw,g=r,o= file.txt
chmod a+r public.txt
chmod -R u+rwX project/
```
Understand the difference between lowercase `x` and capital `X`. Capital `X` adds execute/search permission to directories and to files that already have an execute bit set.

## 6.7 Recursive permission changes
- `chmod -R`
- `chown -R`
- `chgrp -R`
- Why recursive changes can be dangerous
- Difference between `-R` and `--reference`
- Using `find` to apply permissions selectively
- Avoid changing permissions blindly on system directories

Example:
```bash
sudo chown -R alice:developers /srv/project
sudo find /srv/project -type d -exec chmod 2775 {} \;
sudo find /srv/project -type f -exec chmod 664 {} \;
```

## 6.8 Ownership commands
```bash
sudo chown alice file.txt
sudo chown alice:developers file.txt
sudo chown :developers file.txt
sudo chgrp developers file.txt
sudo chown --reference=template.txt newfile.txt
```
Learn ownership changes on files, directories and symbolic links, including the difference between following a symlink and changing the link itself.

## 6.9 Special permission bits

### SUID (Set User ID)
- Numeric special bit: 4
- Symbolic form: `u+s`
- On executable files, process may run with the file owner's effective UID
- Displayed as `s` in the owner's execute position
- Lowercase `s` means execute is set; uppercase `S` means execute is not set
- Security implications and why SUID executables must be audited
- SUID on directories is generally ignored on Linux

Example:
```bash
chmod u+s program
chmod 4755 program
ls -l program
```

### SGID (Set Group ID)
- Numeric special bit: 2
- Symbolic form: `g+s`
- On executable files, process may run with the file's group as its effective GID
- On directories, new files and subdirectories inherit the directory's group
- Useful for collaborative team directories
- Displayed as `s` in the group execute position, or `S` if execute is not set

Example:
```bash
sudo mkdir -p /srv/devteam
sudo chgrp developers /srv/devteam
sudo chmod 2775 /srv/devteam
```

### Sticky bit
- Numeric special bit: 1
- Symbolic form: `+t`
- Commonly used on shared writable directories
- Users generally may remove or rename only their own entries, unless privileged or otherwise authorised
- Displayed as `t` in the others execute position, or `T` if execute is not set

Example:
```bash
sudo chmod 1777 /shared-temp
ls -ld /shared-temp
```

## 6.10 Special-bit numeric examples
- `4755`: SUID + `rwxr-xr-x`
- `2755`: SGID + `rwxr-xr-x`
- `1777`: sticky bit + `rwxrwxrwx`
- `2775`: SGID + `rwxrwxr-x`
- `4644`: SUID + `rw-r--r--`, but no execute bit, so it does not provide normal SUID execution behaviour

## 6.11 umask and default permissions
- What umask does
- Per-process umask
- `umask` command
- Login defaults and shell startup files
- Directory base mode usually 0777
- Regular-file base mode usually 0666
- How umask removes permission bits
- Difference between umask and default ACL

Examples:
```bash
umask
umask 022
umask 027
umask 077
```
Typical results:
- Base directory mode 0777 with umask 022 becomes 0755
- Base file mode 0666 with umask 022 becomes 0644
- Base directory mode 0777 with umask 027 becomes 0750
- Base file mode 0666 with umask 027 becomes 0640

## 6.12 Access Control Lists (ACLs)
- Traditional owner/group/other permission model
- Access ACL vs default ACL
- ACL user entries
- ACL group entries
- Mask entry and effective ACL permissions
- `getfacl`
- `setfacl`
- `setfacl -m`
- `setfacl -x`
- `setfacl -b`
- `setfacl -R`
- Default ACL inheritance on directories
- ACL behaviour with chmod
- Filesystem support and mount options

Examples:
```bash
sudo setfacl -m u:bob:rw report.txt
getfacl report.txt
sudo setfacl -m g:developers:rwx /srv/project
sudo setfacl -m d:g:developers:rwx /srv/project
sudo setfacl -x u:bob report.txt
sudo setfacl -b report.txt
```

## 6.13 Permission troubleshooting
- Check each directory component with `namei -l`
- Check owner and group with `stat`
- Check supplementary groups with `id`
- Check ACLs with `getfacl`
- Check mount options
- Check SELinux/AppArmor denials
- Check read-only filesystem state
- Check parent-directory permissions
- Check process effective UID/GID
- Understand `Permission denied` vs `Read-only file system`

## 6.14 Permissions practical lab
1. Create users `alice`, `bob` and `charlie`.
2. Create group `developers` and add Alice and Bob.
3. Create `/srv/project` owned by `root:developers`.
4. Set directory mode to `2775` so new files inherit the group.
5. Create a shared report and test read/write access as each user.
6. Create a private directory with mode `700`.
7. Create an executable script with mode `750`.
8. Add an ACL granting Charlie read access to one report.
9. Create a sticky-bit shared directory and test file deletion as different users.
10. Inspect every result with `ls -l`, `stat`, `id` and `getfacl`.

---

# 07 · Sudo and privilege management: detailed breakdown

- Root UID 0 and the superuser account
- `sudo command` vs `sudo -i` vs `sudo -s`
- `su` vs `su -`
- Sudo authentication and timestamp caching
- `/etc/sudoers` syntax
- `/etc/sudoers.d/` drop-in configuration
- `visudo` syntax validation and safe editing
- `User_Alias`, `Runas_Alias`, `Host_Alias`, `Cmnd_Alias`
- Command-specific privilege rules
- Group-based privilege rules
- Ubuntu `sudo` group and RHEL-family `wheel` group
- `NOPASSWD` and its security implications
- `sudo -l` to list allowed commands
- `sudo -u` to run as another user
- Sudo logs and audit trail
- Avoiding unrestricted `NOPASSWD: ALL`
- Principle of least privilege

Example sudoers entries, to be added with `visudo` or a validated drop-in file:
```text
%developers ALL=(root) /usr/bin/systemctl status nginx
%developers ALL=(root) /usr/bin/systemctl restart nginx
alice ALL=(ALL:ALL) ALL
```
Validate command paths with `command -v` and understand that command arguments and wildcards in sudo rules require careful security review.

---

# 08 · Text processing and pipelines: detailed breakdown

## 8.1 Search and filter
- `grep`, `grep -i`, `grep -v`, `grep -n`, `grep -r`
- Fixed-string vs regular-expression search
- Basic and extended regular expressions
- Anchors: `^` and `$`
- Character classes and ranges
- Quantifiers and groups
- `find -name`, `-type`, `-size`, `-mtime`, `-user`
- `find -exec`
- `xargs` and safe handling of filenames

## 8.2 Text transformation
- `cut -d` and `cut -f`
- `sort`, `sort -n`, `sort -k`
- `uniq`, `uniq -c`, `uniq -d`
- `tr`
- `paste`
- `join`
- `column`
- `fold`
- `fmt`
- `sed` substitution, deletion and address ranges
- `awk` fields, records, patterns and actions
- `awk` variables, `BEGIN`, `END` and field separators

## 8.3 Redirection and pipelines
- File descriptor 0, 1 and 2
- Standard input, standard output and standard error
- Overwrite vs append redirection
- Redirecting stderr separately
- Combining stdout and stderr
- Pipes and pipeline exit status
- `set -o pipefail`
- `tee`
- Here documents and here strings
- Process substitution
- Command substitution

Examples:
```bash
grep -i "error" /var/log/syslog
ps aux | sort -k 3 -nr | head
df -h | tee disk-report.txt
find /var/log -type f -name "*.log"
awk -F: '{print $1}' /etc/passwd
sed 's/old/new/g' sample.txt
```

---

# 09 · Package management: detailed breakdown

## 9.1 Package concepts
- Package, package manager and repository
- Package metadata
- Dependencies and reverse dependencies
- Repository signing and GPG keys
- Package cache
- Package version and release
- Architecture: amd64, arm64 and others
- Repository priority and pinning
- Package holds and exclusions
- Offline package installation

## 9.2 APT and DPKG
- `apt update` vs `apt upgrade`
- `apt full-upgrade`
- `apt install`, `remove`, `purge`
- `apt autoremove`, `autoclean`, `clean`
- `apt search`, `show`, `policy`
- `dpkg -i`, `-l`, `-L`, `-S`
- Fixing broken dependencies
- Repository files and deb822 `.sources` format
- Keyrings and `signed-by`
- Package pinning

## 9.3 DNF and RPM
- `dnf install`, `remove`, `upgrade`
- `dnf search`, `info`, `list`
- `dnf provides`
- `dnf history` and rollback limitations
- `dnf repolist`
- `dnf config-manager`
- `rpm -ivh`, `-Uvh`, `-e`
- `rpm -qa`, `-qi`, `-ql`, `-qf`
- RPM verification with `rpm -V`
- Repository `.repo` files
- GPG key verification
- EPEL and additional repositories

---

# 10 · Processes and systemd: detailed breakdown

## 10.1 Process concepts
- Program vs process
- PID and PPID
- Process tree
- Foreground and background jobs
- Process states: running, sleeping, stopped, zombie
- Daemons and services
- Threads
- Signals: HUP, INT, QUIT, KILL, TERM, STOP, CONT
- Graceful termination vs forced termination
- CPU and memory process usage
- Process priority and nice value

## 10.2 Process commands
- `ps -ef`, `ps aux`
- `top`, `htop`
- `pstree`
- `pgrep`, `pkill`
- `kill`, `killall`
- `jobs`, `bg`, `fg`
- `nohup`
- `nice`, `renice`
- `/proc/PID`
- `lsof`
- `fuser`
- `time` and `timeout`

## 10.3 systemd components
- PID 1 and systemd
- Unit types: service, socket, target, timer, mount, automount, path, device, slice, scope and swap
- Unit dependencies: `Requires`, `Wants`, `After`, `Before`, `Conflicts`
- Unit states and active/sub states
- `systemctl status`
- `systemctl cat`
- `systemctl list-units`
- `systemctl list-unit-files`
- `systemctl daemon-reload`
- `systemctl enable`, `disable`, `mask`, `unmask`
- Service restart policies
- Environment variables in unit files
- Drop-in overrides
- `journalctl -u`
- Boot and target troubleshooting

---

# 11 · Storage and filesystems: detailed breakdown

## 11.1 Disk identification
- `/dev/sda`, `/dev/vda`, `/dev/nvme0n1`
- Disk vs partition
- Logical and physical sector size
- Device mapper
- `/dev/mapper`
- `lsblk -f`
- `blkid`
- `udevadm`
- Persistent device naming and UUIDs

## 11.2 Partitioning
- MBR partition table
- GPT partition table
- Primary, extended and logical partitions in MBR
- GPT partition types and GUIDs
- `fdisk`, `gdisk`, `parted`
- Partition alignment
- Kernel partition table reread
- `partprobe`
- Swap partition and swap file

## 11.3 Filesystems
- Filesystem creation and labels
- ext4 features and journaling
- XFS features and growth behaviour
- inode and block concepts
- Mount points
- Mount options: `defaults`, `ro`, `rw`, `noexec`, `nosuid`, `nodev`
- `/etc/fstab` fields
- UUID-based mounts
- `findmnt`
- `mount`, `umount`
- `fsck` and `xfs_repair`
- Filesystem growth and limits

## 11.4 LVM
- PV, VG and LV relationship
- Physical extents and logical extents
- `pvcreate`, `pvremove`, `pvs`, `pvdisplay`
- `vgcreate`, `vgextend`, `vgreduce`, `vgs`
- `lvcreate`, `lvextend`, `lvreduce`, `lvremove`, `lvs`
- Thin provisioning
- LVM snapshots
- Extending ext4 with `resize2fs`
- Growing XFS with `xfs_growfs`
- Safe capacity planning and backup before changes

## 11.5 Additional storage
- RAID 0, 1, 5, 6 and 10 concepts
- Software RAID with `mdadm`
- NFS exports and clients
- Samba shares and SMB
- iSCSI initiator and target concepts
- Multipath I/O
- Disk quotas
- Storage performance and I/O latency

---

# 12 · Networking: detailed breakdown

## 12.1 Network foundations
- OSI layers and TCP/IP layers
- Ethernet frames and MAC addresses
- ARP and neighbour discovery
- IPv4 address classes as historical context
- CIDR and subnet masks
- Network, host and broadcast addresses
- Default gateway
- Routing table and longest-prefix match
- TCP handshake and connection states
- UDP datagrams
- Common ports: SSH 22, DNS 53, HTTP 80, HTTPS 443
- DHCP lease process
- DNS records: A, AAAA, CNAME, MX, TXT, PTR, NS, SOA

## 12.2 Linux networking configuration
- Network interfaces and link state
- `ip addr`, `ip link`, `ip route`, `ip neigh`
- NetworkManager connection profiles
- `nmcli` device and connection commands
- `nmtui`
- Netplan YAML
- Static IP, DHCP and DNS settings
- Routing and persistent routes
- Bonding, bridging and VLANs
- Hostname resolution and `/etc/hosts`
- Resolver services and `/etc/resolv.conf`

## 12.3 Troubleshooting tools
- `ping`
- `tracepath`, `traceroute`, `mtr`
- `ss -tulpn`
- `curl -v`
- `wget`
- `dig`, `host`, `nslookup`
- `tcpdump`
- `nc`
- `nmap`
- `ip route get`
- `ethtool`
- `resolvectl`
- Packet capture filters and basic TCP analysis

---

# 13 · Linux security: detailed breakdown

## 13.1 SSH security
- OpenSSH client and server
- `/etc/ssh/sshd_config`
- SSH host keys
- User key pairs
- Public-key authentication
- `ssh-keygen`, `ssh-copy-id`
- `authorized_keys` and `known_hosts`
- Host key verification
- SSH agent and agent forwarding risks
- `AllowUsers`, `AllowGroups`
- Password and root login policies
- SSH port forwarding
- SCP and SFTP
- SSH logs and authentication troubleshooting

## 13.2 Firewalls
- Packet filtering concepts
- Stateful vs stateless filtering
- Inbound and outbound rules
- UFW profiles and rules
- firewalld zones, services and rich rules
- Runtime vs permanent firewalld configuration
- iptables tables and chains
- nftables tables, chains and rules
- NAT and port forwarding
- Firewall troubleshooting and rule ordering

## 13.3 SELinux
- Mandatory Access Control (MAC)
- SELinux enabled states: enforcing, permissive, disabled
- SELinux policy types
- Security contexts: user, role, type, level
- `ls -Z`, `ps -Z`
- `getenforce`, `sestatus`, `setenforce`
- `restorecon`, `chcon`
- `semanage fcontext`
- `getsebool`, `setsebool`
- `ausearch`, `audit2why`
- AVC denials and troubleshooting
- Why disabling SELinux is not a preferred troubleshooting shortcut

## 13.4 AppArmor and other controls
- AppArmor profiles
- Enforce and complain modes
- `aa-status`
- Profile management
- Linux capabilities
- `getcap`, `setcap`
- PAM authentication stack
- Password quality and account lockout policies
- `auditd` rules and audit searches
- Security updates and vulnerability scanning
- File integrity monitoring
- CIS benchmark concepts

---

# 14 · Logging and monitoring: detailed breakdown

## 14.1 Log sources
- System logs
- Authentication logs
- Kernel logs
- Application logs
- Web server access and error logs
- Audit logs
- Boot logs
- Service-specific logs
- Structured vs unstructured logs
- Timestamp, severity, facility and message fields

## 14.2 Log management
- rsyslog configuration
- Syslog facilities and priorities
- `journalctl`
- Persistent vs volatile journal
- `journalctl -b`, `-u`, `-p`, `--since`, `--until`
- logrotate configuration
- Rotation frequency, retention and compression
- `copytruncate` trade-offs
- Searching compressed logs
- Centralised logging concepts

## 14.3 Monitoring metrics
- CPU utilisation, load and context switches
- Memory available, cache, swap and paging
- Disk space, inode usage and I/O latency
- Network throughput, errors and drops
- Process count and service status
- Filesystem capacity thresholds
- Metrics vs logs vs traces
- Alert thresholds, labels and notification routing

## 14.4 Monitoring tools
- Prometheus server architecture
- PromQL basics
- Exporters and scrape targets
- Node Exporter
- Grafana data sources and dashboards
- Alert rules and Alertmanager
- OpenTelemetry Collector, receivers, processors, exporters and pipelines
- Zabbix server, agent, items, triggers, templates and actions
- Telegraf agents and InfluxDB concepts
- Dashboard design and alert fatigue

---

# 15 · Bash scripting: detailed breakdown

## 15.1 Script foundations
- Shebang: `#!/usr/bin/env bash`
- Executable bit and script invocation
- Variables and quoting
- Local and exported variables
- Positional parameters `$0`, `$1`, `$@`, `$#`
- Exit status `$?`
- `read` and input validation
- Arithmetic expansion
- Command substitution
- Here documents

## 15.2 Logic and data structures
- `if`, `elif`, `else`
- `case`
- `for`, `while`, `until`
- `break`, `continue`
- Functions and return status
- Indexed and associative arrays
- String length and substring operations
- Pattern matching and regular expressions
- File and directory tests
- Numeric and string comparisons

## 15.3 Robust scripting
- `set -e`, `set -u`, `set -o pipefail` and their caveats
- Error handling and explicit status checks
- `trap` for cleanup
- Temporary files and `mktemp`
- Logging functions
- Debugging with `bash -x`
- Input validation
- Idempotency
- Lock files and concurrent execution
- ShellCheck and code review
- Safe handling of filenames and spaces

---

# 16 · Backup and disaster recovery: detailed breakdown

- Backup scope and data classification
- Recovery Point Objective (RPO)
- Recovery Time Objective (RTO)
- Full, incremental and differential backups
- File-level and image-level backups
- `tar`, `gzip`, `bzip2`, `xz`
- `rsync` archive, delete and dry-run options
- SSH-based remote backup
- Backup encryption
- Retention policy
- Offsite and immutable backups
- Backup monitoring and failure notification
- Restore individual files
- Restore an entire filesystem
- Bare-metal recovery concepts
- Test restores and recovery documentation

---

# 17 · Boot and kernel: detailed breakdown

## 17.1 Boot sequence
- Firmware initialisation
- POST
- BIOS boot process
- UEFI firmware and EFI System Partition
- GRUB2 stages and configuration
- Kernel image and boot parameters
- initramfs / initrd
- Root filesystem discovery and mount
- systemd as PID 1
- Default target and service startup
- Boot logs and timing analysis

## 17.2 Boot recovery
- GRUB menu editing
- Kernel selection
- Single-user and rescue mode concepts
- Emergency mode
- Root password recovery procedures
- Filesystem check and repair
- initramfs regeneration
- GRUB configuration regeneration
- Bootloader installation and recovery
- Recovery console and rescue media

## 17.3 Kernel management
- Kernel version and release string
- Kernel modules and dependencies
- `lsmod`, `modprobe`, `modinfo`, `rmmod`
- Module configuration
- `/lib/modules`
- `sysctl` runtime and persistent settings
- `/etc/sysctl.conf` and `/etc/sysctl.d/`
- `/proc/sys`
- Kernel command-line parameters
- Kernel logs and panic concepts
- Kernel update and rollback planning

---

# 18 · Virtualisation and containers: detailed breakdown

## 18.1 KVM and QEMU
- CPU virtualisation extensions
- KVM kernel modules
- QEMU machine emulation
- Libvirt management layer
- `virsh` lifecycle commands
- `virt-install`
- Virtual machine XML
- Virtual networks: NAT, isolated and bridged
- Virtual disk formats: raw and qcow2
- Storage pools and volumes
- Snapshots and checkpoints
- Console access and guest agent

## 18.2 Container foundations
- Image vs container
- Image layers and copy-on-write
- Container registry
- Container runtime
- Namespaces: PID, network, mount, IPC, UTS and user
- Control groups (cgroups)
- Linux capabilities
- Seccomp
- Container root filesystem
- Bind mounts and named volumes
- Bridge and host networking
- Port publishing
- Container health checks

## 18.3 Docker
- Docker daemon and client
- Docker context
- `docker pull`, `run`, `ps`, `exec`, `logs`
- `stop`, `start`, `restart`, `rm`
- `images`, `inspect`, `stats`
- Dockerfile instructions: FROM, RUN, COPY, ADD, WORKDIR, ENV, ARG, USER, EXPOSE, CMD, ENTRYPOINT
- Build context and `.dockerignore`
- Multi-stage builds
- Image tags and digest
- Docker volumes and bind mounts
- Bridge networks and DNS
- Compose services, networks, volumes and environment
- Registry login, push and pull
- Image scanning and non-root containers

## 18.4 Podman
- Daemonless architecture
- Rootless containers
- Podman CLI compatibility
- Pods
- Image management
- Volumes and networks
- Quadlet and systemd integration
- Registries configuration
- Podman Compose compatibility considerations

---

# 19 · Git and GitHub: detailed breakdown

- Git working tree, staging area and repository
- `.git` directory
- `git init`, `clone`, `status`
- `add`, `commit`, `log`, `show`, `diff`
- Branches and branch naming
- `switch`, `checkout`, `merge`, `rebase`
- Merge conflicts and resolution
- `fetch`, `pull`, `push`
- Remote tracking branches
- `stash`, `restore`, `reset`, `revert`
- Tags and releases
- `.gitignore`
- README structure and Markdown
- GitHub repository visibility
- Pull requests and code reviews
- Issues, milestones and project boards
- SSH keys and HTTPS authentication
- Personal access tokens and secret protection
- GitHub Actions workflows, jobs, steps and runners

---

# 20 · Ansible: detailed breakdown

- Control node and managed nodes
- SSH connectivity and privilege escalation
- Inventory: static and dynamic
- INI and YAML inventory
- Host and group variables
- Ad-hoc commands
- Modules and module documentation
- Playbooks, plays, tasks and handlers
- Idempotency
- Facts and fact gathering
- Variables, precedence and scope
- `register`, `when`, `loop`, `changed_when`, `failed_when`
- Templates with Jinja2
- Files, handlers and templates
- Roles and role directory structure
- Collections
- Ansible Vault
- Tags and check mode
- Error handling and blocks
- Ansible Navigator and execution environments
- AWX / Automation Controller concepts
- Automated patching, users, packages and services

---

# 21 · Terraform: detailed breakdown

- Infrastructure as Code principles
- Declarative vs imperative configuration
- Providers and provider versions
- Resources and data sources
- Input variables and variable types
- Locals and outputs
- Expressions, functions and conditionals
- `count` and `for_each`
- Resource dependencies
- `terraform init`, `fmt`, `validate`
- `plan`, `apply`, `destroy`
- State files and state locking
- Remote backends
- Sensitive variables and secrets
- Modules and module versioning
- Workspaces
- Importing existing resources
- Drift detection
- Lifecycle meta-arguments
- `moved` and `import` blocks
- Policy as code concepts
- Terraform testing concepts

---

# 22 · CI/CD: detailed breakdown

- Source control triggers
- Build, test, package and deploy stages
- Pipeline as code
- Build agents and runners
- Jenkins controller and agents
- Jenkins jobs and pipelines
- Declarative and scripted pipeline concepts
- GitLab pipeline, stages, jobs and runners
- GitHub Actions workflows, events and actions
- Environment variables and secrets
- Artifact repositories
- Container image build and publish
- Deployment environments
- Approval gates
- Blue-green and canary deployment
- Rollback and release verification
- Pipeline logs and troubleshooting
- Software supply-chain security

---

# 23 · Kubernetes: complete component-by-component breakdown

Kubernetes is a large platform. Learn its architecture first, then study each API object, networking layer, storage layer, security mechanism and operational component.

## 23.1 Kubernetes fundamentals and architecture
- Container orchestration
- Desired state and reconciliation loops
- Declarative API and API objects
- Cluster, control plane and worker node
- Kubernetes API and REST concepts
- `kubectl` and kubeconfig
- Namespaces and API groups
- Labels, selectors and annotations
- Controllers and operators
- Kubernetes release versions and version skew
- Container runtime interface (CRI)
- Container Network Interface (CNI)
- Container Storage Interface (CSI)
- Device Plugin interface

## 23.2 Control plane components

### kube-apiserver
- Main API entry point
- REST API
- Authentication
- Authorisation
- Admission control
- API validation and mutation
- API discovery
- API versioning
- Request handling and audit integration
- Health endpoints and readiness

### etcd
- Distributed key-value store
- Cluster state persistence
- Leader election and consensus concepts
- Quorum
- Snapshot and restore
- Backup and recovery
- Certificate-based client authentication
- Defragmentation and database health
- Protecting etcd data and encryption at rest

### kube-scheduler
- Watches for unscheduled Pods
- Scheduling queue
- Filtering feasible nodes
- Scoring candidate nodes
- Node selectors and affinity
- Pod affinity and anti-affinity
- Taints and tolerations
- Resource requests and capacity
- Topology spread constraints
- Priority classes and preemption
- Binding a Pod to a node

### kube-controller-manager
- Controller reconciliation loops
- Node controller
- Replication controller
- EndpointSlice controller
- Service account controller
- Namespace controller
- Job controller
- Deployment and ReplicaSet controllers through built-in controller logic
- Garbage collection
- Desired state vs actual state

### cloud-controller-manager
- Cloud provider integration
- Node lifecycle integration
- Route management
- Load balancer integration
- Cloud volume integration
- Cloud-specific controller separation
- When it is present and when it is not required

## 23.3 Worker node components

### kubelet
- Node agent
- PodSpec processing
- Pod lifecycle management
- Container runtime communication through CRI
- Volume mounting coordination
- Probe execution
- Node and Pod status reporting
- Static Pods
- Resource and node health reporting

### kube-proxy
- Service virtual IP implementation
- ClusterIP, NodePort and LoadBalancer traffic handling
- iptables mode
- IPVS mode where supported
- nftables mode availability depending on Kubernetes version and configuration
- Service routing and connection tracking
- Interaction with the cluster network plugin

### Container runtime
- containerd
- CRI-O
- Runtime sandbox and containers
- Image pulling and caching
- Runtime configuration
- `crictl` for runtime inspection
- Runtime socket and kubelet integration
- Docker Engine is not itself a CRI runtime in modern Kubernetes; Docker-built images can still be used

## 23.4 Kubernetes networking components and concepts
- Pod network model
- Pod-to-Pod communication
- Node-to-Pod communication
- Service networking
- Cluster DNS
- CNI plugins
- Container network interfaces
- IP address management (IPAM)
- Network namespaces and veth pairs
- Linux bridge and routing
- Overlay networks
- VXLAN concepts
- Calico
- Flannel
- Cilium
- kube-proxy and eBPF-based service handling
- CoreDNS
- NetworkPolicy
- Ingress controller
- Gateway API concepts
- External DNS concepts
- LoadBalancer integration
- Service traffic policies
- DNS search domains and service discovery

## 23.5 Core Kubernetes workload objects

### Pod
- Smallest deployable workload unit
- One or more containers
- Shared network namespace
- Shared volumes
- Pod IP
- Pod lifecycle phases
- Container states
- Restart policy
- Init containers
- Sidecar containers
- Ephemeral containers
- Pod conditions
- Pod QoS classes
- Pod resource requests and limits
- Pod disruption and termination lifecycle

### ReplicaSet
- Maintains a desired number of Pod replicas
- Label selectors
- Pod templates
- Scaling
- Relationship to Deployments

### Deployment
- Declarative application rollout
- ReplicaSet management
- Rolling updates
- Recreate strategy
- Rollout history
- Rollback
- Pause and resume rollout
- Revision and rollout status
- Scaling and replica management

### StatefulSet
- Stable Pod identity
- Ordered deployment and scaling
- Stable network identity
- Persistent volume association
- Update strategies
- Headless Service relationship

### DaemonSet
- Runs a Pod on selected nodes
- Node selectors and affinity
- Tolerations
- Rolling updates
- Typical use cases: node agents, logging and monitoring

### Job
- Run-to-completion workloads
- Completions and parallelism
- Backoff limit
- Active deadline
- TTL after finished
- Job status and failure handling

### CronJob
- Scheduled Jobs
- Cron schedule syntax
- Concurrency policy
- Starting deadline
- Suspend and resume
- Job history limits
- Time-zone considerations

### Other workload patterns
- Static Pods
- Bare Pods and why controllers are usually preferred
- Operator-managed custom workloads
- Custom Resource Definitions (CRDs)

## 23.6 Kubernetes Services and traffic exposure
- ClusterIP
- NodePort
- LoadBalancer
- ExternalName
- Headless Service
- Service selectors
- EndpointSlices
- Port, targetPort and nodePort
- Session affinity
- Internal traffic policy
- External traffic policy
- Service DNS names
- Service discovery
- Port-forwarding for development and troubleshooting

## 23.7 Kubernetes configuration and secrets
- ConfigMap
- Secret
- Environment variable injection
- ConfigMap and Secret volumes
- `env`, `envFrom`
- Immutable ConfigMaps and Secrets
- Secret types
- ImagePullSecrets
- ServiceAccount token projection
- Secret encryption at rest
- External secret management integrations
- Configuration rollout patterns
- Avoiding secrets in Git repositories

## 23.8 Kubernetes storage
- Ephemeral container filesystems
- `emptyDir`
- `hostPath` and its risks
- PersistentVolume (PV)
- PersistentVolumeClaim (PVC)
- StorageClass
- Dynamic provisioning
- Static provisioning
- Access modes: RWO, ROX, RWX and RWOP, depending on volume support
- Reclaim policies: Retain, Delete and Recycle (deprecated/removed in modern releases)
- Volume binding modes
- CSI drivers
- Volume snapshots and snapshot classes
- Volume expansion
- StatefulSet volume claim templates
- Local persistent volumes
- NFS and cloud block/file storage integrations
- Mount options and filesystem permissions

## 23.9 Kubernetes scheduling and resource management
- CPU and memory requests
- CPU and memory limits
- Ephemeral storage requests and limits
- ResourceQuota
- LimitRange
- QoS classes: Guaranteed, Burstable and BestEffort
- Node selectors
- Node affinity and anti-affinity
- Pod affinity and anti-affinity
- Taints and tolerations
- Topology spread constraints
- PriorityClass
- Preemption
- Pod overhead
- Extended resources and device plugins
- Horizontal Pod Autoscaler (HPA)
- Vertical Pod Autoscaler (VPA) concepts
- Cluster Autoscaler concepts

## 23.10 Health checks and application lifecycle
- Startup probe
- Liveness probe
- Readiness probe
- HTTP, TCP, exec and gRPC probe types where supported
- Probe initial delay, period, timeout and thresholds
- Container lifecycle hooks
- Graceful termination
- `terminationGracePeriodSeconds`
- PodDisruptionBudget
- Rolling update maxSurge and maxUnavailable
- Graceful application shutdown

## 23.11 Kubernetes security
- Authentication and authorisation
- RBAC
- Role and ClusterRole
- RoleBinding and ClusterRoleBinding
- ServiceAccount
- Kubernetes API access
- kubeconfig contexts and users
- TLS certificates
- Certificate Authority
- Certificate rotation
- Secrets and encryption at rest
- Pod Security Standards
- Pod Security Admission
- Security contexts
- runAsUser and runAsGroup
- runAsNonRoot
- readOnlyRootFilesystem
- allowPrivilegeEscalation
- Linux capabilities
- seccomp profiles
- AppArmor integration
- NetworkPolicy
- Image provenance and scanning
- Admission controllers
- Validating and mutating admission webhooks
- Audit logging
- Least privilege and workload isolation

## 23.12 Kubernetes namespaces and multi-tenancy
- Default namespace
- kube-system
- kube-public
- kube-node-lease
- Creating and deleting namespaces
- Namespace-scoped resources
- Cluster-scoped resources
- ResourceQuota per namespace
- LimitRange per namespace
- RBAC per namespace
- Namespace labels and Pod Security Admission labels
- Network isolation considerations
- Multi-tenant cluster design

## 23.13 Ingress and Gateway API
- Ingress resource
- IngressClass
- Ingress controller
- Host-based routing
- Path-based routing
- TLS termination
- TLS Secrets
- Nginx Ingress Controller concepts
- Other ingress controller options
- Ingress annotations and controller-specific behaviour
- Gateway API: GatewayClass, Gateway, HTTPRoute and related resources
- Service exposure and external load balancers
- Ingress troubleshooting

## 23.14 Helm and application packaging
- Helm charts
- Chart.yaml
- values.yaml
- templates directory
- `_helpers.tpl`
- Chart dependencies
- Release lifecycle
- `helm install`, `upgrade`, `rollback`, `uninstall`
- Values overrides
- Template rendering
- Helm repositories
- Chart version vs application version
- Helm hooks
- Chart testing and security review

## 23.15 Kubernetes observability
- Kubernetes events
- Container logs
- Pod and node metrics
- Metrics Server
- `kubectl top`
- Prometheus Operator concepts
- kube-state-metrics
- Node Exporter
- Prometheus scraping
- Grafana dashboards
- Alertmanager
- OpenTelemetry
- Distributed tracing
- Centralised logging
- Fluent Bit and Fluentd
- Loki and Elasticsearch/OpenSearch concepts
- Control plane metrics
- Audit logs
- SLI, SLO and SLA concepts

## 23.16 Kubernetes troubleshooting commands
```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE
kubectl logs POD_NAME -c CONTAINER_NAME -n NAMESPACE
kubectl logs POD_NAME --previous -n NAMESPACE
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get svc,ep,endpointslices -A
kubectl get deploy,rs,sts,ds,job,cronjob -A
kubectl get pv,pvc,storageclass -A
kubectl auth can-i create pods -n NAMESPACE
kubectl exec -it POD_NAME -n NAMESPACE -- sh
kubectl rollout status deployment/DEPLOYMENT -n NAMESPACE
kubectl rollout history deployment/DEPLOYMENT -n NAMESPACE
kubectl describe node NODE_NAME
```

Learn how to investigate:
- Pending Pods
- ImagePullBackOff and ErrImagePull
- CrashLoopBackOff
- CreateContainerConfigError
- OOMKilled
- FailedScheduling
- Node NotReady
- DNS resolution failures
- Service endpoints missing
- NetworkPolicy blocking traffic
- PVC stuck Pending
- Mount and attach failures
- Failed readiness and liveness probes
- Failed rollouts
- Certificate expiry
- API server unavailability
- etcd health and backup failures

## 23.17 Kubernetes installation and cluster lifecycle
- kubeadm architecture
- Container runtime installation
- `kubeadm init`
- kubeconfig setup
- CNI installation
- Worker node join
- `kubeadm token`
- Certificate and token management
- Cluster upgrade planning
- `kubeadm upgrade`
- Node drain and uncordon
- Control plane backup
- etcd snapshot and restore
- Cluster reset
- Version compatibility and upgrade order
- Managed Kubernetes vs self-managed Kubernetes

## 23.18 Kubernetes extensibility and advanced topics
- Custom Resource Definitions (CRDs)
- Custom controllers
- Operators and reconciliation
- Admission webhooks
- API aggregation
- Finalizers and owner references
- Garbage collection
- Leases and leader election
- Dynamic admission control
- Service meshes: Istio, Linkerd concepts
- eBPF and Cilium concepts
- Multi-cluster management
- Federation concepts
- GitOps with Argo CD and Flux
- Policy engines such as Kyverno and OPA Gatekeeper
- Backup tools such as Velero
- Cluster API concepts

## 23.19 Kubernetes practical learning sequence
1. Install a local cluster using a suitable learning environment.
2. Learn Pods, labels, selectors and namespaces.
3. Deploy an application with a Deployment.
4. Expose it using ClusterIP and NodePort Services.
5. Configure ConfigMaps and Secrets.
6. Add readiness, liveness and startup probes.
7. Configure requests, limits and resource quotas.
8. Deploy StatefulSets with persistent storage.
9. Practise Jobs, CronJobs and DaemonSets.
10. Configure Ingress or Gateway API with a controller.
11. Configure RBAC and ServiceAccounts.
12. Apply NetworkPolicies with a compatible CNI.
13. Install Helm and deploy a chart.
14. Add monitoring, dashboards and alerting.
15. Troubleshoot deliberately introduced failures.
16. Practise upgrades, backups and recovery.

---

# 24 · Cloud computing: detailed breakdown

- Cloud service models: IaaS, PaaS, SaaS
- Deployment models: public, private, hybrid and multi-cloud
- Regions, availability zones and fault domains
- Compute instances and machine images
- Block, file and object storage
- Virtual networks, subnets and route tables
- Internet and NAT gateways
- Firewalls and security groups
- Identity and access management
- Load balancers
- Autoscaling
- DNS and certificates
- Monitoring, logging and alerting
- Backup, snapshots and disaster recovery
- Cloud cost models, budgets and tagging
- Shared responsibility model

---

# 25 · Enterprise Linux: detailed breakdown

- Enterprise distribution lifecycle
- Subscription and entitlement concepts
- Repository lifecycle and content views
- Satellite and lifecycle management concepts
- Red Hat Insights
- Centralised identity management
- LDAP directory services
- Kerberos authentication
- Active Directory integration
- SSSD
- NFS and enterprise storage
- Patch orchestration and maintenance windows
- Configuration compliance
- High availability clustering
- Load balancing
- Service-level objectives
- Change, incident and problem management
- Operational runbooks and handover documentation

---

# 26 · Advanced engineering: detailed breakdown

## 26.1 Advanced networking
- Static and dynamic routing
- VLAN tagging
- NIC bonding modes
- Linux bridges
- Network namespaces
- Virtual Ethernet pairs
- IP forwarding
- Source and destination NAT
- Policy-based routing
- Traffic shaping and QoS
- MTU and jumbo frames
- Reverse proxy architecture
- HAProxy and Nginx
- Packet capture and flow analysis

## 26.2 High availability
- Active-passive and active-active
- Failover and fencing concepts
- Quorum and split-brain prevention
- Keepalived and VRRP
- Pacemaker and Corosync
- Cluster resources and constraints
- Shared storage considerations
- Health checks
- Load balancer health monitoring
- Failure testing and recovery validation

## 26.3 Performance engineering
- CPU utilisation and run queue
- Context switching
- Memory pressure and swapping
- Page cache and buffers
- Disk IOPS, throughput and latency
- Filesystem performance
- Network throughput and retransmissions
- `perf` and performance counters
- `strace` and system-call analysis
- `lsof` and open file descriptors
- Benchmarking methodology
- Baselines and capacity planning

## 26.4 Advanced troubleshooting methodology
- Define impact and scope
- Establish a timeline
- Check recent changes
- Gather logs and metrics
- Form and test hypotheses
- Isolate layers: hardware, OS, network, storage, application
- Mitigate safely
- Identify root cause
- Document corrective and preventive actions
- Validate recovery and monitor for recurrence

---

# 27 · Cross-topic command reference

| Task | Useful commands |
|---|---|
| OS and kernel info | `cat /etc/os-release`, `uname`, `hostnamectl` |
| Files and directories | `ls`, `find`, `stat`, `file`, `tree` |
| Users and groups | `useradd`, `usermod`, `id`, `groupadd` |
| Permissions | `chmod`, `chown`, `chgrp`, `getfacl`, `setfacl` |
| Sudo | `sudo`, `visudo`, `sudo -l` |
| Packages | `apt`, `dpkg`, `dnf`, `rpm` |
| Processes | `ps`, `top`, `pgrep`, `kill`, `nice` |
| Services | `systemctl`, `journalctl` |
| Disks | `lsblk`, `blkid`, `fdisk`, `parted` |
| Filesystems | `mount`, `umount`, `findmnt`, `df`, `du` |
| LVM | `pvs`, `vgs`, `lvs`, `pvcreate`, `vgcreate`, `lvcreate` |
| Networking | `ip`, `ss`, `ping`, `dig`, `curl`, `tcpdump` |
| Security | `firewall-cmd`, `ufw`, `getenforce`, `ausearch` |
| Logs | `journalctl`, `grep`, `awk`, `sed`, `logrotate` |
| Monitoring | `free`, `vmstat`, `iostat`, `sar`, `uptime` |
| Scheduling | `crontab`, `at`, `systemctl` |
| Backup | `tar`, `rsync`, `gzip`, `xz` |
| Containers | `docker`, `podman`, `crictl` |
| Git | `git status`, `add`, `commit`, `branch`, `merge`, `push` |
| Kubernetes | `kubectl`, `helm` |
| Automation | `ansible`, `ansible-playbook`, `terraform` |

---

# 28 · How to study each small topic

Use this repeatable method for every command, component or concept:

1. **Define it:** Write a one- or two-sentence explanation in your own words.
2. **Understand the purpose:** Identify the problem it solves.
3. **Learn the vocabulary:** Record related terms and component names.
4. **Read the manual:** Start with `man COMMAND` or official documentation.
5. **Practise a basic example:** Run it in a test VM.
6. **Practise a realistic example:** Use it in a small administration task.
7. **Break and troubleshoot:** Create a safe failure and diagnose it.
8. **Record the result:** Save commands, expected output and lessons learned.
9. **Teach it back:** Explain the concept without reading your notes.
10. **Build with it:** Use the skill in a larger project.

## Suggested notes template

```markdown
# Topic: [Name]

## Definition
What is it?

## Why is it used?
What problem does it solve?

## Important terminology
- Term 1:
- Term 2:
- Term 3:

## Commands / components
- Command or component:
- Important options:
- Configuration files:

## Basic example
```bash
# Add a safe example here
```

## Real-world example
Describe a practical use case.

## Troubleshooting
- Common error:
- Possible cause:
- How to investigate:
- How to fix:

## Lab task
Write a task that proves you understand the topic.

## References
- Official documentation:
- Other learning resource:
```

---



---

# Practical portfolio projects

Build these projects as you progress. Publish safe, documented versions on GitHub. Never publish passwords, private keys, tokens, personal data or sensitive infrastructure details.

| Project | What you will demonstrate |
|---|---|
| 01. Linux home lab | Ubuntu and Rocky Linux VMs, SSH, users and networking |
| 02. Storage administration | Partitions, filesystems, LVM, mounts and expansion |
| 03. Web server deployment | Apache or Nginx, virtual hosts, firewall and HTTPS |
| 04. Monitoring platform | Prometheus, exporters, Grafana and alerting |
| 05. Automation platform | Ansible inventory, playbooks, roles and patching |
| 06. Containerised application | Dockerfile, images, volumes, networks and Compose |
| 07. Kubernetes cluster | Control plane, worker nodes, workloads, services and storage |
| 08. End-to-end DevOps project | GitHub, CI/CD, containers, Kubernetes and monitoring |

## Example end-to-end DevOps architecture

```mermaid
flowchart TB
    DEV["Developer"] --> GIT["GitHub Repository"]
    GIT --> CI["CI/CD Pipeline"]
    CI --> BUILD["Build and Test"]
    BUILD --> REG["Container Registry"]
    REG --> K8S["Kubernetes Cluster"]
    K8S --> APP["Application Workloads"]
    APP --> MON["Prometheus / OpenTelemetry"]
    MON --> GRAF["Grafana Dashboards"]
    MON --> ALERT["Alertmanager"]
    classDef source fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef pipeline fill:#fef3c7,stroke:#d97706,color:#451a03,stroke-width:2px
    classDef runtime fill:#dcfce7,stroke:#16a34a,color:#052e16,stroke-width:2px
    classDef observe fill:#f3e8ff,stroke:#9333ea,color:#3b0764,stroke-width:2px
    class DEV,GIT source
    class CI,BUILD,REG pipeline
    class K8S,APP runtime
    class MON,GRAF,ALERT observe
```

# Suggested learning schedule

This is a flexible guide, not a deadline. Spend additional time on subjects that need more practice.

| Stage | Suggested duration | Main focus |
|---|---:|---|
| Foundation | Weeks 1–4 | Linux basics, terminal and filesystem |
| Administration | Weeks 5–8 | Users, permissions, packages and services |
| Storage and networking | Weeks 9–12 | Disks, LVM, filesystems and networking |
| Security and operations | Weeks 13–16 | SSH, firewall, SELinux, logs and monitoring |
| Scripting and recovery | Weeks 17–20 | Bash, scheduling, backups and boot |
| Containers and Git | Weeks 21–24 | Virtualisation, Docker, Podman and Git |
| Automation and DevOps | Weeks 25–32 | Ansible, Terraform, CI/CD and Kubernetes |
| Cloud and advanced | Week 33 onward | Cloud, enterprise Linux, performance and projects |

## Daily two-hour learning routine

| Time | Activity |
|---:|---|
| 30 minutes | Learn a concept from documentation or a lesson |
| 45 minutes | Practise in your Linux lab |
| 30 minutes | Complete a task, script or troubleshooting exercise |
| 15 minutes | Write notes and update your GitHub repository |

# Certification pathway

Certifications are optional. They can provide structure and help validate skills, but hands-on experience is essential. Check the provider's current exam status and requirements before booking.

| Level | Certifications to explore |
|---|---|
| Beginner | LPI Linux Essentials, CompTIA Linux+ |
| Linux administration | RHCSA, LFCS |
| Advanced Linux | RHCE, LFCE |
| Kubernetes | CKA, CKAD, CKS |
| Cloud | AWS, Microsoft Azure and Google Cloud certifications |
| Infrastructure as Code | HashiCorp Terraform Associate |

# Recommended learning resources

## Linux and operating systems
- [Linux Kernel Documentation](https://www.kernel.org/doc/)
- [Red Hat Documentation](https://docs.redhat.com/)
- [Ubuntu Server Documentation](https://ubuntu.com/server/docs)
- [Debian Documentation](https://www.debian.org/doc/)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)

## Practice and command-line learning
- [Linux Journey](https://linuxjourney.com/)
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
- [Explain Shell](https://explainshell.com/)
- [ShellCheck](https://www.shellcheck.net/)

## DevOps and cloud
- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Ansible Documentation](https://docs.ansible.com/)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Killercoda Labs](https://killercoda.com/)

# Final message to the learning community

Linux and DevOps are not mastered by memorising commands or watching tutorials. They are learned through consistent practice, curiosity, troubleshooting and real-world experience.

Start with the fundamentals. Build your own lab. Break things safely, understand why they broke, fix them and document what you learned. Gradually combine individual skills into complete infrastructure projects.

**Learn → Practise → Troubleshoot → Document → Automate → Build → Share.**

---

**Author:** Nuwan Kaushalya  
**LinkedIn:** [Connect with me on LinkedIn](https://www.linkedin.com/in/nuwankaushalya)

*Created as a community learning resource. Share it with learners and adapt the lab exercises to your own environment.*
