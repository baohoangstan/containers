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
