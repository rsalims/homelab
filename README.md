# Home lab: Windows Active Directory, Ubuntu Server and Zabbix monitoring

I built a small company network in Hyper-V on my own PC to practise the everyday work of a helpdesk and junior system administrator: user accounts, permissions, Group Policy, Linux servers, and monitoring with alerts. I did every step by hand, and the screenshots include the mistakes I made along the way and how I fixed them.

## Lab setup

```mermaid
flowchart LR
    Internet((Internet)) --- NAT["Host PC (Windows 11 Pro)<br/>Hyper-V, NAT gateway<br/>192.168.50.1"]
    NAT --- SW[["LabSwitch<br/>192.168.50.0/24"]]
    SW --- DC01["DC01<br/>Windows Server 2025<br/>AD DS, DNS, DHCP<br/>192.168.50.10"]
    SW --- CLIENT01["CLIENT01<br/>Windows 11 Enterprise<br/>domain-joined, DHCP<br/>192.168.50.100"]
    SW --- UBUNTU01["UBUNTU01<br/>Ubuntu Server 24.04 LTS<br/>Zabbix 7.0 LTS<br/>192.168.50.30 (static)"]
    UBUNTU01 -. "agent + ping" .-> DC01
    UBUNTU01 -. "alerts" .-> TG((Telegram))
```

| Machine | OS | Role | IP |
| --- | --- | --- | --- |
| DC01 | Windows Server 2025 (Desktop Experience) | Domain controller for `lab.local`, DNS, DHCP | 192.168.50.10 (static) |
| CLIENT01 | Windows 11 Enterprise | Domain-joined workstation | 192.168.50.100 (DHCP) |
| UBUNTU01 | Ubuntu Server 24.04.5 LTS | Zabbix server, MySQL, Apache | 192.168.50.30 (static) |

The VMs are on an internal Hyper-V switch with NAT, so they can reach the internet but are separate from my home network. DC01 is the DNS server for all machines and forwards internet lookups to 1.1.1.1. The DHCP pool runs from .100 to .200, which keeps the servers' static addresses outside it.

The screenshots are in three folders: [`1-Windows-AD`](1-Windows-AD), [`2-Ubuntu`](2-Ubuntu) and [`3-Zabbix`](3-Zabbix).

## Part 1: Windows Server and Active Directory

### Domain, DNS and DHCP

I installed Windows Server 2025, promoted DC01 to a domain controller for `lab.local`, and set up DNS and a DHCP scope for the clients.

![Server Manager with AD DS, DHCP and DNS roles](1-Windows-AD/01-1-server-manager-roles.png)

| What | Screenshot |
| --- | --- |
| Domain `lab.local`, DC01 at .10 | [01-2](1-Windows-AD/01-2-get-addomain-and-dc.png) |
| DNS zone with records for DC01 and CLIENT01 | [02-1](1-Windows-AD/02-1-dns-manager-lab-local.png) |
| DNS forwarder to 1.1.1.1 | [02-2](1-Windows-AD/02-2-dns-forwarders.png) |
| DHCP scope .100 to .200 and CLIENT01's lease | [03-1](1-Windows-AD/03-1-dhcp-scope.png), [03-2](1-Windows-AD/03-2-dhcp-leases.png) |

### Joining CLIENT01 to the domain

I tried to join the domain and rename the computer in one `Add-Computer` command. The join worked, but the rename failed with "The directory service is busy". I renamed the computer afterwards with `Rename-Computer` and checked the result with `Get-ADComputer` and `systeminfo`.
[10-1](1-Windows-AD/10-1-join-rename-error.png) · [10-2](1-Windows-AD/10-2-rename-computer-command.png) · [10-5](1-Windows-AD/10-5-get-adcomputer-client01.png) · [04-1](1-Windows-AD/04-1-client01-domain-joined.png)

### Organisational units

