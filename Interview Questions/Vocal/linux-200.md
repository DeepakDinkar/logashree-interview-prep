# 🐧 Linux & Shell: 200 Interview Questions (Basics → Scenarios)

> These follow commonly reported question patterns; they are **typical questions, not verified transcripts**. 🔥 = very frequently asked.
> 🟢 1–50 Basics · 🟡 51–110 Intermediate · 🟠 111–150 Advanced · 🔴 151–200 Scenarios, troubleshooting & scripting.

---

## 🟢 Basics (1–50)

1. **What is Linux?** An open-source Unix-like OS kernel. Distributions bundle it with userland tools (RHEL, Ubuntu, Amazon Linux).
2. **Kernel vs shell?** The kernel manages hardware, processes and memory. The shell is the command interpreter (bash, zsh).
3. 🔥 **Linux directory structure?** `/etc` config, `/var` variable data and logs, `/home` users, `/root`, `/tmp`, `/usr` programs, `/bin` and `/sbin` binaries, `/opt` add-on software, `/proc` and `/sys` virtual filesystems, `/dev` devices, `/boot`, `/mnt` and `/media`.
4. **Absolute vs relative path?** Absolute starts at `/`. Relative is from the current directory.
5. **Basic navigation?** `pwd`, `cd`, `ls -la`, `tree`.
6. **File operations?** `cp -r`, `mv`, `rm -rf`, `mkdir -p`, `touch`, `cat`, `less`, `head`, `tail`.
7. **Find a file by name?** `find / -name "app.conf" 2>/dev/null` or `locate`.
8. **Search text in files?** `grep -rn "ERROR" /var/log/app/`.
9. **Show the last 100 lines and follow?** `tail -n 100 -f file`.
10. **Count lines/words?** `wc -l file`.
11. **Disk usage?** `df -h` (filesystems), `du -sh dir` (directory).
12. **Memory usage?** `free -h`.
13. **CPU info?** `lscpu`, `nproc`, `cat /proc/cpuinfo`.
14. **OS version?** `cat /etc/os-release`, `uname -a`.
15. **Uptime and load?** `uptime`.
16. **Running processes?** `ps aux`, `top`, `htop`.
17. **Kill a process?** `kill <pid>`, `kill -9 <pid>`, `pkill name`, `killall name`.
18. 🔥 **File permissions?** `rwx` for user, group and others. Numeric: r=4, w=2, x=1, so 755 = rwxr-xr-x.
19. **chmod / chown / chgrp?** Change mode / owner / group: `chown app:app file`.
20. **What is umask?** The default permission mask. 022 gives files 644 and directories 755.
21. **Users and groups?** `useradd`, `usermod -aG docker bob`, `passwd`, `id`, `groups`, `/etc/passwd`, `/etc/group`.
22. **sudo?** Runs a command as another user (root). Configured in `/etc/sudoers` (edit with `visudo`).
23. **Package managers?** `dnf`/`yum` (RHEL/Amazon Linux), `apt` (Debian/Ubuntu).
24. **Services with systemd?** `systemctl start|stop|restart|status|enable nginx`.
25. **View service logs?** `journalctl -u nginx -f`.
26. **Networking basics?** `ip a`, `ip r`, `ss -tulnp`, `ping`, `curl`, `dig`, `traceroute`.
27. **Hostname?** `hostnamectl set-hostname web01`.
28. **Environment variables?** `env`, `export VAR=x`, `echo $PATH`.
29. **What is PATH?** The list of directories searched for commands.
30. **Redirection?** `>` overwrite, `>>` append, `2>` stderr, `&>` both, `<` input.
31. **Pipes?** `|` passes stdout to the next command's stdin.
32. **Archive and compress?** `tar -czvf a.tgz dir/`, `tar -xzvf a.tgz`, `gzip`, `zip`.
33. **Copy files between servers?** `scp file user@host:/path`, `rsync -avz src/ host:/dst/`.
34. **SSH key login?** `ssh-keygen -t ed25519` → `ssh-copy-id user@host`.
35. **Soft vs hard link?** `ln -s` creates a path pointer that can dangle. `ln` creates a second name for the same inode, which can't cross filesystems.
36. **What is an inode?** File metadata (permissions, owner, size, block pointers). It doesn't store the name.
37. **What is a process vs a thread?** A process has its own memory. Threads share their process's memory.
38. **Foreground vs background?** `&`, `jobs`, `fg`, `bg`, `Ctrl+Z`.
39. **nohup / disown?** Keep a process running after logout.
40. **What is cron?** A scheduler. `crontab -e`, format `min hour dom mon dow cmd`.
41. **at command?** A one-time scheduled job.
42. **Who is logged in?** `who`, `w`, `last`.
43. **System reboot/shutdown?** `reboot`, `shutdown -h now`, `shutdown -r +5`.
44. **What is the root user?** UID 0, the superuser.
45. **Text editors?** vi/vim (`i`, `Esc`, `:wq`, `:q!`), nano.
46. **What is a shell script?** A file of commands with a shebang `#!/bin/bash`.
47. **Make it executable and run?** `chmod +x s.sh && ./s.sh`.
48. **What is `$?`?** The exit status of the last command (0 = success).
49. **Variables in bash?** `NAME=x` (no spaces), used as `"$NAME"`.
50. **Comments?** `#`.

