<!-- markdownlint-disable MD041 -->
<p align="center">
    <img width="400px" height=auto src="https://dyltqmyl993wv.cloudfront.net/bitnami/bitnami-by-vmware.png" />
</p>

<p align="center">
    <a href="https://twitter.com/bitnami"><img src="https://badgen.net/badge/twitter/@bitnami/1DA1F2?icon&label" /></a>
    <a href="https://github.com/bitnami/containers"><img src="https://badgen.net/github/stars/bitnami/containers?icon=github" /></a>
    <a href="https://github.com/bitnami/containers"><img src="https://badgen.net/github/forks/bitnami/containers?icon=github" /></a>
    <a href="https://github.com/bitnami/containers/actions/workflows/ci-pipeline.yml"><img src="https://github.com/bitnami/containers/actions/workflows/ci-pipeline.yml/badge.svg" /></a>
</p>

# The Bitnami Containers Library

Popular applications, provided by [Bitnami](https://bitnami.com), containerized and ready to launch.

## Why use Bitnami Secure Images?

Those are hardened, minimal CVE images built and maintained by Bitnami. Bitnami Secure Images are based on the cloud-optimized, security-hardened enterprise [OS Photon Linux](https://vmware.github.io/photon/). Why choose BSI images?

- Hardened secure images of popular open source software with Near-Zero Vulnerabilities
- Vulnerability Triage & Prioritization with VEX Statements, KEV and EPSS Scores
- Compliance focus with FIPS, STIG, and air-gap options, including secure bill of materials (SBOM)
- Software supply chain provenance attestation through in-toto
- First class support for the internet’s favorite Helm charts

Each image comes with valuable security metadata. You can view the metadata in [our public catalog here](https://app-catalog.vmware.com/bitnami/apps). Note: Some data is only available with [commercial subscriptions to BSI](https://bitnami.com/).

![Alt text](https://github.com/bitnami/containers/blob/main/BSI%20UI%201.png?raw=true "Application details")
![Alt text](https://github.com/bitnami/containers/blob/main/BSI%20UI%202.png?raw=true "Packaging report")

If you are looking for our previous generation of images based on Debian Linux, please see the [Bitnami Legacy registry](https://hub.docker.com/u/bitnamilegacy).

## Get an image

The recommended way to get any of the Bitnami Images is to pull the prebuilt image from the [Docker Hub Registry](https://hub.docker.com/r/bitnami/).

```console
docker pull bitnami/APP
```

To use a specific version, you can pull a versioned tag.

```console
docker pull bitnami/APP:[TAG]
```

If you wish, you can also build the image yourself by cloning the repository, changing to the directory containing the Dockerfile, and executing the `docker build` command.

```console
git clone https://github.com/bitnami/containers.git
cd bitnami/APP/VERSION/OPERATING-SYSTEM
docker build -t bitnami/APP .
```

> [!TIP]
> Remember to replace the `APP`, `VERSION`, and `OPERATING-SYSTEM` placeholders in the example command above with the correct values.

## Run the application using Docker Compose

### Build the root Compose stack locally

The root `compose.example.yml` builds PostgreSQL 18, Redis 8.10, MongoDB 9.0,
RabbitMQ 4.3, and MySQL 26.7 from the Dockerfiles in this checkout. All five
use `docker.io/bitnami/minideb:bookworm` as their base image. Docker must be
running, and a recent Docker Compose v2 / BuildKit is required (the Dockerfiles
use build-secret environment mounts).

Copy the Compose and credential templates, then replace the development-only
passwords in `.env`:

```console
cp compose.example.yml compose.yml
cp .env.example .env
```

The local `compose.yml` is ignored by Git. The commands below use this local
copy; alternatively, use `-f compose.example.yml` to run the template directly.

Compose automatically reads `.env` for variable interpolation; each service
receives only its own credentials. Missing or empty credential variables fail
configuration validation. `.env` is ignored by Git and must not be committed.
Database initialization settings apply to new data directories; changing `.env`
does not rotate credentials in existing databases. Update existing accounts
through the application's supported credential-management procedure.

> [!WARNING]
> Redis, MongoDB, and MySQL versions differ from the older root Compose stack.
> Back up existing data and follow each application's supported upgrade path
> before reusing its data directory. Do not delete data to work around an
> incompatible upgrade unless the data is disposable.

1. Prepare the shared base image. Normally, pull it once:

   ```console
   docker pull docker.io/bitnami/minideb:bookworm
   ```

   To build Minideb itself from source instead, run the following on a
   **Debian-based Linux machine**, using the same architecture as the application
   images. Minideb's build requires sudo and is maintained in a separate repository:

   ```console
   git clone https://github.com/bitnami/minideb.git
   cd minideb
   sudo make bookworm
   docker import build/bookworm.tar docker.io/bitnami/minideb:bookworm
   cd ..
   ```

   If that machine uses a different Docker daemon from the one building this
   stack (for example, Docker Desktop on macOS), transfer the image with
   `docker save` / `docker load` before continuing. See the
   [Minideb build instructions](https://github.com/bitnami/minideb#building-minideb)
   for prerequisites and foreign-architecture builds.

2. From this repository's root, build all five application images:

   ```console
   docker compose -f compose.yml config --quiet
   docker compose -f compose.yml build postgresql redis mongodb rabbitmq mysql
   ```

   Each service has `pull_policy: build`, so Compose builds the local Dockerfile
   rather than pulling a prebuilt application image. Do not use `build --pull`
   when intending to reuse a locally built Minideb base. A remote BuildKit builder
   must also have access to that base; use the local Docker builder for a base
   imported into the local daemon.

3. Start the built images without rebuilding or pulling:

   ```console
   docker compose -f compose.yml up -d --no-build --pull never
   docker compose -f compose.yml ps
   docker compose -f compose.yml logs --tail=100
   ```

These steps build **container images from this repository**, not the applications
from upstream source code. The Dockerfiles still download checksum-verified
Bitnami component archives and install Debian packages, so network access and
availability of those artifacts are required even with a locally built base.
The example credentials are for local development only; replace them before use.

### Replicated development stack

`compose.replica.example.yml` is a separate, single-host development topology:

| Application | Topology | Automatic failover |
| --- | --- | --- |
| PostgreSQL | One primary and one streaming replica | No; promotion/routing is manual |
| Redis | One primary and one replica | No; no Sentinel is included |
| MongoDB | Three data-bearing replica-set members | Elections within the replica set |
| RabbitMQ | Three clustered nodes | Queue-dependent; use quorum queues for replicated messages |
| MySQL | One primary and one replica | No; promotion/routing is manual |

This is **not multi-host high availability**: losing the Docker host loses all
nodes. Replication is not a backup, and asynchronous replicas can lag. This
example does not configure TLS for database, replication, or broker traffic;
do not expose it to untrusted networks or use it as a production security baseline.
The 12 containers need substantially more CPU, memory, and disk than the standalone
stack. Optional CPU/memory examples are commented out; size limits and
application caches for your workload before enabling them.

Copy the separate credential template and replace every development-only secret:

```console
cp replica.env.example replica.env
docker compose --env-file replica.env -f compose.replica.example.yml config --quiet
docker compose --env-file replica.env -f compose.replica.example.yml build
docker compose --env-file replica.env -f compose.replica.example.yml up -d --no-build --pull never
docker compose --env-file replica.env -f compose.replica.example.yml ps
```

`replica.env` is ignored by Git. Always supply `--env-file replica.env` for this
stack; Compose does not automatically load that filename. The same Minideb and
download prerequisites described above apply. Use fresh, per-node named volumes;
do not attach the standalone stack's data directories or copy one node's volume
onto another. Bootstrap credentials and cluster secrets must remain consistent
across nodes; changing the env file does not rotate initialized database users.
Compose health dependencies order initial bootstrap; they are not an ongoing
failover controller. For recovery after elections, prolonged downtime, or lost
replication logs, follow each application's recovery procedure rather than
assuming `depends_on` will repair or reseed an existing cluster.

Published ports bind only to `127.0.0.1` and differ from the standalone stack:

| Endpoint | Host port | Internal endpoint |
| --- | --- | --- |
| PostgreSQL writes | 15432 | `postgresql-primary:5432` |
| Redis writes | 16379 | `redis-primary:6379` |
| MongoDB members | 37017, 37018, 37019 | `mongodb-primary:27017`, `mongodb-secondary-1:27017`, `mongodb-secondary-2:27017` |
| RabbitMQ AMQP / management | 15673 / 25673 | `rabbitmq-1:5672` / `rabbitmq-1:15672` |
| MySQL writes | 13306 | `mysql-primary:3306` |

Connect Compose-network clients to internal service names. PostgreSQL, Redis,
and MySQL clients must select a primary or replica explicitly; there is no
load balancer or automatic client rerouting. RabbitMQ clients should use a
multi-node address list on the Compose network and declare **durable quorum
queues** when message replication is required. Clustering alone does not
replicate classic queue contents, and only node 1 is exposed to the host.

MongoDB advertises its internal service names. For full replica-set discovery,
run clients on this Compose network and seed all three internal endpoints using
the configured replica-set name. Host-side clients cannot resolve/reach these
advertised addresses by default. For local diagnostics only, connect to
`localhost:37017` with `directConnection=true`; this bypasses discovery and
does **not** provide failover. After an election, that endpoint may be a secondary.

After startup, inspect replication rather than relying only on container health:

```console
# PostgreSQL: primary should show one streaming replica.
docker compose --env-file replica.env -f compose.replica.example.yml exec postgresql-primary sh -c 'PGPASSWORD="$POSTGRESQL_POSTGRES_PASSWORD" psql -h 127.0.0.1 -U postgres -d postgres -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"'
# Redis: inspect role, connected replicas, and link status on both nodes.
docker compose --env-file replica.env -f compose.replica.example.yml exec redis-primary sh -c 'REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli info replication'
docker compose --env-file replica.env -f compose.replica.example.yml exec redis-replica sh -c 'REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli info replication'
# MongoDB: expect one PRIMARY and two SECONDARY members once synchronized.
docker compose --env-file replica.env -f compose.replica.example.yml exec mongodb-primary sh -c 'mongosh --quiet --host 127.0.0.1 --username "$MONGODB_ROOT_USER" --password "$MONGODB_ROOT_PASSWORD" --authenticationDatabase admin --eval "rs.status().members.map(m => ({name: m.name, state: m.stateStr}))"'
# RabbitMQ: expect three running nodes; quorum membership is queue-specific.
docker compose --env-file replica.env -f compose.replica.example.yml exec rabbitmq-1 rabbitmqctl cluster_status
# MySQL: inspect receiver/applier thread status and replication errors.
docker compose --env-file replica.env -f compose.replica.example.yml exec mysql-replica sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -h 127.0.0.1 -u root -e "SHOW REPLICA STATUS\\G"'
```

These inspection commands are a starting point, not a failover or data-consistency
test. Verify writes appear on replicas with application-specific checks before
depending on this topology. No live replication or failover test is implied by
successful `docker compose config` validation.

### Run an individual application

The main folder of each application contains a functional `docker-compose.yml` file. Run the application using it as shown below:

```console
curl -sSL https://raw.githubusercontent.com/bitnami/containers/main/bitnami/APP/docker-compose.yml > docker-compose.yml
docker-compose up -d
```

> [!TIP]
> Remember to replace the `APP` placeholder in the example command above with the correct value.

## Vulnerability scan in Bitnami container images

As part of the release process, the Bitnami container images are analyzed for vulnerabilities. At this moment, we are using two different tools:

- [Trivy](https://github.com/aquasecurity/trivy)
- [Grype](https://github.com/anchore/grype)

This scanning process is triggered via a GH action for every PR affecting the source code of the containers, regardless of its nature or origin.

## Retention policy

Deprecated assets will be retained in the container registry ([Bitnami DockerHub org](https://hub.docker.com/u/bitnami)) without changes for, at least, 6 months after the deprecation.
After that period, all the images will be moved to a new _"archived"_ repository. For instance, once deprecated an asset named _foo_ whose container repository was `bitnami/foo`, all the images will be moved to `bitnami/foo-archived` where they will remain indefinitely.

Special images, like `bitnami/bitnami-shell` or `bitnami/sealed-secrets`, which are extensively used in Helm charts, will have an extended coexistence period of 1 year.

## Contributing

We'd love for you to contribute to those container images. You can request new features by creating an [issue](https://github.com/bitnami/containers/issues/new/choose), or submit a [pull request](https://github.com/bitnami/containers/pulls) with your contribution.

## License

Copyright &copy; 2026 Broadcom. The term "Broadcom" refers to Broadcom Inc. and/or its subsidiaries.

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License.

You may obtain a copy of the License at

<http://www.apache.org/licenses/LICENSE-2.0>

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and limitations under the License.
