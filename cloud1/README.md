# Cloud-1 — automated deployment

Ansible-driven deployment of a WordPress stack on an Ubuntu cloud instance.
The stack itself runs with Docker Compose; Ansible prepares the host and
renders the configuration.

For a full explanation of what was built and why (architecture, request flow,
idempotency, design decisions), read [`DEPLOYMENT.md`](DEPLOYMENT.md).

## What gets deployed

| Container | Image | Role |
|---|---|---|
| `cloud1-nginx` | `nginx:1.27-alpine` | TLS termination, static files, PHP routing |
| `cloud1-wordpress` | `wordpress:php8.3-fpm` | WordPress + PHP-FPM |
| `cloud1-mariadb` | `mariadb:11.4` | Database |
| `cloud1-phpmyadmin` | `phpmyadmin:5-apache` | Database UI |
| `cloud1-wpcli` | `wordpress:cli` | One-shot `wp` commands (Compose profile `tools`) |

Only nginx publishes ports, `80` and `443`. MariaDB, WordPress and phpMyAdmin
are reachable only on the internal `cloud1-backend` network.

URL routing:

- `/` → WordPress
- `/phpmyadmin/` → phpMyAdmin
- `http://` → `301` redirect to `https://`

TLS uses a self-signed certificate generated from the instance address. Set
`cloud1_domain` to a real domain to switch the certificate subject; for a
trusted certificate, replace the generation task with certbot.

## Roles

| Role | Purpose |
|---|---|
| `common` | Base packages, timezone, root SSH access, SSH hardening |
| `docker` | Docker Engine + Compose plugin from Docker's apt repository |
| `firewall` | UFW: default deny incoming, allow 22/80/443 |
| `tls` | Self-signed certificate, regenerated when the host changes |
| `stack` | Directories, `.env`, Compose file, nginx config, `docker compose up` |
| `wordpress` | Idempotent `wp core install`, site URL, permalinks, second user |
| `verify` | Smoke tests: HTTPS 200, phpMyAdmin 200, redirect, ports, services |

## Prerequisites

- Ansible on the control node. In this environment it lives in
  `~/.local/bin`, so run `export PATH="$HOME/.local/bin:$PATH"` first.
- SSH access to the instance and its private key.
- The security group must allow `22`, `80`, and `443`. UFW only protects the
  operating system; it cannot open ports blocked by AWS.
- An inventory at `inventory/hosts.yml`. Copy `inventory/hosts.example.yml`.
- A vault password in `cloud1/.vault_pass`.

## Usage

```bash
cd cloud1
export PATH="$HOME/.local/bin:$PATH"

ansible-galaxy collection install -r requirements.yml

ansible -m ping all              # connectivity only
ansible-playbook site.yml        # full deployment
```

Selective runs:

```bash
ansible-playbook site.yml --tags docker
ansible-playbook site.yml --tags stack,wordpress
ansible-playbook site.yml --tags verify
```

Check the result:

```bash
ansible-playbook site.yml --tags verify
ansible -m shell -a 'docker compose -f /opt/cloud1/docker-compose.yml ps' all
```

A second full run should report `changed=0`.

## Adding a second server

Add another host under the `cloud1` group in `inventory/hosts.yml`; the play
targets the whole group and `forks = 10` deploys them in parallel.

```yaml
cloud1:
  hosts:
    aws_server:
      ansible_host: 203.0.113.10
      ansible_user: ubuntu
      ansible_ssh_private_key_file: ~/.ssh/cloud1.pem
      ansible_become: true
    aws_server_2:
      ansible_host: 203.0.113.11
      ansible_user: ubuntu
      ansible_ssh_private_key_file: ~/.ssh/cloud1.pem
      ansible_become: true
```

## Secrets

Secrets live in `inventory/group_vars/cloud1/vault.yml`, encrypted with
Ansible Vault. The password is in `cloud1/.vault_pass` (gitignored).

```bash
ansible-vault edit inventory/group_vars/cloud1/vault.yml
ansible-vault view inventory/group_vars/cloud1/vault.yml
```

| Variable | Used by |
|---|---|
| `vault_mysql_root_password` | MariaDB root |
| `vault_mysql_password` | MariaDB application user |
| `vault_wp_admin_password` | WordPress admin |
| `vault_wp_user_password` | WordPress secondary user |

The rendered `.env` is written to `/opt/cloud1/.env` with mode `0600`.

## Files on the server

```text
/opt/cloud1/
├── .env                  # rendered secrets, 0600
├── docker-compose.yml
├── nginx/default.conf
├── certs/                # self-signed certificate
└── data/
    ├── mariadb/          # database files
    └── wordpress/        # WordPress files
```

Everything under `data/` survives container rebuilds, `docker compose down`,
and instance reboots. Containers use `restart: unless-stopped` and Docker is
enabled at boot.

## Troubleshooting

```bash
ansible-playbook site.yml --tags verify
ssh root@<ip> 'cd /opt/cloud1 && docker compose logs --tail=50 nginx'
ssh root@<ip> 'cd /opt/cloud1 && docker compose logs --tail=50 wordpress'
```

- `502 Bad Gateway`: PHP-FPM is not ready yet; wait or check WordPress logs.
- `phpMyAdmin 404`: the nginx `location ^~ /phpmyadmin/` block or
  `PMA_ABSOLUTE_URI` is wrong.
- Certificate warning: expected with a self-signed certificate.
