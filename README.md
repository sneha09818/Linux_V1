# 🐧 DevOps Linux

Hands-on Linux administration and Bash automation for DevOps work: scripts I wrote, plus the troubleshooting scenarios I practiced.

**Environment:** Ubuntu [version] ([WSL2 / VM / EC2])

## 📁 What's inside

| Folder | Contents |
|---|---|
| `scripts/` | Bash automation: health check, backup, log cleanup, user management |
| `commands/` | Commands grouped by topic, written as real scenarios with output |
| `screenshots/` | Proof of runs and results |

## ⚙️ Scripts

| Script | What it does | Concepts used |
|---|---|---|
| `system_health_check.sh` | Reports CPU, memory, disk usage and flags anything above a threshold | `df`, `free`, `top`, variables, conditionals |
| `backup.sh` | Creates a timestamped `.tar.gz` backup of a directory and keeps the last 7 | `tar`, `date`, loops, `find` |
| `log_cleanup.sh` | Compresses logs older than 7 days and deletes those older than 30 | `find -mtime`, `gzip`, `cron` |
| `user_management.sh` | Creates, locks and removes users with proper group and permission setup | `useradd`, `usermod`, `chmod`, `chown` |

### Run it
```bash
git clone https://github.com/<username>/devops-linux.git
cd devops-linux/scripts
chmod +x system_health_check.sh
./system_health_check.sh
```

### Automate it with cron
```bash
crontab -e
# Run the health check every day at 9 AM
0 9 * * * /path/to/system_health_check.sh >> /var/log/health.log 2>&1
```

## 📖 Command scenarios

| Topic | Scenarios covered |
|---|---|
| [Filesystem & permissions](commands/01-filesystem-and-permissions.md) | FHS layout, inodes, "Permission denied", `/etc/fstab` mounts |
| [Processes & services](commands/02-processes-and-services.md) | Hung process, service won't start, `systemd` |
| [Networking & troubleshooting](commands/03-networking-and-troubleshooting.md) | Port in use, can't reach a host, DNS failure |
| [Text processing](commands/04-text-processing.md) | Finding errors in logs with `grep`, `awk`, `sed` |

## 🧠 What I learned
- [One or two honest lines, e.g. "Learned why a full inode table can fill a disk even when space remains"]

## 🔜 Next
- Move on to `devops-git-github`
