# Linux for Blue Team — My Notes

**Platform:** LetsDefend
**Status:** Completed on December 15, 2026 (13 lessons)

## Why Linux matters for defenders

Many servers and security tools run on Linux. A SOC analyst who can move around a Linux host, read logs, and check users, processes, and network connections can investigate much faster.

## Commands I practiced

### Looking at files and logs

- `pwd`, `ls -la`, `cd` — where I am and what is here, including hidden files
- `cat`, `less`, `head`, `tail -f` — read files and follow logs live
- `grep -i "failed" /var/log/auth.log` — search logs for failed logins
- `find / -name "*.sh" -mtime -1` — find recently changed files

### Users, groups, and permissions

- `whoami`, `id`, `who`, `last` — who I am, who is logged in, and login history
- `cat /etc/passwd` — user accounts on the system
- Permissions use read (4), write (2), and execute (1); for example `chmod 750 file` gives the owner full access, the group read and execute, and others nothing
- `ls -l` shows permissions, owner, and group for every file

### Processes and services

- `ps aux` — running processes and who owns them
- `top` — live CPU and memory use
- `systemctl status <service>` — is a service running, and did it fail?
- `crontab -l` and `/etc/cron*` — scheduled jobs, a common persistence trick

### Network checks

- `ip a` — network interfaces and IP addresses
- `ss -tulnp` — listening ports and the processes behind them
- `ping`, `curl` — basic connectivity checks

### Archives and packages

- `tar -czf backup.tar.gz folder/` — create a compressed archive
- Package managers (`apt`, `yum`) install and update software; unexpected packages are worth questioning

## Where I look first on a suspicious host

1. Who is logged in and who logged in recently (`who`, `last`)
2. New or unusual users in `/etc/passwd`
3. Strange processes and listening ports (`ps aux`, `ss -tulnp`)
4. Authentication logs for failed and successful logins
5. Cron jobs and recently modified files

## My takeaway

The commands themselves are simple. The skill is knowing which ones to run first, and recognizing what does not belong on the system.
