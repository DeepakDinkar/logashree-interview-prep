# 🅰️ Ansible: 200 Interview Questions (Basics → Scenarios)

> These are typical interview questions based on commonly reported patterns. They are **not** verified transcripts from Glassdoor, AmbitionBox or similar sites.
> 🔥 = frequently asked · 🟢 Basics (1–50) · 🟡 Intermediate (51–110) · 🟠 Advanced (111–150) · 🔴 Scenarios (151–200)

---

## 🟢 Basics (1–50)

1. 🔥 **What is Ansible?** An agentless configuration management and automation tool that works over SSH (WinRM for Windows) and is written in YAML.
2. 🔥 **Agentless meaning?** Nothing is installed on managed nodes. They only need SSH and Python.
3. **Control node vs managed node?** Where Ansible runs vs the hosts it configures.
4. 🔥 **Ansible vs Terraform?** Ansible configures servers and software and is procedural-ish. Terraform provisions infrastructure declaratively and keeps state.
5. **Ansible vs Puppet/Chef?** No agents, push-based, YAML. Puppet and Chef use agents, pull from a server, and have their own DSL/Ruby.
6. 🔥 **Inventory?** The list of hosts and groups (INI or YAML), either static or dynamic.
7. **Sample INI inventory?**
```ini
[web]
web1 ansible_host=10.0.1.10
[db]
db1 ansible_host=10.0.2.10
```
8. **Default inventory path?** `/etc/ansible/hosts`. Override with `-i`.
9. **Ad-hoc command?** `ansible web -m ping`, `ansible all -m shell -a "uptime"`
10. **Module?** A unit of work such as `apt`, `yum`, `copy`, `service` or `file`.
11. 🔥 **Playbook?** A YAML file listing plays. Each play maps hosts to tasks.
12. **Play vs task?** A play targets a group of hosts. A task calls one module.
13. **Basic playbook?**
```yaml
- hosts: web
  become: true
  tasks:
    - name: Install nginx
      apt: { name: nginx, state: present, update_cache: true }
    - name: Start nginx
      service: { name: nginx, state: started, enabled: true }
```
14. **Run a playbook?** `ansible-playbook -i inventory site.yml`
15. 🔥 **Idempotency?** Running again changes nothing if the host is already in the desired state.
16. **`become`?** Privilege escalation, i.e. sudo.
17. **`ansible.cfg`?** Config file, searched in this order: `ANSIBLE_CONFIG` env var → current directory → `~/.ansible.cfg` → `/etc/ansible`.
18. **`gather_facts`?** Collects host facts (OS, IPs, memory) with the setup module.
19. **Show facts?** `ansible host -m setup`
20. **Variables?** Defined in the playbook, inventory, group_vars, host_vars, extra-vars or roles.
21. **Use a variable?** `"{{ app_port }}"` in Jinja2. Quote it if the value starts with a `{{`.
22. **`group_vars` / `host_vars`?** Directories of variable files per group or per host.
23. **Handlers?** Tasks that only run when notified, e.g. restarting nginx after a config change.
```yaml
  notify: restart nginx
handlers:
  - name: restart nginx
    service: { name: nginx, state: restarted }
```
24. **When do handlers run?** At the end of the play, once, even if notified several times.
25. **`copy` vs `template`?** `copy` sends a static file. `template` renders Jinja2 first.
26. **`file` module?** Creates directories and symlinks, and sets permissions.
27. **`lineinfile`?** Makes sure a particular line is in a file.
28. **`command` vs `shell`?** `command` has no shell features but is safer. `shell` supports pipes and redirects.
29. **`user` module?** Manages Linux users.
30. **`package` module?** A generic package manager wrapper.
31. **`service`/`systemd`?** Manages services.
32. **`debug` module?** Prints variables: `debug: var=result`.
33. **`register`?** Saves a task's output to a variable.
34. **`when`?** Conditional: `when: ansible_os_family == "Debian"`.
35. **Loops?** `loop: [a, b, c]` with `{{ item }}`.
36. **Tags?** Run part of a playbook: `--tags deploy`, `--skip-tags slow`.
37. **Check mode?** `--check` is a dry run. `--diff` shows the changes.
38. **Limit hosts?** `--limit web1`
39. **Verbosity?** `-v` up to `-vvvv` for debugging.
40. **YAML gotchas?** Indentation, and `yes`/`no` being read as booleans.
41. **Roles?** A standard structure for reusable automation: tasks, handlers, templates, vars, defaults.
42. **Create a role skeleton?** `ansible-galaxy init myrole`
43. **Ansible Galaxy?** Hub for sharing roles and collections.
44. **Collections?** The packaging format for modules, roles and plugins, e.g. `amazon.aws`.
45. **FQCN?** Fully qualified collection name, e.g. `ansible.builtin.copy`. Best practice.
46. **SSH key auth setup?** `ssh-copy-id`, or `ansible_ssh_private_key_file`.
47. **Ansible on Windows?** WinRM or SSH, with `win_*` modules.
48. **Python requirement?** Managed nodes need Python. The `raw` module can bootstrap it.
49. **`ansible-doc`?** Module documentation: `ansible-doc apt`.
50. **`ansible --version`?** Shows the version, config file and Python path.

