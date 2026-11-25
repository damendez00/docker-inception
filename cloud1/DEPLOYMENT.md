# Cloud-1 — what was built, and why

This document explains the Cloud-1 deployment from zero: what each file does,
why it exists, how the pieces talk to each other, and how to prove it works.
It is written for someone learning DevOps, so it starts with the mental model
and builds up.

If you only want the commands, read `README.md`. This file is the "why".

---

## 1. The goal

Cloud-1 asks for a fully automated deployment of a WordPress site on a fresh
Ubuntu server, using containers, with:

- WordPress, phpMyAdmin and a SQL database
- one process per container
- only ports 22, 80 and 443 reachable from the internet
- HTTPS
- URL-based routing between the site and the admin UI
- data that survives a reboot
- repeatable, idempotent deployment from a clean machine
- no hardcoded secrets

The result is a small Ansible project in `cloud1/` that prepares a server and
runs a Docker Compose stack on it.

---

## 2. The mental model

Two computers are involved.

```text
┌─────────────────────────────┐        SSH         ┌──────────────────────────────┐
│  Your machine               │  ───────────────▶  │  Cloud server (EC2)          │
│  "control node"             │                    │  "managed node"              │
│                             │                    │                              │
│  ansible-playbook site.yml  │  pushes Python     │  Ubuntu 24.04                │
│  reads the inventory        │  modules over SSH  │  runs Docker + Compose       │
│  renders templates          │                    │  runs the containers         │
└─────────────────────────────┘                    └──────────────────────────────┘
```

Ansible does not need an agent on the server. It connects over SSH, copies a
small Python program, runs it, and deletes it. That is why the only
prerequisite on a fresh server is SSH and Python.

There are two layers of automation, and it helps to keep them separate:

| Layer | Tool | Responsibility |
|---|---|---|
| Server preparation | Ansible | install packages, configure the firewall, generate certificates, write config files |
| Application runtime | Docker Compose | run nginx, WordPress, MariaDB and phpMyAdmin |

Ansible builds the stage; Compose runs the play.

Vocabulary used throughout:

| Term | Meaning |
|---|---|
| **Inventory** | the list of servers Ansible can talk to, plus how to log in |
| **Playbook** | a file listing which roles run, in which order |
| **Role** | a reusable bundle of tasks, defaults, templates and handlers |
| **Task** | one declarative step, e.g. "install these packages" |
| **Handler** | a task that runs only when something changed, e.g. restart a service |
| **Facts** | information Ansible discovers about the server (OS, CPU architecture...) |
| **Idempotent** | running it twice gives the same end state, and the second run reports "no change" |
| **Vault** | Ansible's encryption for secret variable files |
| **Bind mount** | a host directory mapped into a container, so data lives on the host |
| **FastCGI / PHP-FPM** | the protocol/process that executes PHP for nginx |

---

## 3. The final architecture

```text
                        Internet
                           │
                     ports 22 / 80 / 443
                           │
                  ┌────────▼─────────┐
                  │  AWS security    │  (cloud firewall, outside the repo)
                  │  group           │
                  └────────┬─────────┘
                           │
                  ┌────────▼─────────┐
                  │  UFW             │  (host firewall, managed by Ansible)
                  └────────┬─────────┘
                           │
                  ┌────────▼─────────────────────────────┐
                  │  cloud1-nginx  (nginx:1.27-alpine)   │
                  │  ports 80 → 301 → https              │
                  │  port 443, TLS certificate           │
                  └───┬───────────────────────┬──────────┘
                      │ /                     │ /phpmyadmin/
                      │ FastCGI :9000         │ HTTP proxy :80
              ┌───────▼────────┐      ┌───────▼───────────┐
              │ cloud1-         │      │ cloud1-phpmyadmin │
              │ wordpress       │      │ (phpmyadmin:5)    │
              │ (php8.3-fpm)    │      │                   │
              └───────┬─────────┘      └───────┬───────────┘
                      │                        │
                      └──────────┬─────────────┘
                                 │ private Docker network
                                 │ cloud1-backend
                      ┌──────────▼──────────┐
                      │ cloud1-mariadb      │
                      │ (mariadb:11.4)      │
                      │ no published port   │
                      └─────────────────────┘
```

