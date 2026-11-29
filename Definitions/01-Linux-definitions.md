# 📖 Linux — Definitions & Examples

> Roadmap: [`../Roadmap/01-Linux.md`](../Roadmap/01-Linux.md)

### 📚 Reference docs
- [Linux Journey](https://linuxjourney.com/) — free structured course (start here)
- [The Linux Command Line (book, free PDF)](https://linuxcommand.org/tlcl.php)
- [Linux man pages](https://man7.org/linux/man-pages/) · [explainshell](https://explainshell.com/) (decode any command)
- [Red Hat / Amazon Linux docs](https://docs.aws.amazon.com/linux/) · [tldr pages](https://tldr.sh/)
- [systemd / systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) · [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)

---

## Core concepts

**Filesystem hierarchy** 🔥 — Linux is a single tree from `/`.
- `/etc` config · `/var/log` logs · `/home` users · `/tmp` temp · `/proc` live kernel/process info · `/opt` optional apps · `/bin`,`/usr/bin` binaries.
    Ans: `/usr/bin` = user commands, `/bin` = essential commands for single-user mode. `/usr/local/bin` = local custom binaries.

**Process** 🔥 — a running program with a PID.
- View: `ps aux`, `top`. Kill: `kill <PID>` (SIGTERM, graceful) vs `kill -9 <PID>` (SIGKILL, forced).
- **Zombie** — finished but parent hasn't read exit status. **Orphan** — parent died, adopted by init.

**Permissions** 🔥 — `rwx` for **user / group / other**.
- `chmod 755 file` = `rwxr-xr-x` (owner all, others read+execute).
- `644` = `rw-r--r--`. Math: r=4, w=2, x=1.
- `chmod +x script.sh` makes executable. `chown user:group file` changes owner.

**Standard streams** — stdin(0), stdout(1), stderr(2).
- `cmd > out.txt` redirect stdout · `2>&1` merge stderr into stdout · `>>` append.

**Signal** — software interrupt to a process. SIGTERM(15) graceful, SIGKILL(9) forced (can't be caught), SIGHUP(1) reload.

**Hard link vs symbolic (soft) link** 🔥
- Hard link = another name for the same inode (data); survives original deletion.
- Soft link (`ln -s`) = a pointer/shortcut to a path; breaks if target deleted.

**systemd / systemctl** — init system that manages services.
- `systemctl start|stop|status|restart|enable <svc>`. `enable` = start on boot. `journalctl -u <svc>` = its logs.

**Cron** — time-based scheduler. `0 2 * * * /script.sh` = 2 AM daily. Fields: min hour day month weekday.

---

## 🔑 Troubleshooting recipes (interview gold)
| Symptom | How you diagnose |
|---------|------------------|
| Disk full | `df -h` (which FS) → `du -sh /path/*` (what's big) → clean logs/`/tmp` |
| High CPU | `top` / `ps aux --sort=-%cpu \| head` |
| High memory | `free -m`, `ps aux --sort=-%mem` |
| Service down | `systemctl status x` → `journalctl -u x` |
| Port in use | `ss -tulpn \| grep :8080` |
| Can't reach host | `ping`, `curl -v`, `dig`, check Security Group |

**Example — free up disk:**
```bash
df -h                       # /var at 95%
du -sh /var/log/* | sort -h # app.log = 4G
> /var/log/app.log          # truncate (or logrotate)
```

---

## 🎯 Likely interview Qs (answers above)
- Explain `755` vs `644`. How to make a file executable.
- `kill` vs `kill -9`. What is a zombie process?
- Hard link vs soft link.
- How do you troubleshoot a server with high CPU / full disk?
- How to see what's listening on a port.

---

## ✍️ Elaborated model answers

**`kill` vs `kill -9`, and zombies**
`kill <pid>` sends SIGTERM (15). The process can catch it, close connections, flush data and exit cleanly. `kill -9` sends SIGKILL, which the kernel enforces immediately with no cleanup; that can corrupt files or leave locks behind. Always try SIGTERM first, wait, then use -9.
A **zombie** has already exited, but its parent hasn't called `wait()` to collect its exit status. It uses no CPU, only a PID slot. You can't kill a zombie. Fix or restart the parent; the zombie is then adopted by systemd and reaped.
```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'   # find zombies, PPID = culprit parent
```

**Hard link vs soft link**
- A hard link is a second name pointing to the *same inode*. If you delete the original, the data survives. It can't cross filesystems or link to directories.
- A soft (symbolic) link is a pointer to a *path*. It breaks if the target is deleted, and it can cross filesystems.
```bash
ln file.txt hard.txt      # same inode (ls -li shows identical number)
ln -s /opt/app/v2 /opt/app/current   # common for zero-downtime release switching
```

**Troubleshooting high CPU**
1. `uptime` → load average vs core count (`nproc`).
2. `top` (press `P`) → find the process; `%wa` high means the problem is I/O, not CPU.
3. `ps -eo pid,cmd,%cpu --sort=-%cpu | head`
4. Drill down: `top -H -p <pid>` (threads), `strace -p <pid>` (syscalls), `jstack` for Java.
5. Act: restart or scale, then root-cause it (bad deploy, infinite loop, traffic spike). On AWS, check burstable credits.

**Troubleshooting a full disk**
```bash
df -h                 # which mount
df -i                 # inode exhaustion?
du -xh / --max-depth=1 | sort -rh | head
lsof +L1              # deleted-but-open files holding space
```
Fix: rotate or compress logs, clean the package cache (`dnf clean all`), remove old Docker images (`docker system prune`), and grow the EBS volume online (`growpart` + `xfs_growfs`).

**What's listening on a port**
`sudo ss -tulnp` shows the protocol, port, state and PID/program. `sudo lsof -i :443` shows a single port. *Example:* nginx fails to start with "address already in use", and `ss -lntp | grep :80` reveals Apache is still running.