I made a `LAB` OU with sub-OUs for Users, Groups and Computers, and moved CLIENT01 into Computers. I added a Disabled Users OU later, for offboarding ([13-16](1-Windows-AD/13-16-aduc-disabled-users-ou.png)).

![OU structure in ADUC](1-Windows-AD/11-2-aduc-lab-ou-structure.png)

### Users and groups

I created users both in ADUC and with PowerShell, each with a temporary password that has to be changed at first logon. Then I created department security groups. A user only gets a new group's access after logging out and back in, and I tested that too.
All screenshots are in [12-01 to 12-13](1-Windows-AD), for example [password must be changed](1-Windows-AD/12-06-password-must-be-changed.png) and [groups after re-login](1-Windows-AD/12-12-groups-after-relogin.png).

To create several users at once, I wrote a PowerShell loop that reads a CSV file and puts each user in the right OU and department group.

![Bulk user import script](1-Windows-AD/15-2-bulk-user-import-script.png)

In PowerShell, I typed the passwords with `Read-Host -AsSecureString`, so they don't show in plain text on screen or in the command history.

### Everyday helpdesk tasks

- Password reset in ADUC and with PowerShell, with "must change at next logon" ([13-03](1-Windows-AD/13-03-reset-password-dialog-aduc.png), [13-04](1-Windows-AD/13-04-reset-password-powershell.png))
- Account lockout: I set a lockout policy, locked an account by entering wrong passwords, then found and unlocked it ([13-09](1-Windows-AD/13-09-lockout-policy-after.png), [13-12](1-Windows-AD/13-12-aduc-account-locked-out.png), [13-13](1-Windows-AD/13-13-locked-search-and-unlock.png))
- Offboarding: I disabled a leaving user's account, added a dated description, removed it from its groups and moved it to the Disabled Users OU, then checked that the login is refused ([13-14](1-Windows-AD/13-14-offboarding-disable-powershell.png), [13-17](1-Windows-AD/13-17-account-disabled-message.png))
- Checkpoints of both VMs before risky changes ([13-18](1-Windows-AD/13-18-checkpoints-client01.png), [13-19](1-Windows-AD/13-19-checkpoints-dc01.png))

### Group Policy

I created a GPO that blocks Control Panel and PC Settings and linked it only to the Users OU. I applied it with `gpupdate /force` and checked it with `gpresult`. Domain admins keep full access.

![GPO linked to the Users OU](1-Windows-AD/14-1-gpmc-gpo-linked-to-users-ou.png)

[14-4 Control Panel blocked](1-Windows-AD/14-4-control-panel-restricted.png) · [14-5 gpresult](1-Windows-AD/14-5-gpresult-applied-gpo.png) · [14-6 admin not affected](1-Windows-AD/14-6-admin-not-affected.png)

## Part 2: Ubuntu Server 24.04 LTS

Ubuntu 26.04 was already out, but I chose 24.04 LTS because most production servers still run it and the Zabbix packages for it are mature.

### Installation in Hyper-V

The VM is Generation 2 with 4 GB of fixed RAM. I changed the Secure Boot template to Microsoft UEFI Certificate Authority, because the default template only trusts Windows and Ubuntu would not boot. During setup I resized the LVM volume to use the whole 40 GB disk (by default it uses about half).
[03c](2-Ubuntu/03c-vm-wizard-summary.png) · [04a](2-Ubuntu/04a-vm-settings-secure-boot-template.png) · [07b](2-Ubuntu/07b-storage-summary.png)

The server has a static IP, 192.168.50.30, with the gateway at .1, DNS pointing to DC01 and the search domain `lab.local`.

![Static IP in the installer](2-Ubuntu/06b-static-ip-saved.png)

### SSH, apt, users and permissions

I installed OpenSSH during setup and accepted the server's host key fingerprint on the first connection. After that I did all the work over SSH from my PC.
[12a](2-Ubuntu/12a-ssh-host-key-fingerprint.png) · [12c](2-Ubuntu/12c-ssh-login-success.png)