## 🟡 Intermediate (51–110)

51. 🔥 **Linux boot process?** BIOS/UEFI → GRUB2 → kernel + initramfs → systemd (PID 1) → default target → services → login.
52. **systemd targets vs runlevels?** `multi-user.target` (runlevel 3) and `graphical.target` (runlevel 5).
53. **Write a systemd service unit.** A `[Unit]` section with Description and After; a `[Service]` section with ExecStart, User, Restart=on-failure and Environment; an `[Install]` section with `WantedBy=multi-user.target`. Then run `systemctl daemon-reload`.
54. **systemd timers vs cron?** Timers log to the journal, support dependencies and catch-up (`Persistent=true`).
55. 🔥 **Load average meaning?** The average number of processes running or waiting (including uninterruptible I/O) over 1, 5 and 15 minutes. Compare it with the core count.
56. **top fields?** `us` user, `sy` system, `wa` I/O wait, `st` steal, `id` idle. `RES` is resident memory and `VIRT` is virtual memory.
57. **Process states?** R running, S sleeping, D uninterruptible (I/O), Z zombie, T stopped.
58. 🔥 **Zombie vs orphan?** A zombie has exited but its parent hasn't reaped it. An orphan's parent died, so it's adopted by init.
59. **Signals?** SIGHUP 1 (reload), SIGINT 2, SIGKILL 9, SIGTERM 15, SIGSTOP 19, SIGCONT 18.
60. **nice/renice?** Process priority, from -20 (highest) to 19.
61. **Free memory "used" vs "available"?** Linux uses spare RAM as page cache. Look at the `available` column.
62. **What is swap? swappiness?** Disk-backed overflow memory. `vm.swappiness` sets how eagerly the kernel swaps.
63. **OOM killer?** When memory runs out, the kernel kills the process with the highest `oom_score`. Check with `dmesg -T | grep -i oom`.
64. **I/O monitoring?** `iostat -xz 1`, `iotop`, `vmstat 1`.
65. **Network monitoring?** `ss -s`, `iftop`, `nload`, `sar -n DEV 1`.
66. **sar?** Historical performance data from the sysstat package.
67. **lsof uses?** Open files per process, who uses a port, deleted-but-open files (`lsof +L1`).
68. **strace?** Traces system calls: `strace -p <pid> -f -e trace=network`.
69. **tcpdump?** Packet capture: `tcpdump -i eth0 port 443 -nn -w cap.pcap`.
70. **Filesystem types?** ext4, xfs (RHEL default), btrfs, tmpfs, nfs.
71. **Mount a disk persistently?** `lsblk` → `mkfs.xfs /dev/nvme1n1` → `mount` → `/etc/fstab` with UUID and `nofail`.
72. **LVM?** PV → VG → LV. Resize online with `lvextend -r -L +10G`.
73. **Extend a root volume on EC2?** Grow the EBS volume → `growpart /dev/nvme0n1 1` → `xfs_growfs /` or `resize2fs`.
74. **RAID levels quickly?** 0 (striping), 1 (mirror), 5 (parity), 10 (mirror + stripe).
75. **Special permissions?** SUID (4), SGID (2), sticky bit (1). Example: `/tmp` is 1777.
76. **ACLs?** `setfacl -m u:bob:rw file`, `getfacl`.
77. **File attributes?** `chattr +i file` (immutable), `lsattr`.
78. **SELinux modes?** Enforcing, permissive, disabled. Commands: `getenforce`, `restorecon`, `audit2why`.
79. **Firewall tools?** firewalld (`firewall-cmd`), ufw, iptables/nftables.
80. **sshd hardening?** `PermitRootLogin no`, `PasswordAuthentication no`, key-only login, `AllowUsers`, fail2ban, a non-default port is optional.
81. **SSH config tricks?** `~/.ssh/config` with Host, User, IdentityFile and ProxyJump (bastion).
82. **SSH tunnel?** `ssh -L 5432:db.internal:5432 bastion` forwards a local port to a private DB.
83. **DNS resolution order?** `/etc/nsswitch.conf` → `/etc/hosts` → `/etc/resolv.conf` nameservers.
84. **NTP / time sync?** chronyd; `timedatectl`, `chronyc sources`.
85. **Log rotation?** logrotate config in `/etc/logrotate.d/app` (daily, rotate 7, compress, copytruncate).
86. **rsyslog / journald?** Traditional syslog vs the systemd binary journal. Persist the journal with `Storage=persistent`.
87. **Kernel parameters?** `sysctl -a`, `/etc/sysctl.d/*.conf` (e.g. `net.core.somaxconn`, `vm.max_map_count`).
88. **ulimits?** `ulimit -n` (open files). Persist in `/etc/security/limits.conf` or systemd `LimitNOFILE`.
89. **cgroups and namespaces?** Kernel features behind containers.
90. **Kernel modules?** `lsmod`, `modprobe`, `modinfo`.
91. **What is /proc/<pid>?** Live process info: `status`, `fd/`, `limits`, `cmdline`, `environ`.
92. **Shell: `[[ ]]` vs `[ ]`?** `[[ ]]` is the bash keyword: supports `&&`, regex `=~`, no word splitting.
93. **Shell: loops.**
```bash
for f in *.log; do gzip "$f"; done
while read -r line; do echo "$line"; done < file
```
94. **Shell: functions and return values.** `f(){ local x=$1; echo "$x"; return 0; }`
95. **Shell: arguments.** `$0`, `$1..$9`, `$#`, `$@`, `$*`, `shift`.
96. **Shell: `set -euo pipefail`.** Exit on error, error on unset variables, fail if any part of a pipe fails.
97. **Shell: trap for cleanup.** `trap 'rm -f "$TMP"' EXIT`.
98. **Shell: arrays.** `arr=(a b c); echo "${arr[@]}" "${#arr[@]}"`.
99. **Shell: string manipulation.** `${var#prefix}`, `${var%suffix}`, `${var/old/new}`, `${#var}`.
100. **Shell: command substitution.** `$(date +%F)`.
101. **Shell: arithmetic.** `$(( a + b ))`.
102. **Shell: case statement.** `case "$1" in start) ...;; stop) ...;; *) echo usage;; esac`.
103. **Shell: getopts.** Parses flags like `-f file -v`.
104. **Shell: read user input.** `read -rp "Name: " name`.
105. **Shell: here-doc.** `cat <<EOF > file ... EOF`.
106. 🔥 **grep vs sed vs awk?** grep searches, sed edits streams, awk processes fields and reports.
107. **awk examples.** `awk -F: '{print $1}' /etc/passwd`; `awk '{s+=$3} END{print s}'`.
108. **sed examples.** `sed -i 's/old/new/g' f`; `sed -n '5,10p' f`; `sed '/^#/d' f`.
109. **sort/uniq/cut/tr.** `cut -d, -f2 | sort | uniq -c | sort -rn`; `tr 'a-z' 'A-Z'`.
110. **xargs.** `find . -name "*.tmp" -print0 | xargs -0 rm -f`.