## 🟡 Intermediate (51–110)

51. 🔥 **Variable precedence (simplified)?** Role defaults (lowest) < inventory vars < group_vars < host_vars < play vars < role vars < set_fact/registered < `-e` extra vars (highest).
52. **`defaults/` vs `vars/` in a role?** Defaults are easy to override. Vars have high precedence.
53. 🔥 **Ansible Vault?** Encrypts sensitive variables or files. `ansible-vault create/edit/encrypt`.
54. **Run with Vault?** `--ask-vault-pass` or `--vault-password-file`.
55. **Encrypt a single string?** `ansible-vault encrypt_string 'secret' --name db_pass`
56. **Multiple vault IDs?** `--vault-id dev@prompt --vault-id prod@file`
57. **`include_tasks` vs `import_tasks`?** `include` is dynamic (runtime, works with loops). `import` is static (parse time, tags pass through).
58. **`include_role` vs `import_role`?** Same dynamic vs static distinction.
59. **`block`/`rescue`/`always`?** try/catch/finally for tasks.
60. **`ignore_errors`?** Carries on after a failure. Use sparingly.
61. **`failed_when` / `changed_when`?** Define your own failure and change conditions.
62. **Make a `shell` task idempotent?** Use `creates:`/`removes:`, or `changed_when`.
63. **Jinja2 filters?** `default`, `upper`, `join`, `to_json`, `regex_replace`, `selectattr`.
64. **`default` filter?** `{{ port | default(80) }}`
65. **Lookup plugins?** Pull external data: `lookup('file', ...)`, `lookup('env', 'HOME')`, `aws_ssm`.
66. **Facts caching?** jsonfile or redis caching speeds up large runs.
67. **Custom facts?** `.fact` files in `/etc/ansible/facts.d`.
68. **`set_fact`?** Sets a variable at runtime.
69. **`delegate_to`?** Runs a task on another host, e.g. taking a node out of the load balancer.
70. **`run_once`?** Runs the task on one host only, e.g. a DB migration.
71. **`local_action` / `connection: local`?** Runs on the control node.
72. 🔥 **`serial`?** Rolling updates: `serial: 2` or `"25%"`.
73. **`max_fail_percentage`?** Stops the rollout if too many hosts fail.
74. **Strategies?** `linear` (default), `free`, `host_pinned`.
75. **`forks`?** Number of parallel hosts (default 5). Increase it for large fleets.
76. **`async` / `poll`?** Long-running tasks: fire and forget, or poll for completion.
77. **`wait_for`?** Waits for a port or file, e.g. after a restart.
78. **`uri` module?** HTTP checks or API calls.
79. **`assert` module?** Checks preconditions.
80. **Dynamic inventory?** Plugins that build the inventory from AWS, Azure or GCP.
81. **AWS EC2 inventory plugin?**
```yaml
plugin: amazon.aws.aws_ec2
regions: [us-east-1]
keyed_groups: [{ key: tags.Role, prefix: role }]
```
82. **Inventory graph?** `ansible-inventory --graph`
83. **Group of groups?** `[prod:children]`
84. **`hostvars` / `groups` magic vars?** Access other hosts' variables and group membership.
85. **`ansible_facts` vs `ansible_*` vars?** Same data. The namespaced `ansible_facts` form is preferred.
86. **Template with a loop?** `{% for h in groups['web'] %}server {{ hostvars[h].ansible_host }};{% endfor %}`
87. **`notify` multiple handlers?** Pass a list, or use `listen:` topics.
88. **`meta: flush_handlers`?** Runs pending handlers immediately.
89. **`pre_tasks` / `post_tasks`?** Run before and after roles, e.g. LB drain and re-add.
90. **Role dependencies?** `meta/main.yml` with `dependencies:`.
91. **`requirements.yml`?** Lists the roles and collections to install with `ansible-galaxy install -r`.
92. **Ansible-lint?** A linter for best practices. Run it in CI.
93. **Molecule?** A framework for testing roles in Docker or VMs.
94. **Testing flow?** Lint → syntax check → molecule converge → idempotency check → verify.
95. **`--syntax-check`?** Validates the YAML and structure.
96. **`--start-at-task`?** Resumes from a specific task.
97. **`--step`?** Confirms each task interactively.
98. **`no_log: true`?** Hides sensitive output.
99. **`environment:`?** Sets environment variables for tasks.
100. **Privilege escalation methods?** sudo, su, doas, runas.
101. **SSH pipelining?** Fewer SSH operations, so it's faster. Needs `requiretty` turned off.
102. **ControlPersist?** Reuses SSH connections.
103. **Mitogen?** A third-party strategy plugin that speeds up runs (check compatibility first).
104. **`get_url` / `unarchive`?** Download and extract artifacts.
105. **`git` module?** Clones or checks out a repo at a given version.
106. **`cron` module?** Manages cron entries.
107. **`firewalld`/`ufw` modules?** Firewall rules.
108. **`mount` module?** Manages fstab and mounts.
109. **`stat` module?** File info to drive conditions.
110. **`synchronize`?** An rsync wrapper.