Three rules make this safe:

1. Only nginx publishes ports.
2. MariaDB and phpMyAdmin are reachable only on the internal Docker network.
3. Two firewalls exist: AWS security groups (cloud level) and UFW (host
   level). Both must allow 22/80/443, and neither is configured by the other.

---

## 4. What was done, step by step

### Step 0 — The server

The instance is an AWS EC2 `t3.small`: 2 vCPU, ~2 GB RAM, 17 GB disk,
Ubuntu 24.04.

Why this matters: the first instance had 412 MB of RAM and no swap. Installing
Docker would have worked, but nginx + PHP-FPM + MariaDB + phpMyAdmin together
would have been killed by the kernel (OOM) under normal load. 2 GB is the
smallest comfortable size for this stack.

The subject mentions Ubuntu 22.04. The playbook is written to work on both:
the only OS-specific value is `ansible_facts['distribution_release']`
(`noble` on 24.04, `jammy` on 22.04), which is passed to Docker's apt
repository. Nothing pins the codename by hand.

### Step 1 — Ansible configuration and inventory

Files: `ansible.cfg`, `requirements.yml`, `inventory/`.

`ansible.cfg` is read automatically when you run commands from `cloud1/`.
It defines:

| Setting | Why |
|---|---|
| `inventory = inventory/hosts.yml` | no need to pass `-i` every time |
| `roles_path = roles` | tells Ansible where the roles live |
| `stdout_callback = default` + `result_format = yaml` | readable output |
| `host_key_checking = True` | refuse unknown SSH host keys (MITM protection) |
| `interpreter_python = auto_silent` | find Python on the server quietly |
| `forks = 10` | deploy up to 10 servers in parallel |
| `vault_password_file = .vault_pass` | decrypt secrets non-interactively |

`requirements.yml` pins the three Ansible collections (`community.docker`,
`community.general`, `ansible.posix`). Pinning avoids the classic "it worked
last month" problem: collections change and modules get deprecated.

The real inventory (`inventory/hosts.yml`) is **not committed**. It contains
the server address and the SSH key path, which are environment-specific.
`inventory/hosts.example.yml` is the committed template; Git ignores the real
file.

### Step 2 — `common` role: a clean base

Tasks: refresh apt, install base packages, set the timezone, fix root SSH,
harden SSH.

Why each package exists:

| Package | Used for |
|---|---|
| `ca-certificates`, `curl`, `gnupg` | trusting and downloading the Docker repository |
| `python3-apt` | lets Ansible's `apt` module work |
| `openssl` | generating the TLS certificate |
| `ufw` | the host firewall, configured later |
| `git`, `jq`, `unzip` | general debugging and deployment utilities |

The timezone is set with `community.general.timezone`, which uses
`timedatectl`. Logs across containers and the host then agree on time.

**Root SSH.** Ubuntu cloud images ship a root `authorized_keys` entry that
forces a command:

```text
command="echo 'Please login as the user \"ubuntu\" rather than the user \"root\".'"
```

Any key that matches hits that line, so `ssh root@server` is refused. Cloud-1's
defense expects root access. The role derives the public key from the inventory
private key with `ssh-keygen -y`, then writes it to `/root/.ssh/authorized_keys`
with `exclusive: true`, which replaces the forced-command entry.

SSH is hardened with a drop-in file rather than editing the main config:

```text
/etc/ssh/sshd_config.d/99-cloud1.conf
```

```text
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
```

`prohibit-password` means root may log in only with a key, never a password.
A handler restarts `ssh` only when this file changes.

### Step 3 — `docker` role: install Docker properly

The role adds Docker's official apt repository, then installs:

- `docker-ce` — the engine (daemon + CLI)
- `docker-ce-cli` — the command line client
- `containerd.io` — the low-level container runtime
- `docker-buildx-plugin` — advanced image builds
- `docker-compose-plugin` — the `docker compose` subcommand

Two details worth understanding:

**Architecture mapping.** Docker's repository expects Debian names (`amd64`,
`arm64`), while Ansible reports `x86_64`/`aarch64`. The role translates them:

```yaml
docker_apt_arch: >-
  {{ 'amd64' if ansible_facts['architecture'] == 'x86_64'
     else ('arm64' if ansible_facts['architecture'] == 'aarch64'
     else ansible_facts['architecture']) }}
```

**Log rotation.** `/etc/docker/daemon.json` caps container logs at three files
of 10 MB each. Without it, a chatty container can fill a 17 GB disk. The file
is rendered by a template and its handler restarts Docker only when the content
changes.

The role also enables Docker at boot (`enabled: true`), which is half of the
"survives a reboot" requirement. The other half is `restart: unless-stopped`
on every container.

### Step 4 — `firewall` role: UFW

Order matters here:

1. allow 22, 80 and 443
2. set the default incoming policy to deny
3. enable UFW

Allowing SSH **before** enabling the firewall prevents locking yourself out of
the server.

UFW only filters the operating system. AWS security groups filter before
traffic even reaches the machine, so the role prints a reminder that 22/80/443
must also be open in the cloud console.

### Step 5 — `tls` role: certificates

A self-signed certificate is generated with `openssl`:

```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 825 \
  -keyout privkey.pem -out fullchain.pem \
  -subj "/CN=<host>" -addext "subjectAltName=IP:<address>"
```

The certificate embeds the host name, so it becomes wrong if the server gets a
new IP. To handle that, the role writes `certs/.host` containing the host the
certificate was made for. When that value changes, the old certificate is
deleted and a new one is generated. That is why stopping and starting an EC2
instance does not leave you with a broken certificate.

The private key is restricted to `0600`.

`cloud1_domain` decides the subject: leave it empty to certify the IP address,
or set a domain later. For a trusted certificate, this role is the place to
swap in certbot and Let's Encrypt.

### Step 6 — `stack` role: the Docker Compose stack

The role creates `/opt/cloud1`, renders three templates, and starts Compose.

```text
/opt/cloud1/
├── .env                  # secrets, mode 0600
├── docker-compose.yml
├── nginx/default.conf
├── certs/
│   ├── fullchain.pem
│   ├── privkey.pem
│   └── .host
└── data/
    ├── mariadb/          # database files (uid 999)
    └── wordpress/        # WordPress files (uid 33)
```

**Why bind mounts instead of Docker volumes?** The data lives in a normal
directory you can inspect, back up with `rsync`, and reason about. It also
makes "data survives a reboot" obvious: the files are on the host filesystem,
not inside a container. The directories are created with the same UID as the
process inside the container (`999` for MariaDB, `33` for www-data), otherwise
the container cannot write to them.

**Containers:**

| Service | Image | Why |
|---|---|---|
| `mariadb` | `mariadb:11.4` | LTS branch, official healthcheck script |
| `wordpress` | `wordpress:php8.3-fpm` | official image, no Apache inside, matches nginx's FastCGI model |
| `phpmyadmin` | `phpmyadmin:5-apache` | official image; its Apache handles phpMyAdmin's own static files |
| `nginx` | `nginx:1.27-alpine` | small, current, serves TLS and routes requests |
| `wpcli` | `wordpress:cli` | one-shot `wp` commands, not a long-running service |

The `wpcli` service is under the Compose profile `tools`, so `docker compose up`
never starts it. It only runs when explicitly invoked with
`docker compose run`.

**Startup order and readiness.** WordPress waits for MariaDB's healthcheck:

```yaml
depends_on:
  mariadb:
    condition: service_healthy
```

MariaDB's healthcheck runs `healthcheck.sh --connect --innodb_initialized`,
which means "the server accepts connections and InnoDB finished recovery". This
is stronger than "the container is running".