## 🟠 Advanced (111–150)

111. **What happens when you type `ls` and press Enter?** The shell parses it, checks aliases and builtins, searches PATH, fork() + execve(), the kernel loads the ELF binary, the process makes syscalls (getdents), writes to stdout, exits, and the shell collects the status.
112. **fork vs exec?** fork duplicates the process. exec replaces the process image.
113. **Virtual memory, paging?** Each process sees its own address space. Pages map to RAM or swap through page tables.
114. **Page cache and dirty pages?** File data is cached in RAM. Dirty pages are flushed by `vm.dirty_*` settings.
115. **Huge pages?** 2MB/1GB pages that reduce TLB misses (databases). Transparent huge pages are often disabled for DBs.
116. **CPU steal time?** Time the hypervisor gave to other VMs. Common on burstable or noisy instances.
117. **Context switches?** `vmstat` `cs` column. High values mean thread contention.
118. **I/O schedulers?** none/mq-deadline for NVMe and SSD.
119. **TCP tuning params?** `net.ipv4.tcp_tw_reuse`, `somaxconn`, `ip_local_port_range`, `tcp_keepalive_time`.
120. **TIME_WAIT many sockets?** Normal for an active closer. Use keep-alive and pooling, and widen the port range.
121. **Ephemeral port exhaustion?** Too many outbound connections. Reuse connections, widen the range.
122. **conntrack table full?** "nf_conntrack: table full, dropping packet". Increase `nf_conntrack_max`.
123. **Kernel panic analysis?** kdump/crash, `journalctl -k -b -1`, the serial console.
124. **perf?** CPU profiling: `perf top`, `perf record -g`, flame graphs.
125. **eBPF tools?** bcc/bpftrace (`execsnoop`, `opensnoop`, `biolatency`) for low-overhead tracing.
126. **Namespaces list?** mnt, pid, net, ipc, uts, user, cgroup, time.
127. **chroot vs container?** chroot only changes the root filesystem. Containers add namespaces, cgroups and capabilities.
128. **Capabilities?** Split root privileges (`CAP_NET_BIND_SERVICE`). Commands: `getcap`, `setcap`.
129. **PAM?** Pluggable authentication modules (`/etc/pam.d`).
130. **auditd?** Kernel auditing of file access and syscalls: `auditctl -w /etc/passwd -p wa`.
131. **CIS hardening highlights?** Remove unused services, disable root SSH, password policies, auditd, filesystem mount options (noexec on /tmp), patching.
132. **Patching strategy?** Staged rollout (dev→prod), SSM Patch Manager or unattended-upgrades, reboot windows, immutable AMIs.
133. **Kernel live patching?** kpatch/livepatch apply security fixes without a reboot.
134. **Immutable infrastructure?** Don't patch servers in place. Bake a new AMI and replace the instances.
135. **Ansible vs shell for config?** Ansible is idempotent, declarative modules, inventory and roles.
136. **Bash pitfalls?** Unquoted variables, `cd` without a check, parsing `ls`, missing `set -e`, CRLF line endings.
137. **ShellCheck?** A static analyzer for shell scripts. Use it in CI.
138. **Bash vs Python for automation?** Bash for gluing commands together. Python for logic, APIs, JSON and testing.
139. **Process substitution?** `diff <(sort a) <(sort b)`.
140. **Parallel execution?** `xargs -P 8`, GNU `parallel`, background `&` + `wait`.
141. **flock for single-instance cron?** `flock -n /tmp/job.lock ./job.sh`.
142. **Atomic file writes?** Write to a temp file, then `mv` (atomic rename on the same filesystem).
143. **Secure temp files?** `mktemp`.
144. **Read a config file safely?** Parse key=value lines; avoid `source` on untrusted files.
145. **Logging in scripts?** `logger -t myscript "msg"`, timestamps with `date -Is`.
146. **Exit codes convention?** 0 success, non-zero failure; return meaningful codes.
147. **Retry with backoff in bash.**
```bash
for i in {1..5}; do curl -fsS "$URL" && break; sleep $((2**i)); done
```
148. **jq for JSON.** `aws ec2 describe-instances | jq -r '.Reservations[].Instances[].InstanceId'`.
149. **Envsubst for templates.** `envsubst < tpl.conf > app.conf`.
150. **cloud-init?** Processes EC2 user data and modules on first boot. Logs in `/var/log/cloud-init-output.log`.

