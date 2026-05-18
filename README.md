# Homelab Docker Deployments

A lightweight, Compose-first framework for managing Docker deployments on a homelab server.

The goal of this repository is to keep Docker services boring, explicit, recoverable, and easy to operate from the CLI. It deliberately avoids turning the homelab into a full orchestration platform unless that complexity becomes necessary.

## Principles

This repo treats `docker-compose.yml` files as the source of truth.

The framework should make Compose more disciplined, not hide it.

Core principles:

1. **Compose-first** — each service is defined using standard Docker Compose.
2. **Git-first** — deployment configuration is versioned and reviewable.
3. **CLI-friendly** — day-to-day operations happen through simple commands.
4. **Recoverable** — every important service should have documented backup and restore paths.
5. **Low magic** — avoid tools that obscure where configuration lives.
6. **No blind global updates** — updates should be intentional, preferably after backup.
7. **No anonymous important state** — persistent data should live in predictable bind mounts.

## Repository Layout

```text
homelab/
  README.md
  justfile

  stacks/
    traefik/
      compose.yml
      .env.example
      README.md

    paperless/
      compose.yml
      .env.example
      README.md

    gitea/
      compose.yml
      .env.example
      README.md

  scripts/
    backup-stack
    restore-stack
    check-stack

  secrets/
    paperless.env.age
    gitea.env.age

  docs/
    disaster-recovery.md
    network-map.md
    ports.md
```

## Filesystem Layout on the Server

Recommended server layout:

```text
/opt/homelab/
  repo/       # Git checkout of this repository
  data/       # bind-mounted application data
  secrets/    # decrypted runtime secrets, if needed
  backups/    # local backup target
```

Application data should be mounted under:

```text
/opt/homelab/data/<stack-name>/
```

Example:

```text
/opt/homelab/data/paperless/
  data/
  media/
  consume/
```

## Stack Convention

Each deployable application lives in its own directory under `stacks/`.

Example:

```text
stacks/paperless/
  compose.yml
  .env.example
  README.md
```

Each stack should include:

- `compose.yml` — the Docker Compose definition
- `.env.example` — documented environment variables without secrets
- `README.md` — operational notes, URLs, backup/restore instructions, and upgrade caveats

## Example Compose File

```yaml
name: paperless

services:
  app:
    image: ghcr.io/paperless-ngx/paperless-ngx:latest
    env_file: .env
    volumes:
      - /opt/homelab/data/paperless/data:/usr/src/paperless/data
      - /opt/homelab/data/paperless/media:/usr/src/paperless/media
    networks:
      - proxy
      - internal
    restart: unless-stopped
    labels:
      - traefik.enable=true
      - traefik.http.routers.paperless.rule=Host(`paperless.example.local`)

networks:
  proxy:
    external: true
  internal:
```

## Command Interface

This repository uses a `justfile` as a small CLI control plane around Docker Compose.

Example commands:

```bash
just up paperless
just down paperless
just logs paperless
just ps paperless
just pull paperless
just update paperless
just backup paperless
```

## Example `justfile`

```make
set shell := ["bash", "-cu"]

stack_dir := "stacks"

up stack:
    docker compose -f {{stack_dir}}/{{stack}}/compose.yml up -d

down stack:
    docker compose -f {{stack_dir}}/{{stack}}/compose.yml down

pull stack:
    docker compose -f {{stack_dir}}/{{stack}}/compose.yml pull

restart stack:
    docker compose -f {{stack_dir}}/{{stack}}/compose.yml up -d --force-recreate

logs stack:
    docker compose -f {{stack_dir}}/{{stack}}/compose.yml logs -f --tail=200

ps stack:
    docker compose -f {{stack_dir}}/{{stack}}/compose.yml ps

config stack:
    docker compose -f {{stack_dir}}/{{stack}}/compose.yml config

update stack:
    just backup {{stack}}
    just pull {{stack}}
    just up {{stack}}
    just ps {{stack}}

backup stack:
    ./scripts/backup-stack {{stack}}

restore stack:
    ./scripts/restore-stack {{stack}}

check:
    docker ps
    docker network ls
    docker volume ls
```

