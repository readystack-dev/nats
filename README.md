[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fnats-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/nats) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/nats)](https://hub.docker.com/r/readystack/nats)

# NATS: ReadyStack build kit

The offline build kit for the Docker image `readystack/nats:v2.15.3-CE-ubuntu24.04-r7`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v2.15.3-CE-ubuntu24.04-r7](https://github.com/readystack-dev/nats/releases/tag/v2.15.3-CE-ubuntu24.04-r7)
- Image: [`docker.io/readystack/nats:v2.15.3-CE-ubuntu24.04-r7`](https://hub.docker.com/r/readystack/nats/tags), manifest digest `sha256:c39cd0b2223392686f01b60d582bea23c81026c50e6994999bee4a1724ece31b`
- Product page: https://readystack.dev/products/nats
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=nats

## The image

A single container running one NATS server (nats-server, one static Go binary) as the non-root nats user, with JetStream on. JetStream state is files under /data/jetstream; there is no separate database, no sidecar and no web UI. The nats command-line client is not in the image: use it (or any NATS client library) from outside, or the HTTP monitoring endpoints on port 8222.

## Who uses NATS and why

Developers and platform teams who connect services, edge devices and IoT systems through messaging.

NATS is a simple, secure, open-source messaging system. Applications connect to a NATS server and exchange messages by subject, without knowing each other's network addresses.

A typical use: A team splits an application into small services. Instead of each service keeping a list of the others' addresses, services publish and subscribe on named NATS subjects; a new service joins by subscribing, and nothing else has to be reconfigured.

From the upstream project's own description: https://github.com/nats-io/nats-server, https://docs.nats.io/nats-concepts/what-is-nats.

NATS is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v2.15.3-CE-ubuntu24.04-r7 release](https://github.com/readystack-dev/nats/releases/tag/v2.15.3-CE-ubuntu24.04-r7): `ReadyStack-nats-v2.15.3-CE-ubuntu24.04-r7.tar.gz` (440.9 MB), SHA-256 `ebdd9dc35fc3c70efdfd60c0cf24b48ade02183d5406980f85637df3736e727b`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-nats-v2.15.3-CE-ubuntu24.04-r7.rebuild.json.sigstore ReadyStack-nats-v2.15.3-CE-ubuntu24.04-r7.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-nats-v2.15.3-CE-ubuntu24.04-r7.tar.gz
cd v2.15.3-CE-ubuntu24.04-r7
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-nats-v2.15.3-CE-ubuntu24.04-r7.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/nats/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