Updates: `apt update`, `apt upgrade`, and a check of `/var/run/reboot-required` ([13](2-Ubuntu/13-apt-upgrade-no-reboot.png)).

I created users with `adduser` and a group with `groupadd`, and added a member with `usermod -aG`. A user outside the sudo group gets refused, and Linux logs the attempt ([14b](2-Ubuntu/14b-groups-sudo-denied.png), [18a](2-Ubuntu/18a-journalctl-errors-since-boot.png)).

For a shared team folder, `/srv/support` is owned by `root:itsupport` with mode `770`. A group member can write there and a non-member gets "Permission denied". I then set the setgid bit (`2770`), so new files in the folder automatically belong to the team group and colleagues can edit each other's files.

![setgid shared folder](2-Ubuntu/16-setgid-shared-folder.png)

### Services and logs

With `systemctl` I practised status, stop, start, restart, `is-enabled` and `--failed`. `ssh.service` shows as disabled, because Ubuntu 24.04 starts it through `ssh.socket` when someone connects (socket activation).
[17a](2-Ubuntu/17a-systemctl-stop-start-cron.png) · [17b](2-Ubuntu/17b-systemctl-enabled-ssh-failed.png)

With `journalctl` I used `-u <service>`, `-p err -b`, `--since`/`--until`, and `-f` to watch a new SSH login appear live.

![journalctl -f showing a new login](2-Ubuntu/18f-journalctl-follow-live-login.png)

## Part 3: Zabbix 7.0 LTS monitoring

Zabbix 8.0 came out a few days before I started. I went with 7.0 LTS, which has full support until June 2027 and limited support until June 2029, because I would not put a brand-new .0 release into production first.

### Installation

I installed Zabbix from the official repository: the server with MySQL, the Apache frontend and the local agent. Then I created the database and its user, imported the schema, set the database password in `zabbix_server.conf` and finished the web setup.

![Zabbix dashboard](3-Zabbix/23-zabbix-dashboard.png)

### Monitoring DC01

On DC01 I installed Zabbix Agent 2, the same 7.0.33 version as the server. I opened port 10050 in the Windows firewall only for the Zabbix server's IP and tested the port from Ubuntu with `nc`. With the *Windows by Zabbix agent* template linked, Zabbix found the domain controller's services by itself (NTDS, Kdc, Netlogon, DNS, DHCPServer).
[25a](3-Zabbix/25a-dc01-firewall-and-service.png) · [25b](3-Zabbix/25b-port-10050-test.png) · [26b discovered services](3-Zabbix/26b-dc01-discovered-items.png) · [27 latest data](3-Zabbix/27-dc01-latest-data.png)

![Both hosts available](3-Zabbix/26e-hosts-both-green.png)

### Tuning false alarms

Right after I added DC01, Zabbix reported two Windows services as stopped. I checked them on the server: both start when needed and stop again when idle, even though their start type is Automatic. I excluded them with a host-level macro (`{$SERVICE.NAME.NOT_MATCHES}`), so the dashboard only shows real problems.
[28a](3-Zabbix/28a-dc01-two-problems.png) · [29a](3-Zabbix/29a-services-stopped-by-design.png) · [29c](3-Zabbix/29c-macro-exclude-list-edited.png) · [30](3-Zabbix/30-no-problems-after-tuning.png)

### Outage tests

I added the ICMP Ping template as a second check. If only the agent fails, the server is still up and only monitoring is broken; if ping fails as well, the server itself is down. I tested both cases:

| Test | Result |
| --- | --- |
| Stopped the Zabbix agent service on DC01 | "Zabbix agent is not available" (Average) while ping stayed up. Resolved by itself after I restarted the service ([31b](3-Zabbix/31b-agent-problem.png), [31d](3-Zabbix/31d-agent-problem-resolved.png)) |
| Shut down DC01 | "Unavailable by ICMP ping" (High) within about a minute, then the agent alert. After the restart, ping recovered first and the agent a few minutes later, and Zabbix also flagged the reboot ([32c](3-Zabbix/32c-ping-and-agent-problems.png), [33c](3-Zabbix/33c-all-resolved-restart-warning.png)) |

