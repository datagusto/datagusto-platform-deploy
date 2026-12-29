# DataGusto Platform - deployment files

Docker Compose files to run the DataGusto Platform from the container images
that datagusto publishes to a private Amazon ECR registry. Use this
repository when you have been given pull access; nothing here needs the
source code. The registry host, the access role and the image versions are
sent to you separately. Keycloak, the sign-in service, runs as part of the
deployment.

By default the deployment runs the `latest` image tag, which datagusto moves
to each stable release, and `main` of this repository always matches it.
The tags of this repository match the image versions (`v0.1.14` ↔ image
`0.1.14`) for deployments that pin a version.

> **Upgrading from 0.1.8 or earlier:** 0.1.9 moves sign-in to Keycloak and
> needs new values in `.env` and the new files of this repository. Follow
> [Upgrading to 0.1.9](#upgrading-to-019-sign-in-moves-to-keycloak) before
> you run `docker compose pull`.

> **Upgrading from 0.1.13 or earlier:** from 0.1.14 an organization without a
> valid license is read-only. Read
> [Upgrading to 0.1.14](#upgrading-to-0114-a-license-is-required) before you
> run `docker compose pull`.

| File | Purpose |
|---|---|
| `docker-compose.yml` | The deployment: proxy, frontend, backend, migrations, PostgreSQL, Keycloak |
| `docker-compose.tls.yml` | Optional override: HTTPS with your own certificate |
| `docker-compose.external-db.yml` | Optional override: use an existing PostgreSQL server |
| `nginx/` | Proxy configuration used by the files above |
| `.env.example` | All settings, required ones first |
| `scripts/ecr-login.sh` | Logs Docker in to the registry |

## Requirements

- Linux server on x86_64 (amd64) with Docker Engine 24+ and Docker Compose
  v2.24+ (`docker compose version`). The images are built for `linux/amd64`
  only; on an ARM host (for example AWS Graviton or Apple silicon)
  `docker compose pull` fails with "no matching manifest for linux/arm64".
- AWS CLI v2 on the server (or on the machine that pulls the images).
- 2 CPU / 5 GB RAM minimum (Keycloak uses about 0.6 GB when idle), 20 GB disk
  for images and data.
- One hostname (or IP) that users will open in the browser, with port 80
  open on the server (443 as well when using HTTPS).
- Outbound HTTPS from the pulling machine to Amazon ECR (`*.amazonaws.com`).

## 1. Registry access

datagusto gives each partner an IAM role in its AWS account that can only
pull the images. You receive the role ARN and the registry host privately;
allow your own IAM users or roles to call `sts:AssumeRole` on the role, then
add a profile:

```ini
# ~/.aws/config
[profile datagusto]
role_arn = <role ARN you were given>
source_profile = <your own profile>
region = <region of the registry you were given>
```

Log Docker in (valid for 12 hours; reads the registry from `IMAGE_REGISTRY`
in `.env`, or pass `ECR_REGISTRY=<registry host>`):

```bash
scripts/ecr-login.sh datagusto
```

## 2. Install

```bash
git clone https://github.com/datagusto/datagusto-platform-deploy.git
cd datagusto-platform-deploy

cp .env.example .env
# Fill in: PUBLIC_BASE_URL, POSTGRES_PASSWORD, JWT_SECRET_KEY,
#          KC_CLIENT_SECRET, KC_BACKEND_ADMIN_CLIENT_SECRET,
#          KC_BOOTSTRAP_ADMIN_PASSWORD
# Generate JWT_SECRET_KEY with: openssl rand -hex 32
# Generate the Keycloak values with: openssl rand -hex 16 (a different value each)
# Set IMAGE_REGISTRY to the registry host you were given, with a trailing slash.
# DATAGUSTO_VERSION is "latest" by default.

docker compose pull
docker compose up -d
docker compose ps              # all services "running" / "healthy"
curl -fsS http://<host>/health
```

To see which version `latest` resolved to:

```bash
docker inspect --format '{{index .Config.Labels "org.opencontainers.image.version"}}' "$(docker compose ps -q backend)"
```

The first start takes a little longer (about 30 to 60 seconds): Keycloak
creates its tables and imports the sign-in configuration. `PUBLIC_BASE_URL`
must be the address users type in the browser before that first start,
because Keycloak stores it as the allowed sign-in address.

Open `http://<host>/` in a browser. Users sign in on Keycloak's page, served
under `/auth` on the same address.

### First account

Which way depends on `TENANCY_MODE`.

**Single-tenant install (`TENANCY_MODE=single`)**: the first-run setup creates
the one organization and its first administrator.

```bash
# .env: TENANCY_MODE=single
# .env: SETUP_CODE=<at least 16 characters>     # optional
docker compose up -d
docker compose logs backend | grep "setup code"  # only when SETUP_CODE is not set
# open http://<host>/setup, enter the setup code, the organization and the account
```

The setup screen is there until the setup is done, and `http://<host>/` leads
to it. Do it right after the start: whoever has the setup code can claim the
install.

**Multi-tenant install (the default)**: sign-up is disabled by default. To
create the first account:

```bash
# .env: ENABLE_REGISTRATION=true
docker compose up -d backend
# open http://<host>/sign-up and create the account
# .env: ENABLE_REGISTRATION=false
docker compose up -d backend
```

Further users are added by an organization owner or admin from the
organization settings page.

### License key

Open the organization's "License & usage" page and paste the license key
you received from datagusto. Activation works offline.

## 3. Connecting agents and plugins

Agents, SDKs and plugins talk to the backend through the same proxy as the
browser. Backend port 8000 is not published, so the base URL to configure in
a plugin is the deployment's public URL, with no port and no path:

| Setting in the plugin / SDK | Value | Example |
|---|---|---|
| Base URL (`DATAGUSTO_URL` in the SDK examples) | the `PUBLIC_BASE_URL` from `.env` | `http://datagusto.example.local`, or `https://datagusto.example.com` with TLS |
| API key | issued per agent in the UI: project → agent → "API keys" → "Create API key" | `agt_live_...` (shown once) |

The key is sent as `Authorization: Bearer agt_live_...`. Do not append
`/api/v1`; the client adds the paths. Do not use `localhost` from another
machine or container: use the address under which the proxy is reachable.

Check the connection from the machine that runs the agent:

```bash
BASE=http://datagusto.example.local      # = PUBLIC_BASE_URL
KEY=agt_live_...

curl -fsS "$BASE/health"                                   # {"status":"ok"}
curl -fsS -H "Authorization: Bearer $KEY" "$BASE/api/v1/public/safety/whoami"
# -> {"agent_id": "...", "name": "<agent name>", "project_id": "...", "organization_id": "..."}
```

Endpoints the integrations use, all under `$BASE`:

| Path | Purpose |
|---|---|
| `POST /api/v1/public/safety/tools/register` | register the agent's tool definitions |
| `POST /api/v1/public/safety/sessions/alignment` | start a session from the user's instruction |
| `POST /api/v1/public/safety/sessions/validate` | validate a tool call before (`on_start`) and after (`on_end`) it runs |
| `POST /api/v1/public/guardrails/evaluate` | stateless guardrail evaluation |
| `GET /api/v1/public/safety/whoami` | identity of the key's agent (setup preflight) |
| `/api/v1/traces/...` | trace and observation upload |

The API reference and integration guides in the product documentation
describe the request and response formats.

## 4. Replacing an existing deployment

If you already run the platform from an earlier compose file (for example
one that builds from source or loads images from a tar archive), switch to
these files instead of editing yours:

1. Back up the database:
   `docker compose exec postgres pg_dump -U datagusto datagusto | gzip > backup-$(date +%F).sql.gz`
2. Copy `docker-compose.yml`, the overrides you use, and `nginx/` from this
   repository over your deployment directory, replacing your files of the
   same names. Keep your existing `.env`. Plugins keep working as long as
   `PUBLIC_BASE_URL` stays the same (see section 3). Use the `docker compose` (v2)
   command; `docker-compose.external-db.yml` needs Compose v2.24 or later.
3. Add to `.env`:
   ```dotenv
   IMAGE_REGISTRY=<registry host you were given>/
   DATAGUSTO_VERSION=latest
   ```
   and compare the rest against `.env.example`; variable names are the same
   as in the tar-archive bundle. If the earlier deployment had no Keycloak
   (0.1.8 or earlier), also add the three `KC_*` values described in
   [Upgrading to 0.1.9](#upgrading-to-019-sign-in-moves-to-keycloak).
4. `scripts/ecr-login.sh datagusto && docker compose pull && docker compose up -d`.

The database volume (`postgres_data`) is reused as long as you start from
the same directory (Compose derives the project name from it), or set
`COMPOSE_PROJECT_NAME` in `.env` to your previous project name.

## 5. Upgrade

```bash
docker compose exec postgres pg_dump -U datagusto datagusto | gzip > backup-$(date +%F).sql.gz
git pull                    # compose files for the current release; keeps your .env
scripts/ecr-login.sh datagusto
docker compose pull         # fetches the new "latest"
docker compose up -d        # runs database migrations, then restarts services
```

`docker compose up -d` alone does not re-pull `latest`; run `pull` first.
Always `git pull` before `docker compose pull`: new images need the compose
files of the same release. If you start with override files (`-f ...`), pass
the same ones to `pull` and `up`.

`docker compose up -d` restarts the proxy by itself when it recreates the
backend, frontend or Keycloak. If you recreate one of them in another way and
the site answers 502, run `docker compose restart proxy`.

Roll back by setting `DATAGUSTO_VERSION` to the previous version (see the
label command in section 2 to find it), checking out that version's tag of
this repository, and, if the migration changed the schema, restoring the
database dump.

### Upgrading to 0.1.14: a license is required

From 0.1.14 every organization needs a valid license. An organization whose
license is missing, expired or over its Validation cap becomes read-only when
you upgrade: projects, agents and policies cannot be changed. Organization
settings, users and the license itself can still be changed, and tool calls
are still judged and recorded.

1. Before upgrading, open "License & usage" for each organization and check
   that a license is active, has not expired and is under its cap. If not, ask
   datagusto for a license key first.
2. A license that is already active stays as it is. A key you have not
   activated yet may have been signed with an earlier signing key, which 0.1.14
   does not accept; ask datagusto for a new one if activation fails.
3. `LICENSE_PUBLIC_KEY` is no longer read. Remove it from `.env`.
4. Back up the database, then upgrade as described above. The upgrade changes
   the schema; to go back to an earlier version, restore the dump.

New settings are listed in `.env.example`; the new features under "single
features" are off by default, except latent risks. If you use a vLLM model that
thinks by default (gemma4, for example), set `LLM_VLLM_SEND_THINKING_OFF=true`:
otherwise judging can take longer than the plugins wait, and harmless tool calls
are stopped.

### Upgrading to 0.1.9: sign-in moves to Keycloak

From 0.1.9 every user signs in through Keycloak, which runs as a new service
of the deployment under `/auth` on the same address. Users keep their email,
password and organizations. This upgrade needs more than the usual steps:

1. Back up the database (command above). The upgrade moves the passwords into
   Keycloak and changes the schema; the dump is the only way back.
2. `git pull` (or `git checkout v0.1.9` when pinning). The compose files and
   `nginx/` must be the new ones: with the old files the new images do not
   start, and without the new proxy configuration sign-in answers 404.
3. Add three values to `.env`, each a different value from
   `openssl rand -hex 16`:
   ```dotenv
   KC_CLIENT_SECRET=
   KC_BACKEND_ADMIN_CLIENT_SECRET=
   KC_BOOTSTRAP_ADMIN_PASSWORD=
   ```
   Do this before `docker compose pull`: Compose reads `.env` for every
   command and stops with a message naming the missing value.
   `JWT_REFRESH_SECRET_KEY`, `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` and
   `JWT_REFRESH_TOKEN_EXPIRE_DAYS` are no longer used and can be removed.
4. Check that `PUBLIC_BASE_URL` is the address users type in the browser.
   Keycloak stores it on its first start as the allowed sign-in address.
5. Check the server has 5 GB RAM, and, with an existing PostgreSQL server,
   that the database user may create schemas
   (`GRANT CREATE ON DATABASE <db> TO <user>`).
6. `scripts/ecr-login.sh datagusto && docker compose pull && docker compose up -d`
   (with the same `-f` overrides you normally use). The start takes about a
   minute longer: Keycloak starts, the existing accounts are moved into it,
   then the database migrations run and the backend starts.
7. Verify: `docker compose ps` shows `keycloak`, `backend` and `proxy` healthy;
   `docker compose logs backend-migrations` lists no failed user; an existing
   user can sign in with their old password.

If the upgrade stops, the output says why and no change was made to the
database: fix what it names and run `docker compose up -d` again.

| Symptom | Cause |
|---|---|
| Compose stops with `KC_CLIENT_SECRET is required` (or another `KC_` value) | Step 3 not done |
| `no matching manifest` / `not found` for `datagusto-keycloak` | Your registry login or mirror does not include the third image yet |
| `backend-migrations` fails with users "not in Keycloak" | The old compose files are still in use (step 2) |
| Sign-in answers 404 on `/auth/...` | The old `nginx/` configuration is still in use (step 2), then `docker compose restart proxy` |
| Sign-in redirects to the wrong host, or `Invalid parameter: redirect_uri` | `PUBLIC_BASE_URL` was wrong on Keycloak's first start (step 4); contact support |

To go back to 0.1.8, restore the database dump, check out `v0.1.8` and set
`DATAGUSTO_VERSION=0.1.8`. There is no other way back.

### Pinning a version

For change control, set `DATAGUSTO_VERSION=<version>` in `.env` and check
out the matching tag of this repository (`git checkout v<version>`).
Upgrading then means changing both to the new version before `pull`.
A version tag is never re-pushed, so a pinned deployment always runs the
same bits.

## Options

### HTTPS with your own certificate

```bash
mkdir certs && cp your.crt certs/server.crt && cp your.key certs/server.key
# .env: PUBLIC_BASE_URL=https://<host>
docker compose -f docker-compose.yml -f docker-compose.tls.yml up -d
```

Port 80 redirects to HTTPS. Without this override the platform runs on
plain HTTP and session cookies are not marked `Secure`; use HTTPS whenever
the network is shared with other systems.

Keycloak follows the same choice. On plain HTTP it accepts sign-in from any
address, like the app itself. With the HTTPS override it requires HTTPS for
clients that are not on a private network (10.x, 172.16-31.x, 192.168.x,
localhost). The setting is applied on every start, so switching an existing
install to HTTPS needs nothing more than starting with the override.

### Existing PostgreSQL server

Create a database and a user that may create tables, schemas and the `pg_trgm`
extension (Keycloak keeps its tables in a `keycloak` schema of the same
database), set `POSTGRES_HOST/PORT/DB/USER/PASSWORD` in `.env`, then:

```bash
docker compose -f docker-compose.yml -f docker-compose.external-db.yml up -d
```

### Mirroring the images into your own registry

```bash
SRC=<registry host you were given>
for i in datagusto-backend datagusto-frontend datagusto-keycloak; do
  docker pull $SRC/$i:<version>
  docker tag  $SRC/$i:<version> registry.example.local/datagusto/$i:<version>
  docker push registry.example.local/datagusto/$i:<version>
done
# .env: IMAGE_REGISTRY=registry.example.local/datagusto/
```

### Outbound proxy and private CA

Only optional integrations (LLM provider, Slack, e-mail, Azure DevOps,
GitHub) make outbound connections. If they must go through a proxy or trust
an internal CA, set `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` and put the
CA bundle at `./ca/ca.pem` with `SSL_CERT_FILE=/etc/datagusto/ca/ca.pem`.
That file replaces the system trust store, so it must contain the public
CAs as well as your own.

## Operate

```bash
docker compose logs --since 1h backend proxy keycloak
```

Logs rotate automatically (50 MB x 5 files per service). The bundled
database lives in the `postgres_data` volume; dump it with `pg_dump` as
shown above on a schedule, and keep a copy of `.env`. When contacting
support, include the output of `docker compose ps`, the image version, and
the relevant logs.

### Keycloak

Keycloak is served by the proxy under `/auth` on the same address as the
platform, so no extra port, hostname or certificate is needed. Its tables are
in the `keycloak` schema of the platform database, so the database dump covers
it.

- **Admin console:** not served to the network. The proxy answers 404 for
  `/auth/admin` and `/auth/realms/master`, so nobody can try to sign in as the
  Keycloak administrator from outside. Operators use `kcadm` inside the
  container. For example, to give a user a new temporary password (they must
  change it at the next sign-in), for instance an owner who is locked out:

  ```bash
  docker compose exec keycloak bash -c '
    K=/opt/keycloak/bin/kcadm.sh
    $K config credentials --server http://localhost:8080/auth --realm master \
      --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD"
    $K set-password -r datagusto --username user@example.com \
      --new-password "<at least 8 characters>" --temporary'
  ```

  The administrator password is `KC_BOOTSTRAP_ADMIN_PASSWORD`, read on the
  first start only. If you change that password in Keycloak later, set
  `UPGRADE_ADMIN_USER` and `UPGRADE_ADMIN_PASSWORD` in `.env` to the new
  account: the `keycloak-realm-sync` service signs in with it on every start,
  and the deployment does not start when it cannot.
- **Secrets:** `KC_CLIENT_SECRET` and `KC_BACKEND_ADMIN_CLIENT_SECRET` are
  stored in Keycloak on the first start. After changing them in `.env`, run
  `docker compose up -d`; the realm sync applies the new values.
- **Sign-in rules** (set on the first start): passwords need at least 8
  characters, 10 wrong passwords lock the account for a growing time up to 15
  minutes, and sessions last 7 days. Email verification is off.
- **Forgot password:** off until you give Keycloak a mail server; if you do not
  want it, there is nothing to add to `.env`. To turn it on, set
  `KC_SMTP_HOST` and `KC_SMTP_FROM` (and, as needed, the other `KC_SMTP_*`
  values in `.env.example`), then run `docker compose up -d`. The sign-in page
  then shows "Forgot Password?". Test it by requesting a reset for your own
  account; the mailed link lasts 5 minutes.
  Known limitation: reset requests are not rate limited, so every request sends
  an e-mail. Later Keycloak versions add a cooldown per user; it applies once a
  release of this bundle ships such a version.
- **Single sign-on** through your own identity provider is not part of this
  release.

## Network and request routing

Only the proxy publishes a port. Every other service is reachable solely on
the internal Compose network `datagusto`.

```
browser ──HTTP :80 (or :443 with TLS)──▶ proxy (nginx)
                                          ├─ /            ──▶ frontend:3000  (Next.js)
                                          ├─ /bff/        ──▶ frontend:3000  (sign-in and API proxy)
                                          ├─ /api/        ──▶ backend:8000   (FastAPI)
                                          ├─ /auth/       ──▶ keycloak:8080  (sign-in pages)
                                          └─ /health      ──▶ backend:8000
                             backend, keycloak ──▶ postgres:5432 (internal only)
                             backend, frontend ──▶ keycloak:8080 (internal only)
agent / SDK ──HTTP :80 /api/v1/public/…──▶ proxy ──▶ backend:8000
```

| Service | Image | Listens on | Published to host | Called by |
|---|---|---|---|---|
| `proxy` | `nginx:1.30.7-alpine` | 80 (443 with `docker-compose.tls.yml`) | `HTTP_PORT` (default 80), `HTTPS_PORT` (default 443) | browsers, agents |
| `frontend` | `datagusto-frontend` | 3000 | no | proxy |
| `backend` | `datagusto-backend` | 8000 | no | proxy, `backend-migrations` shares its image |
| `backend-migrations` | `datagusto-backend` | - | no | moves existing users into Keycloak and runs the database migrations once at start, then exits |
| `keycloak` | `datagusto-keycloak` | 8080 | no | proxy (`/auth/`), backend, frontend |
| `keycloak-realm-sync` | `datagusto-keycloak` | - | no | brings Keycloak's sign-in configuration up to date once at start, then exits |
| `keycloak-db-init` | `postgres:15-alpine` | - | no | creates the `keycloak` schema once at start, then exits |
| `postgres` | `postgres:15-alpine` | 5432 | no | backend, Keycloak (omitted with `docker-compose.external-db.yml`) |

Routing rules live in `nginx/default.conf` (HTTP) and `nginx/tls.conf`
(HTTPS, with an HTTP → HTTPS redirect that keeps `/health` on port 80 for
load-balancer checks). The browser and the public API use the same origin,
so `PUBLIC_BASE_URL` is the only URL to configure; the backend derives its
allowed CORS origin and the links in notifications from it. Requests to
`/api/` are proxied with long timeouts (LLM-backed calls can run for
minutes) and a 50 MB body limit for trace, document and log uploads.

Start order: `postgres` (healthy) → `keycloak-db-init` (completes) →
`keycloak` (healthy) → `keycloak-realm-sync` (completes) →
`backend-migrations` (completes) → `backend` (healthy) → `proxy`. `frontend`
starts independently. Health
endpoints: `GET /health` on the proxy (answered by the backend) and the
containers' own health checks shown by `docker compose ps`.

## Network footprint

| Direction | Target | Required |
|---|---|---|
| Inbound | port 80 (443 with TLS) on the proxy, which also serves Keycloak under `/auth` | yes |
| Outbound | the ECR registry host (`*.amazonaws.com`) | only while pulling images |
| Outbound | LLM provider endpoint | only for LLM features |
| Outbound | Slack, SMTP server | only for notifications |
| Outbound | Azure DevOps, GitHub | only for ticket integrations |

Keycloak needs no outbound connection. No other outbound connections are made.

## License

The files in this repository are MIT licensed (see `LICENSE`). The container
images are proprietary and available only under a separate agreement with
datagusto.
