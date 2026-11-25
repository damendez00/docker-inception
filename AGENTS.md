# AGENTS.md

42 "Inception" project: three Docker services (NGINX TLS terminator, WordPress + PHP-FPM, MariaDB) wired by `srcs/docker-compose.yml`. Only port 443 is published; MariaDB/WordPress are reachable only on the internal network.

## Commands

Run everything from the repo root through the `Makefile` (it hardcodes `-f srcs/docker-compose.yml`).

- `make` / `make up` — build and start all services
- `make down` — stop containers, keep volumes/data
- `make nginx` / `make mariadb` / `make wordpress` — rebuild one service
- `make logs` (or `nginx-logs`, `mariadb-logs`, `wordpress-logs`)
- `make nginx-bash`, `make wordpress-bash`, `make mariadb-bash` — shell into a container
- `make re` — `clean` then `up`

There is no test, lint, or typecheck target. Verify by building and hitting the site: `curl -k -s -o /dev/null -w '%{http_code}\n' https://127.0.0.1` should print `200`.

**`make clean` is destructive to the whole machine**: besides `down -v`, it runs `docker system prune -af`, deleting every stopped container and unused image/network on the host, not just this project. Use `make down` unless a full reset is intended.

## Environment

- `srcs/.env` is required and gitignored; Compose auto-loads it because it sits next to the compose file. A fresh clone cannot `make up` until it exists.
- On the `main` branch, `srcs/.env.encrypted` is tracked and `make decrypt-env PASSWORD=<pass>` restores `srcs/.env`. The current `cloud1` branch does not track it.
- Required keys: `DOMAIN_NAME`, `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `WP_TITLE`, `WP_ADMIN_*`, `WP_USER*`.
- Volumes are bind mounts to `$HOME/data/mariadb` and `$HOME/data/wordpress` (Docker creates them if missing). Persisted data lives on the host, not in the images.

## Gotchas

- `make mariadb-show-tables` / `mariadb-show-databases` expand `$(MYSQL_USER)`, `$(MYSQL_PASSWORD)`, `$(MYSQL_DATABASE)` from the **shell environment**, not `srcs/.env`; they run with empty args unless you export those vars first. Use `make mariadb-bash` instead.
- The domain is hardcoded: `server_name vaguilar.42.fr` in `srcs/requirements/nginx/conf/nginx.conf`, and the self-signed cert CN is `localhost` in the nginx Dockerfile. Changing `DOMAIN_NAME` in `.env` does **not** change NGINX — it only feeds WordPress's `WP_SITE_URL`. Edit the conf/Dockerfile and rebuild nginx.
- WordPress code and its installed state live in `$HOME/data/wordpress`, which is mounted over `/var/www/html` in both nginx and wordpress. Rebuilding the wordpress image does not reinstall/refresh WordPress; `make clean` wipes it. The init script is idempotent (`wp core is-installed` guard).
- Changing `MYSQL_*` credentials after first boot does not take effect: `script.sh` uses `CREATE USER IF NOT EXISTS` and `mysqladmin ... password` on an already-initialized datadir. Reset the `mariadb_data` volume (`make clean`, or remove `$HOME/data/mariadb`) to apply new credentials.
- `srcs/requirements/mariadb/tools/init.sql` is copied into the image but never executed; the real initialization SQL is inline in `script.sh`. Edit `script.sh`.
- Do not publish ports for `mariadb` or `wordpress`; the compose file intentionally leaves them internal (there is a comment about this).
- Image builds download WordPress `latest.zip` and WP-CLI from the internet, so rebuilds are not reproducible.
- `README.md` is partially stale: it references a root `docker-compose.yml` and an `nginx_data_certs` volume that do not exist. Trust the `Makefile` and `srcs/docker-compose.yml`.

## Layout

- `srcs/docker-compose.yml` — service/network/volume definitions
- `srcs/requirements/<service>/` — one directory per service: `Dockerfile`, `conf/` (nginx/php-fpm/wp-config), `tools/` (init scripts)
- NGINX serves `/var/www/html/wordpress` and FastCGI-proxies `*.php` to `wordpress:9000`
- `docs/inceptionSubject.pdf` and `docs/cloud1Subject.pdf` are the project specs

# Cloud-1 (`cloud1/`)

Separate Ansible + Docker Compose project. Does not touch `srcs/`; the Inception
stack is reference material only. `cloud1/DEPLOYMENT.md` explains the design,
request flow, and design decisions in detail.

## Commands

Run from `cloud1/` with Ansible on PATH (`export PATH="$HOME/.local/bin:$PATH"`).

- `ansible-playbook site.yml` — full deployment (idempotent)
- `ansible-playbook site.yml --tags <role>` — one role: `common`, `docker`,
  `firewall`, `tls`, `stack`, `wordpress`, `verify`
- `ansible -m ping all` — connectivity check only
- `ansible-playbook site.yml --tags verify` — smoke tests

## Environment

- Inventory: `cloud1/inventory/hosts.yml` (gitignored; template is
  `hosts.example.yml`). Secrets: `inventory/group_vars/cloud1/vault.yml`,
  encrypted; password in `cloud1/.vault_pass` (gitignored).
- `cloud1/ansible.cfg` sets inventory, roles path, `vault_password_file`, and
  `forks = 10`.
- Server layout: `/opt/cloud1/{docker-compose.yml,.env,nginx,certs,data}`.
- Containers: nginx (80/443), wordpress php8.3-fpm, mariadb 11.4, phpmyadmin
  5-apache; wp-cli as a one-shot Compose service under profile `tools`.
- Routing: `/` → WordPress, `/phpmyadmin/` → phpMyAdmin via `proxy_pass`
  prefix stripping + `PMA_ABSOLUTE_URI`; HTTP redirects to HTTPS.
- TLS is self-signed from the instance IP; `cloud1_domain` switches the subject.

## Gotchas

- `wordpress:cli` uses `docker-entrypoint.sh`, so commands must start with
  `wp` (`docker compose run --rm -T wpcli wp core is-installed`).
- Do not run `make clean` from the Inception root: it prunes the whole Docker
  host.
- nginx resolves container names only at startup. When a service is recreated
  (for example phpMyAdmin after an IP change), nginx keeps the old container IP
  and returns `502` until it restarts; the `stack` role restarts nginx when
  Compose reports a change.
- UFW does not open AWS security-group ports; 22/80/443 must be allowed there.
- Changing the instance IP invalidates the TLS certificate; the `tls` role
  regenerates it when `certs/.host` differs.
- Do not publish MariaDB or phpMyAdmin ports; `verify` asserts only 80/443 are
  published.
- `cloud1/inventory/hosts.yml` was untracked with `git rm --cached`; never
  re-commit it.