### Telegram alerts

I created a Telegram bot, configured the Telegram media type, added it to the Admin user and enabled the trigger action. Problems and recoveries now arrive on my phone, and each recovery message is threaded under its original alert.

![Problem alert](3-Zabbix/36b-telegram-problem-alert.png) ![Resolved alert](3-Zabbix/36d-telegram-resolved-alert.png)

The first alert that came in was a real one: Zabbix reported that the number of installed packages on the Ubuntu server had changed. In `dpkg.log` I found that unattended-upgrades had installed security updates, including libc6, in the background.
[35b](3-Zabbix/35b-first-real-alert-packages-changed.png) · [35c](3-Zabbix/35c-dpkg-log-security-updates.png)

## Problems I ran into

| Problem | Cause | How I found it |
| --- | --- | --- |
| Ubuntu installer: "Temporary failure resolving archive.ubuntu.com" | DC01, the DNS server, was switched off | The error said "resolving", which pointed to DNS. After I started DC01, the mirror test passed. Now I always start the DC first ([06c](2-Ubuntu/06c-mirror-dns-failed-dc01-off.png), [06d](2-Ubuntu/06d-mirror-passed-dc01-on.png)) |
| First SSH connection closed right after the password prompt | Not confirmed, probably the login timeout | The logs showed no reason. Next time I would use `ssh -v` and raise the sshd log level |
| Zabbix schema import: "No such file or directory" | The SQL file was in a different path than in the guide | I located it with `find` before importing ([20a](2-Ubuntu/20a-sql-path-not-found.png)) |
| Zabbix server ignored `DBPassword` | The line still started with `#`, so it was a comment | `grep '^DB'` lists only active lines, and the password line was missing ([21a](3-Zabbix/21a-dbpassword-fixed.png)) |
| Web setup: "Access denied for user zabbix" | Typo in the password field (14 characters instead of 13) | The server connected with the same password, so the mistake had to be in the form ([22b](3-Zabbix/22b-db-connection-typo-error.png)) |
| Two Windows services reported as down | Both services start when needed and stop when idle | Checked with `Get-Service`, then excluded them in Zabbix |
| CLIENT01 joined the domain but kept its old name | The rename part of `Add-Computer` failed: "The directory service is busy" | The error said the join had succeeded and only the rename failed, so I ran `Rename-Computer` separately ([10-1](1-Windows-AD/10-1-join-rename-error.png), [10-2](1-Windows-AD/10-2-rename-computer-command.png)) |
| Settings would not open on CLIENT01 for a domain user | My own GPO blocks Control Panel and PC Settings | Expected behaviour. I used `systeminfo` from the command line instead |

## Skills practised

- Active Directory: domain controller, OUs, users and groups, PowerShell AD module, bulk import from CSV, password resets, account lockout and unlock, offboarding
- Group Policy: creating and linking a GPO, `gpupdate`, `gpresult`, scoping to an OU
- Networking: static IP and DHCP, DHCP scopes and leases, DNS zones and forwarders, NAT, firewall rules limited to one source IP, `ping`, `nslookup`, `nc`
- Linux: installation, SSH, apt, users and groups, `chmod`, `chown` and setgid, systemd and `systemctl`, `journalctl`, `grep` and `find`
- Monitoring: Zabbix server and agents, templates, triggers, macros, tuning false alarms, outage testing, Telegram notifications
- Troubleshooting: reading the error message first, checking one layer at a time, and looking in the logs

## Next steps

- Zabbix agent on CLIENT01 and a DNS record for ubuntu01
- Encrypted agent traffic (PSK)
- A small Asterisk PBX on Ubuntu with two softphones, to see SIP and RTP in practice
- Automated backups of the Zabbix database