## Operating Model

### Start a stack

```bash
just up paperless
```

### Stop a stack

```bash
just down paperless
```

### View logs

```bash
just logs paperless
```

### Pull latest images

```bash
just pull paperless
```

### Update a stack

```bash
just update paperless
```

The update flow should be:

1. Backup the stack.
2. Pull new images.
3. Recreate containers.
4. Check service health.
5. Review logs if needed.

## Reverse Proxy

A shared reverse proxy such as Traefik or Caddy should handle HTTP routing and TLS.

Stacks that need HTTP exposure should join the shared external `proxy` network.

Example:

```yaml
networks:
  proxy:
    external: true
  internal:
```

Create the proxy network once:

```bash
docker network create proxy
```

Application-specific routing labels should live with the application’s Compose file.

## Secrets

Do not commit real secrets.

Recommended options:

- `.env.example` committed to Git
- real `.env` files ignored by Git
- encrypted secrets using SOPS/age
- decrypted runtime secrets stored outside the repo, for example under `/opt/homelab/secrets`

Example `.gitignore`:

```gitignore
.env
*.env
!*.env.example
/secrets/*.env
```

## Backups

Backups are part of the deployment framework, not an afterthought.

Recommended tools:

- Restic
- Borg
- rsync for simple local copies
- database-native dumps where appropriate

Every stack with persistent state should document:

- where its data lives
- whether it uses a database
- how to create a backup
- how to restore from backup
- whether the service must be stopped before backup

Important state should use bind mounts under `/opt/homelab/data/<stack>`.

Avoid anonymous Docker volumes for data that matters.

## Updates

Avoid blind automatic updates for stateful services.

Recommended approach:

- use Diun or similar for update notifications
- review release notes for important services
- run `just update <stack>` manually
- ensure backup happens before upgrade

Watchtower-style automatic updates may be acceptable for low-risk stateless services, but should not be the default for databases or critical applications.

## Healthchecks

Stacks should define healthchecks where practical.

Example:

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
  interval: 30s
  timeout: 5s
  retries: 5
```

Healthchecks make update verification and operational debugging much easier.

## Optional GUI

A GUI is not the source of truth.

If a lightweight dashboard is desired, Dockge is a good fit because it works directly with Docker Compose files. It can be used as a convenience layer while this Git repository remains canonical.

Avoid managing services primarily through click-based configuration that cannot be easily reviewed, diffed, or restored.

## Out of Scope

This repository is intentionally not:

- a Kubernetes cluster
- a full PaaS
- a replacement for Docker Compose
- a GUI-first homelab manager
- a complex multi-node orchestration system

If the homelab grows to multiple servers or needs deployment workflows, tools such as Komodo may become relevant later. For a single server, this framework should remain simple.

## Stack Checklist

Before adding a new stack, check:

- [ ] Stack has its own directory under `stacks/`
- [ ] Compose file is committed
- [ ] `.env.example` is committed
- [ ] real secrets are not committed
- [ ] persistent data uses bind mounts
- [ ] important data lives under `/opt/homelab/data/<stack>`
- [ ] reverse proxy configuration is explicit
- [ ] exposed ports are documented
- [ ] backup procedure is documented
- [ ] restore procedure is documented
- [ ] update caveats are documented
- [ ] healthcheck exists where practical

## Design Philosophy

The point of this repo is not to make Docker clever.

The point is to make a homelab understandable six months later.

A good deployment should answer:

- What is running?
- Where is its configuration?
- Where is its data?
- How do I restart it?
- How do I update it?
- How do I back it up?
- How do I restore it on a new machine?

If those questions are easy to answer, the framework is doing its job.