## 🟠 Advanced (111–150)

111. **How Ansible executes a task?** It builds a Python module payload, copies it over SSH, runs it on the node, returns JSON, and cleans up.
112. **Custom module?** A Python file that uses `AnsibleModule`, placed in `library/` or a collection.
113. **Custom filter plugin?** In `filter_plugins/`, returns a dict of functions.
114. **Callback plugins?** Change output or send results elsewhere (profile_tasks, json, Slack).
115. **`profile_tasks`?** Shows which tasks are slow.
116. **Connection plugins?** ssh, local, docker, winrm, aws_ssm.
117. **Ansible over SSM (no SSH)?** The `community.aws.aws_ssm` connection plugin, with an S3 bucket for transfer.
118. **AWX / Ansible Automation Platform?** A web UI and API with RBAC, credentials, scheduling, workflows and logging.
119. **Execution environments?** Container images that bundle Ansible, collections and dependencies.
120. **ansible-navigator / ansible-builder?** Run playbooks in EEs / build EE images.
121. **Credentials in AWX?** Stored encrypted and injected at runtime, never shown to users.
122. **Workflow templates?** Chain jobs with success and failure branches.
123. **Ansible + Terraform together?** Terraform creates the infrastructure and outputs the IPs or tags. Ansible configures it through dynamic inventory.
124. **Ansible in CI/CD?** Lint and test in CI, then run the playbook with vault credentials from the secret store.
125. **Ansible for K8s?** `kubernetes.core.k8s` to apply manifests, and `helm` modules.
126. **Immutable vs mutable infrastructure?** Ansible patches live servers. Packer + Ansible bake AMIs instead.
127. **Packer + Ansible?** The ansible provisioner configures the image, which then becomes a golden AMI.
128. **Scaling to 5,000 hosts?** More forks, pipelining, fact caching, `free` strategy, splitting runs, AWX instance groups.
129. **Secrets beyond Vault?** HashiCorp Vault or AWS Secrets Manager via lookups.
130. **Drift detection?** Scheduled `--check --diff` runs that report changes.
131. **Rollback strategy?** Redeploy the previous version (store it as a variable), use blue/green, or snapshots.
132. **Zero-downtime deploy?** `serial`, drain from the LB with delegate_to, deploy, health check, re-add.
133. **Variable scoping pitfalls?** `set_fact` persists for the host for the rest of the run. Overly high precedence can surprise you.
134. **`hash_behaviour=merge`?** Deprecated. Use the `combine` filter instead.
135. **`combine` filter?** Merges dicts: `{{ base | combine(override, recursive=True) }}`.
136. **`json_query`?** JMESPath queries over data.
137. **Error handling at scale?** `any_errors_fatal`, `max_fail_percentage`, and block/rescue.
138. **`throttle`?** Caps how many hosts run a particular task in parallel.
139. **`check_mode: false` per task?** Forces a task to run even in `--check` (e.g. data gathering).
140. **Make roles reusable?** Sensible defaults, no hardcoded values, document the variables, test with Molecule.
141. **Collections vs roles?** Collections package modules, plugins and roles with versioning.
142. **Version-pinning collections?** `requirements.yml` with exact versions.
143. **Ansible security hardening?** Vault, `no_log`, least-privilege SSH users, signed collections, separate EEs.
144. **Become password handling?** Vault-encrypted `ansible_become_password`, or NOPASSWD sudo for an automation user.
145. **Inventory per environment?** `inventories/dev`, `inventories/prod`, each with its own group_vars.
146. **Recommended repo structure?** `site.yml`, `roles/`, `inventories/<env>/`, `group_vars/`, `collections/requirements.yml`.
147. **Windows patching via Ansible?** `win_updates` with categories, a reboot, and serial batches.
148. **Linux patching?** `dnf: name='*' state=latest`, `reboot` module, serial, pre/post checks.
149. **The `reboot` module?** Reboots and waits for the host to come back.
150. **Ansible event-driven (EDA)?** Rulebooks react to events (alerts, webhooks) and run playbooks.