**Configuration flow.** Ansible renders `.env` from Vault variables. Compose
automatically reads `.env` from the project directory and substitutes
`${MYSQL_PASSWORD}` etc. inside the Compose file. That keeps secrets out of the
Compose file itself, which is the part you show people.

### Step 7 — Request routing and nginx

`nginx/default.conf` is the heart of the URL routing.

```text
https://<host>/               → WordPress (FastCGI to wordpress:9000)
https://<host>/phpmyadmin/    → phpMyAdmin (HTTP proxy to phpmyadmin:80)
http://<host>/...             → 301 redirect to https
```

Why the phpMyAdmin block looks unusual:

```nginx
location ^~ /phpmyadmin/ {
    proxy_pass http://phpmyadmin:80/;
    ...
}
```

- `^~` stops nginx from matching the later `\.php$` regex, which would send
  phpMyAdmin requests to WordPress by mistake.
- the trailing `/` on `proxy_pass` strips the `/phpmyadmin/` prefix, so Apache
  receives `/index.php` and serves it from its document root.
- since Apache no longer sees the prefix, phpMyAdmin would generate links
  without it. `PMA_ABSOLUTE_URI` tells phpMyAdmin to generate links under
  `/phpmyadmin/` again. The CSS check passed, which proves the round trip
  works.

The PHP location hands files to WordPress:

```nginx
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_param HTTPS $https if_not_empty;
    fastcgi_pass wordpress:9000;
}
```

`fastcgi_param HTTPS` matters: without it WordPress thinks it is behind plain
HTTP and can redirect in a loop when its site URL is `https://`.

A handler restarts only the nginx container when the config template changes.

### Step 8 — `wordpress` role: installing WordPress

The official WordPress image creates the files and `wp-config.php` on first
start, but it does not install the site. That is done with WP-CLI, running in
the `wpcli` container which shares the WordPress volume.

Every step is guarded so a second run changes nothing:

| Step | Guard |
|---|---|
| install the site | `wp core is-installed` fails → install |
| fix `home` / `siteurl` | compare current values with the desired URL |
| pretty permalinks | only if the structure is empty |
| second user | `wp user get` fails → create |

The site URL is written to the database, so changing `cloud1_scheme` from
`http` to `https` updates WordPress correctly instead of leaving stale links.

`no_log: true` on tasks containing passwords keeps them out of Ansible output.

### Step 9 — `verify` role: proof instead of hope

The last role asserts the deployment is actually correct:

- the site returns `200` over its public URL
- phpMyAdmin returns `200`
- HTTP returns `301`
- all four services are running
- only 80 and 443 are published, and 3306 is not

If any check fails, the playbook fails. This is what turns "I think it worked"
into "it is verified".

### Step 10 — The reboot test

The playbook was run, the server rebooted, and the playbook was **not** run
again. After boot:

- `systemctl is-enabled docker` → `enabled`
- all four containers were running again
- the site answered `200` with its data intact

That covers two requirements at once: automatic restart and data survival.

---

## 5. Idempotency, concretely

"Idempotent" means the second run reports `changed=0`. The project achieves it
with a few patterns:

| Pattern | Example |
|---|---|
| modules that compare state | `apt`, `file`, `template`, `service` |
| `creates:` guard | `openssl` only generates a certificate if the file is missing |
| `when:` conditions | install WordPress only if `wp core is-installed` fails |
| `changed_when: false` | read-only commands (`docker --version`, `ss -lnt`) |
| `register` + conditional | refresh apt only when the Docker repository actually changed |
| handlers | restart a service only when its config changed |

Real result: the full playbook reports

```text
aws_server : ok=55 changed=0 unreachable=0 failed=0
```

The one exception is the first run after infrastructure changes (new
certificate, new config), where those specific tasks correctly report
`changed`.

---

## 6. Secrets

Developers often leak secrets by committing them. This project avoids that in
three layers:

1. the real values live in `inventory/group_vars/cloud1/vault.yml`, encrypted
   with Ansible Vault (AES-256)
