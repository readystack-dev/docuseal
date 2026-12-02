[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fdocuseal-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/docuseal) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/docuseal)](https://hub.docker.com/r/readystack/docuseal) [![Grade at release](https://img.shields.io/badge/grade%20at%20release-B%20%2872%25%29-2ea44f)](https://readystack.dev/products/docuseal) [![Signed: cosign](https://img.shields.io/badge/signed-cosign-2ea44f)](https://readystack.dev/keys/cosign.pub) ![SBOM: SPDX](https://img.shields.io/badge/SBOM-SPDX-2ea44f) ![Provenance: SLSA v1](https://img.shields.io/badge/provenance-SLSA%20v1-2ea44f) ![Offline rebuild: verified](https://img.shields.io/badge/offline%20rebuild-verified-2ea44f)

# DocuSeal: ReadyStack build kit

The offline build kit for the Docker image `readystack/docuseal:3.4.0-CE-alpine-r2`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [3.4.0-CE-alpine-r2](https://github.com/readystack-dev/docuseal/releases/tag/3.4.0-CE-alpine-r2)
- Image: [`docker.io/readystack/docuseal:3.4.0-CE-alpine-r2`](https://hub.docker.com/r/readystack/docuseal/tags), manifest digest `sha256:414b591a2ced19df14105efa4af7bdca2d431052c1b4b969bbe5242a9383b826`
- Product page: https://readystack.dev/products/docuseal
- Source and build recipe: https://readystack.dev/products/docuseal/recipe
- Build trail: https://readystack.dev/products/docuseal/trail/3.4.0-CE-alpine-r2
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=docuseal

## The image

Single container, Ruby on Rails (Puma) with embedded Redis+Sidekiq — NO sidecars. Default DB is embedded SQLite at /data/docuseal/db.sqlite3 (mount /data/docuseal to persist). Optional external Postgres/MySQL via DATABASE_URL (not set in the default configuration). HTTP on :3000.

## Who uses DocuSeal and why

Businesses and teams, such as HR and sales, who send documents for signature and keep them on their own server.

DocuSeal turns a PDF into a form with signature, date and other fields, sends it to one or more signers by email, and signs the completed PDF electronically so the signature can be verified.

A typical use: An HR team sends each new hire a contract to sign. They place signature, date and checkbox fields on the PDF once in the form builder, then send it; each hire fills it in and signs on a phone or laptop, and the signed PDFs are stored on the company's own server.

From the upstream project's own description: https://github.com/docusealco/docuseal.

## This release

- Docker Scout policy grade at release: **B** (72%), graded 2026-12-02 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - 2 fixable critical/high vulnerabilities (2 high) in 2 packages, e.g. musl 1.2.6-r3 (fixed in 1.2.6-r6); ssl_client 1.37.0-r32 (fixed in 1.38.0-r9).
  - Docker Scout counts 44 packages with copyleft licences (AGPL, GPL, LGPL, MPL), 41 of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component). AGPL: hexapdf, redis.
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`docuseal`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-12-01; the rebuilt image digest is the published one.
- Base: Alpine Linux.

The current grade, measured again every day, is on https://readystack.dev/products/docuseal.

DocuSeal is distributed under its upstream licence (AGPL-3.0-only); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [3.4.0-CE-alpine-r2 release](https://github.com/readystack-dev/docuseal/releases/tag/3.4.0-CE-alpine-r2): `ReadyStack-docuseal-3.4.0-CE-alpine-r2.tar.gz` (353.3 MB), SHA-256 `faf875e06a492250a2ada4a63151235c405388b58dc9bc7b6efe3381eaa7ca34`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-docuseal-3.4.0-CE-alpine-r2.rebuild.json.sigstore ReadyStack-docuseal-3.4.0-CE-alpine-r2.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-docuseal-3.4.0-CE-alpine-r2.tar.gz
cd 3.4.0-CE-alpine-r2
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-docuseal-3.4.0-CE-alpine-r2.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/docuseal/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