## 🔴 Scenarios & Problem Solving (151–200)

151. 🔥 **Install nginx on 100 servers with zero downtime.**
```yaml
- hosts: web
  serial: "20%"
  max_fail_percentage: 10
  pre_tasks:
    - name: Drain from ALB
      delegate_to: localhost
      community.aws.elb_target: { target_group_arn: "{{ tg }}", target_id: "{{ ec2_id }}", state: absent }
  roles: [nginx]
  post_tasks:
    - uri: { url: "http://{{ ansible_host }}/healthz", status_code: 200 }
      retries: 5
      delay: 5
      register: r
      until: r.status == 200
    - name: Re-add to ALB
      delegate_to: localhost
      community.aws.elb_target: { target_group_arn: "{{ tg }}", target_id: "{{ ec2_id }}", state: present }
```
152. 🔥 **The playbook reports "changed" every run.** A `shell`/`command` task isn't idempotent. Add `creates:` or `changed_when:`, or use a proper module.
153. 🔥 **"UNREACHABLE" on some hosts.** Check the SSH key and user, security groups/port 22, `ansible_host`, the bastion `ProxyJump`, and `-vvvv` output.
154. **"Permission denied" with become.** Check sudoers, `become_user`, the become password, and `requiretty`.
155. **"/usr/bin/python: not found".** Set `ansible_python_interpreter=/usr/bin/python3` or `auto_silent`.
156. **The playbook is slow on 1,000 hosts.** forks=50+, pipelining, `gather_facts: false` or fact caching, `free` strategy, `profile_tasks` to find slow tasks.
157. **Hosts are in private subnets with no bastion.** Use the SSM connection plugin.
158. **A secret leaked in the job output.** Add `no_log: true`, rotate the secret, and purge the logs in AWX/CI.
159. **Different config per environment.** Separate inventories with group_vars, and one template with variables.
160. **Restart the service only if the config changed.** `template` + `notify` handler.
161. **Run a DB migration once across the cluster.** `run_once: true` + `delegate_to: "{{ groups['app'][0] }}"`
162. **Roll back a bad deploy.**
```yaml
- block:
    - include_tasks: deploy.yml
  rescue:
    - include_tasks: rollback.yml   # symlink to previous release
    - fail: { msg: "Deploy failed, rolled back" }
```
163. **Patch Linux servers monthly with a reboot.** `serial: 1` for each AZ group, `dnf update`, `reboot`, health check, Slack report.
164. **Create users from a list with SSH keys.**
```yaml
- user: { name: "{{ item.name }}", groups: wheel, append: true }
  loop: "{{ users }}"
- authorized_key: { user: "{{ item.name }}", key: "{{ item.key }}" }
  loop: "{{ users }}"
```
165. **Remove users that have left.** Keep a `state: absent` list, or compare against facts.
166. **Make sure a line exists in sshd_config and validate it.** `lineinfile` with `validate: 'sshd -t -f %s'`, then notify a restart.
167. **Deploy an app from an S3 artifact.** `amazon.aws.s3_object` get → `unarchive` → symlink switch → restart handler.
168. **Find hosts with disk over 80%.** `shell: df -h /` registered, then `when` parsing, or `ansible_mounts` facts with selectattr.
169. **Gather the OS version of every host into a report.** A `template` delegated to localhost with `run_once`, looping over `hostvars`.
170. **Inventory needs EC2 tags as groups.** The aws_ec2 plugin with `keyed_groups` on `tags.Role` and `tags.Env`.
171. **Terraform outputs the IPs. How does Ansible pick them up?** Dynamic inventory by tag (best), or Terraform writing an inventory file with `local_file`.
172. **Ansible run from GitHub Actions.** Install collections, write the vault password from secrets to a temp file, run with OIDC-assumed AWS creds for dynamic inventory.
173. **One host is failing and blocking the whole run.** Use `--limit '!badhost'`, or `max_fail_percentage` / `ignore_unreachable`.
174. **The template renders wrong (escaped quotes).** Use the `to_nice_yaml`/`to_json` filters and check the quoting in YAML.
175. **Handlers didn't run because a later task failed.** `--force-handlers`, or `meta: flush_handlers` earlier.
176. **Install different packages per OS.** `include_vars: "{{ ansible_os_family }}.yml"`, then the `package` module.
177. **Configure an nginx upstream from the inventory.** A Jinja loop over `groups['app']` in the template.
178. **Harden SSH across the fleet (CIS basics).** No root login, no password auth, a protocol/ciphers list. Validate and reload with a handler.
179. **Install Docker and run a container.** The docker role (geerlingguy.docker) + `community.docker.docker_container`.
180. **Get an HTTP check result and fail if unhealthy.** `uri` with `status_code: 200` and `until`/`retries`.
181. **A playbook needs a value from AWS SSM.** `lookup('amazon.aws.aws_ssm', '/prod/db/host')`
182. **Copy a file only if the remote checksum differs.** `copy` already compares checksums. This is idempotent by default.
183. **Mass-change a config value in 500 servers safely.** `--check --diff` first, `serial`, canary group, then the full rollout.
184. **Run the playbook only on hosts changed in this PR.** Dynamic `--limit` computed from the changed group_vars in CI.
185. **Molecule test for a role.** `molecule init scenario`, Docker driver, converge, idempotence, verify with testinfra or ansible asserts.
186. **Speed up fact gathering.** `gather_subset: [network, hardware]` or `!all`, plus caching.
187. **Ad-hoc restart of a service on all web servers.** `ansible web -b -m service -a "name=nginx state=restarted" -f 10`
188. **Check which hosts have a package version.** `ansible all -m package_facts`, or `shell: rpm -q openssl`.
189. **Configure CloudWatch agent on all EC2.** Template the agent JSON, install the package, start it with `-a fetch-config`.
190. **Kubernetes node prep via Ansible.** Disable swap, load kernel modules, set sysctls, install containerd, kubeadm join.
191. **AWX job takes the wrong credentials.** Check the job template credential, the inventory source credential, and the EE contents.
192. **Ansible vs user-data for EC2 bootstrapping?** User-data/cloud-init suits one-time bootstrap at launch. Ansible suits ongoing config and fleet changes. Golden AMIs combine the two.
193. **Avoid configuration drift long term.** Scheduled check-mode runs, immutable AMIs, and limited SSH access.
194. **Run a task only on the first host of each AZ.** Group by `placement.availability_zone` with `group_by`, then `run_once` per group.
195. **Decrypt vault in CI without exposing it.** A vault password file from a CI secret with `chmod 600`, deleted in `always:`.
196. **Migrate shell scripts to Ansible.** Map each command to a module, add idempotency, roles and variables, and test with Molecule.
197. **Ensure the timezone and NTP are set fleet-wide.** `community.general.timezone` + chrony template + handler.
198. **Write output of a command from all hosts to one local file.** Register, then `copy: content` delegated to localhost, looping over hostvars.
199. **Design the Ansible structure for a 3-environment, 200-host company.** Inventories per environment with dynamic AWS inventory, roles in collections, AWX with RBAC, Vault or Secrets Manager, Molecule + lint in CI, scheduled drift checks.
200. **Describe an Ansible automation you built.** Use STAR. For example: "Monthly patching for 300 EC2 instances over SSM, rolling by AZ with health checks and automated reboot. Took 2 days of manual work down to a 40-minute unattended run."