2. the Vault password lives in `cloud1/.vault_pass`, which Git ignores
3. the rendered `/opt/cloud1/.env` has mode `0600` (readable only by root)

Committed files contain only placeholders: `vault.yml.example` and
`hosts.example.yml`.

To see the values:

```bash
cd cloud1
export PATH="$HOME/.local/bin:$PATH"
ansible-vault view inventory/group_vars/cloud1/vault.yml
```

To change one:

```bash
ansible-vault edit inventory/group_vars/cloud1/vault.yml
ansible-playbook site.yml
```

Passwords are used by:

| Variable | Purpose |
|---|---|
| `vault_mysql_root_password` | MariaDB root account |
| `vault_mysql_password` | the WordPress database user |
| `vault_wp_admin_password` | WordPress administrator |
| `vault_wp_user_password` | the second WordPress user |

---

## 7. File-by-file reference

```text
cloud1/
├── ansible.cfg                     # Ansible defaults: inventory, roles, vault, output
├── requirements.yml                # pinned Ansible collections
├── site.yml                        # the playbook: role order
├── README.md                       # runbook (commands)
├── DEPLOYMENT.md                   # this document (explanation)
├── inventory/
│   ├── hosts.yml                   # real server (gitignored)
│   ├── hosts.example.yml           # committed template
│   └── group_vars/cloud1/
│       ├── main.yml                # non-secret settings
│       ├── vault.yml               # encrypted secrets (gitignored)
│       └── vault.yml.example       # secret placeholders
└── roles/
    ├── common/                     # packages, timezone, root SSH, hardening
    ├── docker/                     # Docker Engine + Compose + log rotation
    ├── firewall/                   # UFW: deny by default, allow 22/80/443
    ├── tls/                        # self-signed certificate + regeneration
    ├── stack/                      # directories, .env, Compose, nginx, start
    ├── wordpress/                  # wp-cli install, URL, permalinks, users
    └── verify/                     # smoke tests and assertions
```

Every role follows the same layout:

| Path | Meaning |
|---|---|
| `defaults/main.yml` | overridable variables (lowest priority) |
| `tasks/main.yml` | the work |
| `handlers/main.yml` | actions triggered only by changes |
| `templates/*.j2` | Jinja2 files rendered on the server |

---

## 8. Variables you can change

In `inventory/group_vars/cloud1/main.yml`:

| Variable | Default | Effect |
|---|---|---|
| `cloud1_domain` | `""` | certificate subject; empty means the server IP |
| `cloud1_scheme` | `https` | `http` disables TLS blocks and the 443 port |
| `cloud1_timezone` | `Etc/UTC` | server timezone |
| `cloud1_project_dir` | `/opt/cloud1` | where the stack lives on the server |
| `cloud1_db_name` / `cloud1_db_user` | `wordpress` | database names |
| `cloud1_wp_title` | `Cloud-1` | site title |
| `cloud1_wp_admin_user` | `admin` | administrator login |
| `cloud1_root_ssh_public_key` | `""` | extra root key; empty derives it from the inventory key |

In `roles/*/defaults/main.yml`: image tags, ports, UIDs, package lists.

---

## 9. Running it from scratch

On a new machine, after cloning:

```bash
cd cloud1
export PATH="$HOME/.local/bin:$PATH"

# 1. install the pinned collections
ansible-galaxy collection install -r requirements.yml

# 2. create the inventory from the template
cp inventory/hosts.example.yml inventory/hosts.yml
#    edit the address, user and key path

# 3. create the secrets
ansible-vault create inventory/group_vars/cloud1/vault.yml
#    or copy vault.yml.example, fill it, then encrypt it

# 4. check connectivity (no changes)
ansible -m ping all

# 5. deploy
ansible-playbook site.yml

# 6. prove it
ansible-playbook site.yml --tags verify
```

A second `ansible-playbook site.yml` must end with `changed=0`.

To deploy several servers in parallel, add a second host under the `cloud1`
group in the inventory. `forks = 10` means they are processed concurrently.

