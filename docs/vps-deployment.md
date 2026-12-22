# SchoolCRM on the owezzy-nation k3s node

SchoolCRM runs on a single-node k3s cluster on the `owezzy-nation` VPS.
It moved there on 23 December 2026, after the `owezzy-db`
VPS was cancelled; the database was restored from the 14 November 2026 nightly
backup, so anything written after 14 November 16:48 UTC was lost.
The manifests are the Kustomize overlay in `zarf/k8s/vps`, built on `zarf/k8s/base`.

## Host and isolation

The VPS has 6 vCPU, 11 GB RAM and a 193 GB disk. It is shared with GG-Garage,
whose Helm charts (in the `gg-garage` repository) own the cluster setup:

- **The shared PostgreSQL server is the `postgres` StatefulSet in the
  `postgres` namespace** (`zarf/helm/postgres` in `gg-garage`). It holds the
  `garage`, `garagerag` and `schoolcrm` databases. Never recreate it or its
  volume as part of a SchoolCRM release.
- **The portfolio's Neo4j runs in Docker** (`/opt/neo4j`), outside the cluster.
- **ufw** allows SSH only. The Kubernetes API (6443) is reached through an SSH
  tunnel (see below); nothing else is reachable from outside.
- **Namespace `schoolcrm`** enforces the `restricted` pod-security level. Every
  container runs as a non-root user with a read-only root filesystem, no
  privilege escalation and all capabilities dropped. A ResourceQuota (1 CPU and
  1 Gi requests; 5 CPU and 3 Gi limits, enough for the services plus a
  release's migration Jobs running together) keeps SchoolCRM inside its share. A NetworkPolicy
  admits traffic only from pods in the same namespace.
- **Nothing binds a host port.** Public traffic arrives through the outbound-only
  `cloudflared` connector in the namespace (tunnel `schoolcrm-owezzy-db`).

## Database access

The `schoolcrm` database and login role on the shared server have no superuser,
role-creation, database-creation or replication rights. The role's password is
`SCHOOLCRM_DB_PASSWORD` in the `postgres-passwords` Secret (namespace
`postgres`); pgvector is installed by the chart.

Pods reach PostgreSQL through the `postgres` ExternalName Service, which points
at `postgres.postgres.svc.cluster.local`. The server's NetworkPolicy admits the
`schoolcrm` namespace on port 5432, and its `pg_hba` allows:

```text
hostssl schoolcrm schoolcrm 10.42.0.0/16 scram-sha-256
```

Services set `*_DB_HOST=postgres:5432`, `*_DB_NAME=schoolcrm`,
`*_DB_USER=schoolcrm`, `*_DB_DISABLE_TLS=false` and at most 10 open connections.
The base manifests' `*_DB_HOST_PORT` names are not read by the services; the
overlay removes them.

## Access from a workstation

The `owezzy-k3s` context in `~/.kube/config` talks to the API through an SSH
tunnel on `127.0.0.1:16443`:

```sh
ssh -f -N -L 16443:127.0.0.1:6443 owezzy-nation
kubectl --context owezzy-k3s get pods -n schoolcrm
```

## Secrets

Create the Kubernetes Secrets **on the VPS** so values never leave it or reach a
terminal, log or the repository. On owezzy-nation they were generated there:

- `api-env`, `auth-env` and `rag-env` take the database password from the
  `postgres-passwords` Secret.
- Auth has a new signing key (`openssl genrsa 2048`, saved as `<kid>.pem`) and
  issuer `https://schoolcrm.owenadirah.com`. The Railway-era keys were lost
  with owezzy-db, so tokens issued before the move are no longer valid; users
  sign in again with their existing passwords.
- `cloudflared-token` is the token of the existing `schoolcrm-owezzy-db`
  tunnel (`cloudflared tunnel token schoolcrm-owezzy-db`, piped to the VPS).
- The RAG provider keys are typed by the owner at hidden prompts:
  `ssh -t owezzy-nation /root/schoolcrm-provider-keys.sh`.

| Secret | Keys | Used by |
|---|---|---|
| `api-env` | `SCHOOLCRM_DB_PASSWORD` | API, `schoolcrm-migrate` |
| `auth-env` | `AUTH_DB_PASSWORD`, `AUTH_AUTH_ACTIVE_KID`, `AUTH_AUTH_ISSUER` | auth |
| `auth-keys` | signing key `.pem` files (mounted read-only at `/run/schoolcrm-keys`) | auth |
| `rag-env` | `RAG_CURRICULUM_DATABASE_URL`, `RAG_CLOUDFLARE_ACCOUNT_ID`, `RAG_CLOUDFLARE_API_TOKEN`, `RAG_DEEPSEEK_API_KEY` | RAG and its migrations |
| `web-admin-env` (optional) | `google_maps_api_key` (browser-visible; restrict by referrer) | web-admin |
| `cloudflared-token` | `token` from the Cloudflare tunnel | cloudflared |

Do not use the repository's development keys. Rotate a Secret with
`kubectl create secret ... --dry-run=client -o yaml | kubectl apply -f -` on the
VPS, then `kubectl rollout restart` the consumer.

## Release

Releases deploy themselves; nothing outside the cluster can reach it.

```text
release/x.y.z branch   npm version x.y.z      package.json + zarf/k8s/vps/release newTag, one commit
                       npm run changelog
main + tag vx.y.z ──▶ .github/workflows/release.yml
                       tests, then ghcr.io/owezzy-tech/schoolcrm-{schoolcrm,auth,rag,web-admin}:vx.y.z
Flux (in k3s)    ◀── polls the public repo every 5 min for the newest v* tag ≥ 0.2.0
                       schoolcrm-migrations: zarf/k8s/vps/jobs, waits for the three Jobs
                       schoolcrm-apps:       zarf/k8s/vps/apps, waits for the rollouts
```

- `npm version` runs `scripts/release/set-image-tag.mjs` through the `version`
  lifecycle, so the tag and the manifests cannot drift; the workflow and the
  contract test both fail if they do.
- Flux may see the tag before the images finish pushing. The pods retry the
  pull; the migrations Kustomization allows 20 minutes.
- The Jobs run `./admin migrate` and the RAG migrations only; nothing on this
  host runs `seed` or `migrate-seed`. Flux replaces them (`force`) when the
  release changes, so each release migrates exactly once.
- Flux applies as `flux-deployer`, bound to the `admin` role in `schoolcrm`
  only. It reverts manual edits to the objects it manages; Secrets created on
  the VPS are not in Git and are left alone.
- `make vps-status` shows the Flux objects and pods; `make vps-reconcile`
  checks for a new tag immediately.

One-off admin steps, outside Flux: `make vps-platform` (Namespace, quota,
StorageClass, `postgres` ExternalName) and `make vps-flux` (installs Flux
v2.10.0 with only the source and kustomize controllers, about 130 Mi; re-run to
upgrade). The first release's GHCR packages start private: set each of the four
`schoolcrm-*` packages to public once, under the organisation's Packages
settings, so k3s can pull without a credential.

## First deployment: data restore order

1. **Final backup.** The verified dump is
   `/opt/schoolcrm/backups/source-rehearsal-20261030.dump`
   (sha256 `e956756d…`), with an encrypted off-site copy in R2
   (`schoolcrm-backups`, see `schoolCRM-5ho.9`).
2. **Restore into the empty `schoolcrm` database** before any SchoolCRM pod
   writes. Restore as the PostgreSQL administrator with objects owned by the
   application role, and exclude the extension entries (the administrator owns
   pgvector):

   ```sh
   cd /opt/schoolcrm/backups
   docker exec -i postgres sh -c 'umask 077; cat > /tmp/source.dump' < source-rehearsal-20261030.dump
   docker exec postgres sh -c "pg_restore -l /tmp/source.dump | grep -vE ' EXTENSION | COMMENT - EXTENSION ' > /tmp/restore.list; chown postgres /tmp/source.dump /tmp/restore.list"
   docker exec -u postgres postgres pg_restore -d schoolcrm --no-owner --role=schoolcrm \
     --no-privileges --exit-on-error -L /tmp/restore.list /tmp/source.dump
   docker exec postgres rm -f /tmp/restore.list /tmp/source.dump
   ```

   Never use `--clean` against the shared server. Compare table counts with the
   receipt `final-source-decision-20261111.receipt.json`, check table ownership,
   constraints and a vector query.
3. **Create the Secrets**, then `make vps-platform vps-flux` and cut a release
   (see Release).
4. **Verify inside the cluster** before public traffic: readiness of every
   service, existing-user login through `/v1/auth`, school-scoped permissions
   and denied requests (JSON:API errors), published lesson history, and RAG
   streaming.
5. **Ingress.** Create the Cloudflare tunnel, store its token as
   `cloudflared-token`, point `schoolcrm.owenadirah.com` at
   `http://web-admin-service.schoolcrm.svc.cluster.local:80`, then
   `make vps-tunnel`. web-admin's Caddy routes `/v1/auth/*` to auth,
   `/v1/rag/*` to RAG and other `/v1/*` paths to the API.
6. Check memory and latency under representative use, and record the release
   SHA, image tags and cutover time in Beads.

## Backups

A nightly CronJob copies SchoolCRM off the node to the R2 bucket
`schoolcrm-backups`. Backups are encrypted in the cluster before upload and can
be decrypted only with the "SchoolCRM Backups" private key, which is held by
the owner (password manager) and never on the node. The shared server's own
`postgres-backup` CronJob (gg-garage `zarf/helm/postgres`) also dumps the
`schoolcrm` database, unencrypted, to `gg-garage-backups` for 14 days; it does
not cover the RAG files.

| What | Where in R2 | Kept |
|---|---|---|
| `schoolcrm` database (`pg_dump --format=custom`) | `database/daily/<UTC time>/schoolcrm.dump.gpg` | 35 days (bucket lifecycle rule) |
| RAG files volume (`rag-files` PVC, tar.gz) | `database/daily/<UTC time>/rag-files.tar.gz.gpg` | 35 days |
| SHA-256 of both encrypted files | `database/daily/<UTC time>/SHA256SUMS` | 35 days |
| Final Railway dump, 30 October 2026 | `database/2026-10-30/` | permanently |

`schoolcrm-backup` (`zarf/k8s/vps/backup`, applied by Flux with the services)
runs at 03:45 UTC, 30 minutes after `postgres-backup`. Its `dump` step connects
to the shared server over TLS as the `schoolcrm` role, dumps the database,
checks the dump reads back (`pg_restore --list`), archives the `rag-files`
volume (mounted read-only) and encrypts both to the public key. Its `upload`
step sees only the encrypted files: it uploads them with rclone and checks each
object's size in R2.

Everything it needs from outside git is in the Secret `schoolcrm-backup`: an R2
API token with Object Read & Write on `schoolcrm-backups` only, and the public
key. Until it exists, each night's Job fails with a message naming the missing
value. Put the token in a local file with mode 0600 (`R2_ACCESS_KEY_ID`,
`R2_SECRET_ACCESS_KEY`, `R2_ENDPOINT=https://<account id>.r2.cloudflarestorage.com`,
`R2_BUCKET=schoolcrm-backups`, one per line). On the machine with the key,
export the public key, create the Secret, then delete both files:

```sh
gpg --export --armor 652B9E603ACD86BBB95787E7951DA669B31CB5A4 >public-key.asc
kubectl -n schoolcrm create secret generic schoolcrm-backup \
  --from-env-file=r2.env --from-file=public-key.asc
rm r2.env public-key.asc
```

Run one now and check it; a successful run ends with
`uploaded schoolcrm.dump.gpg and rag-files.tar.gz.gpg to …`:

```sh
kubectl -n schoolcrm create job backup-now --from=cronjob/schoolcrm-backup
kubectl -n schoolcrm logs job/backup-now --all-containers
kubectl -n schoolcrm delete job backup-now
```

**Restore check (monthly, and before trusting a backup).** On the machine that
holds the private key, download one night's three objects from the R2
dashboard into a folder, then run `scripts/backup/restore-check.sh <folder>`.
It verifies the checksums, decrypts (asks for the passphrase), restores into a
throwaway `pgvector/pgvector:0.8.1-pg18` container and prints every table's
row count. Compare with production:

```sh
kubectl -n postgres exec postgres-0 -c postgres -- psql -U postgres -d schoolcrm -At -F ' ' -c "
  select format('%s.%s %s', schemaname, relname,
         (xpath('/row/c/text()', query_to_xml(format('select count(*) as c from %I.%I', schemaname, relname), false, true, '')))[1]::text)
  from pg_stat_user_tables order by schemaname, relname"
```

Counts written after the backup will differ; anything else is a failed check.
Record the date and result on bead `schoolCRM-5ho.9`. To restore production
from a backup, decrypt it the same way, copy `schoolcrm.dump` to the VPS and
follow "First deployment: data restore order", step 2.

## Rollback

- **Application:** pin Flux to the previous release, provided its images are
  compatible with the current schema:

  ```sh
  kubectl -n schoolcrm patch gitrepository schoolcrm --type merge \
    -p '{"spec":{"ref":{"semver":null,"tag":"v<previous>"}}}'
  make vps-reconcile
  ```

  Fix forward with a new release, then restore `semver` with `make vps-flux`.
  Migrations are additive; do not drop tables or published lesson versions.
- **Data:** the restore never touches GG-Garage databases. To redo a failed
  first restore, drop and recreate only the `schoolcrm` database as the
  administrator, then restore again from the verified dump.
- **Cluster:** `kubectl delete namespace schoolcrm` removes SchoolCRM's
  workloads. The RAG files volume uses `local-path-retain`, so its data stays
  on disk under `/var/lib/rancher/k3s/storage` until removed by hand.
  `/usr/local/bin/k3s-uninstall.sh` removes k3s entirely; it does not affect
  the Docker databases.

Never recreate the shared PostgreSQL container, delete its volume, or run
development seeds as a rollback shortcut. A recreation must keep
`/opt/schoolcrm/postgres-network.compose.yml`
(`zarf/vps/postgres-network.compose.yml`) until the `172.20.0.0/16` network and
its `pg_hba` rule, used only by the retired Compose setup, are removed.