## 🔴 Scenarios, troubleshooting & scripting (151–200)

151. 🔥 **Server is slow. Approach?** `uptime` (load) → `top` (CPU, wa, st) → `free -h` (memory/swap) → `iostat -x` (disk) → `ss -s` (network) → `dmesg -T` (OOM, hardware errors) → app logs. This is the USE method: Utilization, Saturation, Errors.
152. 🔥 **High CPU.** Find the process with `top`/`ps --sort=-%cpu`, its threads with `top -H`, a profile with `perf`, a thread dump for Java. Decide whether it's a code issue or a traffic spike, then scale or fix.
153. 🔥 **High load but low CPU.** Processes are in D state waiting on I/O or NFS. `iostat`, `ps -eo stat,pid,cmd | grep ^D`.
154. 🔥 **Disk full.** `df -h` → `du -xh / --max-depth=1 | sort -rh` → logs and core dumps → `lsof +L1` for deleted-but-open files → clean up and fix rotation.
155. 🔥 **Disk has space but "No space left on device".** Inodes are exhausted. `df -i`, then find directories with millions of small files and delete them.
156. **Deleted a large log but space didn't free.** The process still holds the file open. Restart it or truncate via `/proc/<pid>/fd/<n>`.
157. 🔥 **Memory full / OOM kills.** `free -h`, `ps aux --sort=-%mem`, check for leaks, add swap temporarily, set limits, right-size.
158. **Too many open files.** Raise `LimitNOFILE` and check for fd leaks (`ls /proc/<pid>/fd | wc -l`).
159. **Can't SSH to a server.** Network (SG, NACL, route), sshd down, disk full, wrong key, `/home` permissions, fail2ban ban, host key change. Use the console or SSM.
160. **SSH is slow to connect.** Reverse DNS lookup (`UseDNS no`), GSSAPI auth. Debug with `ssh -vvv`.
161. **Port not reachable.** Is the service listening (`ss -lntp`)? Bound to 127.0.0.1? Local firewall? SG/NACL? Test with `nc -zv`.
162. **DNS not resolving.** `/etc/resolv.conf`, `dig @nameserver`, systemd-resolved status, VPC DNS settings.
163. **Time drift breaking TLS/auth.** chrony status, Amazon Time Sync, `timedatectl`.
164. **Service fails to start.** `systemctl status`, `journalctl -xeu svc`. Wrong path or permissions, port in use, SELinux denial (`ausearch -m avc`).
165. **Cron job not running.** Cron daemon status, syntax, PATH (use absolute paths), permissions, `%` must be escaped, check `/var/log/cron`.
166. **Filesystem read-only.** I/O errors → `dmesg`. Fix the underlying disk, fsck, remount.
167. **Server rebooted unexpectedly.** `last -x reboot`, `journalctl -b -1 -p err`, kernel panic, OOM, hardware, a scheduled patch reboot.
168. **Zombie processes accumulating.** Fix or restart the parent that doesn't reap its children.
169. **Process stuck in D state.** Usually hung NFS or storage. Check mounts and storage health; you can't kill it until the I/O returns.
170. **Network packet loss.** `mtr host`, `ethtool -S`, interface errors, MTU mismatch (`ping -M do -s 1472`).
171. 🔥 **Script: find the top 10 IPs in an access log.** `awk '{print $1}' access.log | sort | uniq -c | sort -rn | head`
172. **Script: count HTTP status codes.** `awk '{print $9}' access.log | sort | uniq -c | sort -rn`
173. **Script: requests per minute.** `awk '{print substr($4,2,17)}' access.log | uniq -c`
174. 🔥 **Script: disk usage alert.**
```bash
df -P | awk 'NR>1 && $5+0 > 80 {print $6, $5}' | while read m p; do echo "ALERT $m $p" | mail -s disk ops@x.com; done
```
175. **Script: check that a list of URLs is up.**
```bash
while read -r u; do code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 "$u"); echo "$u $code"; done < urls.txt
```
176. **Script: restart a service if it's down.** `systemctl is-active --quiet nginx || systemctl restart nginx`.
177. **Script: delete files older than 7 days.** `find /var/log/app -type f -mtime +7 -delete`.
178. **Script: backup with rotation.** `tar czf /bk/app-$(date +%F).tgz /opt/app && ls -1t /bk/*.tgz | tail -n +8 | xargs -r rm`.
179. **Script: monitor a process and log its memory every minute.** `while true; do ps -o rss= -p $PID >> mem.log; sleep 60; done`.
180. **Script: create users from a CSV.** `while IFS=, read -r u g; do useradd -m -G "$g" "$u"; done < users.csv`.
181. **Script: compare two directories.** `diff -rq dir1 dir2` or `rsync -avn --delete`.
182. **Script: replace a string in all files recursively.** `grep -rl old . | xargs sed -i 's/old/new/g'`.
183. **Script: find the largest 10 files.** `find / -xdev -type f -printf '%s %p\n' | sort -rn | head`.
184. **Script: check SSL certificate expiry.**
```bash
echo | openssl s_client -servername $H -connect $H:443 2>/dev/null | openssl x509 -noout -enddate
```
185. **Script: parse JSON from an API and alert.** `curl -s api | jq -e '.status=="ok"' || alert`.
186. **Script: check whether a port is open on multiple hosts.** Loop over the hosts with `nc -zvw2 $h 443`.
187. **Script: rotate logs manually without restarting the app.** `cp app.log app.log.1 && : > app.log` (copytruncate pattern).
188. **Script: tail a log and alert on "ERROR".** `tail -Fn0 app.log | grep --line-buffered ERROR | while read l; do notify "$l"; done`.
189. **Script: count unique visitors per day.** `awk '{split($4,a,":"); print a[1], $1}' access.log | sort -u | cut -d' ' -f1 | uniq -c`.
190. **Script: reverse a string / check a palindrome.** `rev <<< "$s"`; compare with the original.
191. **Script: sum a column in a CSV.** `awk -F, '{s+=$3} END {print s}' data.csv`.
192. **Script: print lines between two patterns.** `sed -n '/START/,/END/p' file`.
193. **Script: remove blank lines and comments.** `grep -Ev '^\s*(#|$)' file`.
194. **Script: check whether a user exists.** `id -u bob &>/dev/null && echo yes`.
195. **Script: health check that exits non-zero for monitoring.** Use proper exit codes: `curl -f` returns 22 on HTTP errors.
196. **Securing a newly launched server: steps?** Patch, create a user, SSH keys only, disable root, firewall, fail2ban, auditd, time sync, CloudWatch agent, CIS AMI.
197. **Need to find what changed on a server.** `rpm -qa --last`, `/var/log/dnf.log`, `journalctl`, config management history, `find /etc -mmin -60`.
198. **Moving a large directory to a new disk with minimal downtime.** `rsync` while live, then stop the app, final `rsync --delete`, switch the mount, start.
199. **Investigate a suspected compromise.** Isolate first. Check `last`, `w`, unusual processes and connections (`ss -tp`), crontabs, `~/.ssh/authorized_keys`, `/tmp` binaries. Preserve evidence and rebuild.
200. 🔥 **Tell me about a Linux production issue you solved.** STAR, e.g. "/var full from an unrotated app log; disk alert fired; truncated it safely, added logrotate with copytruncate plus a CloudWatch disk alarm; no recurrence."