---

## 10. Problems hit while building this, and their fixes

These are useful because each one is a common DevOps trap.

| Symptom | Cause | Fix |
|---|---|---|
| `The 'community.general.yaml' callback plugin has been removed` | `stdout_callback = yaml` used the old plugin | use `stdout_callback = default` with `result_format = yaml` |
| `apt_repository has been deprecated` | ansible-core 2.22 moved to deb822 sources | switched to `deb822_repository` |
| `exec: line 11: core: not found` | `wordpress:cli` has an entrypoint that expects the binary name | commands must start with `wp` |
| `Host key verification failed` after recreating the instance | the server IP changed, and `host_key_checking = True` is on | remove the old key with `ssh-keygen -R <ip>` or accept the new one |
| `Please login as the user "ubuntu" rather than the user "root"` | AWS's forced-command entry in root's `authorized_keys` | replace it with the deployment key (see `common`) |
| WordPress returned `302` instead of `200` | WordPress was installed but not configured | the `wordpress` role runs `wp core install` |
| Second playbook run showed `changed=1` | apt cache refresh ran unconditionally | refresh only when the Docker repository changed |
| phpMyAdmin returned `502` after an IP change | nginx caches upstream container IPs at startup; phpMyAdmin was recreated with a new IP | the `stack` role restarts nginx whenever Compose recreates services |

---

## 11. Design decisions and trade-offs

| Decision | Reason | Trade-off |
|---|---|---|
| Ubuntu 24.04 accepted, playbook distro-agnostic | the instance was already 24.04; the subject says "22.04-like" | must re-test on 22.04 before defense |
| Official images, no Inception images | Cloud-1 forbids reusing Inception images | none; source ideas were reused instead |
| `mariadb:11.4`, `nginx:1.27-alpine`, etc. | pinned minor tags are reproducible | must update tags deliberately |
| nginx + php-fpm split | matches the "one process per container" rule and the Inception model | two containers to reason about |
| phpMyAdmin with Apache | its static assets work through a simple proxy | slightly larger image than an FPM variant |
| Path routing `/phpmyadmin/` | works with a bare IP, no DNS required | one more nginx prefix to get right |
| Self-signed TLS | TLS is required, but no domain was provided | browsers show a warning |
| Bind mounts | data is visible and survives everything | slightly more host setup (UID ownership) |
| Vault + generated password file | no secrets in Git, still non-interactive | `.vault_pass` must be kept safe |

---

## 12. Known limitations / next steps

1. **Second server test.** Parallel deployment is configured (`forks = 10`,
   group target) but was only exercised with one instance.
2. **Trusted certificate.** Self-signed today. Setting `cloud1_domain` and
   replacing the `tls` tasks with certbot gives a real certificate.
3. **No database backup role.** Data survives restarts, not deletion or
   corruption.
4. **Work is not committed yet.** The repository currently holds the changes as
   modified/untracked files.
5. **Ubuntu 22.04 verification.** The playbook should run unchanged, but it has
   not been tested there.

---

## 13. Quick glossary

- **Control node** — the machine running `ansible-playbook` (yours).
- **Managed node** — the server Ansible configures.
- **Play** — a mapping of hosts to roles/tasks inside a playbook.
- **Facts** — auto-discovered host data (`ansible_facts`).
- **Handler** — deferred action triggered by `notify`.
- **Template** — a `.j2` file rendered with variables into a config file.
- **Vault** — encrypted variable file.
- **UFW** — Uncomplicated Firewall, a front end for iptables.
- **Security group** — AWS's firewall, applied before traffic reaches the host.
- **FastCGI** — protocol nginx uses to hand PHP execution to PHP-FPM.
- **PHP-FPM** — the PHP process manager used by the WordPress container.
- **Healthcheck** — a command Docker runs repeatedly to decide if a container
  is ready, not just running.
- **Bind mount** — a host path mounted into a container.
- **Idempotent** — safe to run repeatedly; the second run changes nothing.
