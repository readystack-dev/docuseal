# DocuSeal: ReadyStack build kit

The offline build kit for the Docker image `readystack/docuseal:3.3.8-CE-alpine-r1`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [3.3.8-CE-alpine-r1](https://github.com/readystack-dev/docuseal/releases/tag/3.3.8-CE-alpine-r1)
- Image: [`docker.io/readystack/docuseal:3.3.8-CE-alpine-r1`](https://hub.docker.com/r/readystack/docuseal/tags), manifest digest `sha256:1edba6d16f30502c2b2765c3dd4ecbb6a1b61445f4802025630cc3162efab0fc`
- Product page: https://readystack.dev/products/docuseal
- Source and build recipe: https://readystack.dev/products/docuseal/recipe
- Build trail: https://readystack.dev/products/docuseal/trail/3.3.8-CE-alpine-r1
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=docuseal

## The image

Single container, Ruby on Rails (Puma) with embedded Redis+Sidekiq — NO sidecars. Default DB is embedded SQLite at /data/docuseal/db.sqlite3 (mount /data/docuseal to persist). Optional external Postgres/MySQL via DATABASE_URL (not used in the CE demo). HTTP on :3000.

## Who uses DocuSeal and why

Businesses and teams, such as HR and sales, who send documents for signature and keep them on their own server.

DocuSeal turns a PDF into a form with signature, date and other fields, sends it to one or more signers by email, and signs the completed PDF electronically so the signature can be verified.

A typical use: An HR team sends each new hire a contract to sign. They place signature, date and checkbox fields on the PDF once in the form builder, then send it; each hire fills it in and signs on a phone or laptop, and the signed PDFs are stored on the company's own server.

From the upstream project's own description: https://github.com/docusealco/docuseal.

## This release

- Docker Scout policy grade at release: **B** (72%), graded 2026-11-23 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - 1 fixable critical/high vulnerability (1 high) in 1 package, e.g. musl 1.2.6-r3 (fixed in 1.2.6-r6).
  - Docker Scout counts 44 packages with copyleft licences (AGPL, GPL, LGPL, MPL), 41 of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component). AGPL: hexapdf, redis.
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`docuseal`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-11-23; the rebuilt image digest is the published one.
- Base: Alpine Linux.

The current grade, measured again every day, is on https://readystack.dev/products/docuseal.

DocuSeal is distributed under its upstream licence (AGPL-3.0-only); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [3.3.8-CE-alpine-r1 release](https://github.com/readystack-dev/docuseal/releases/tag/3.3.8-CE-alpine-r1): `ReadyStack-docuseal-3.3.8-CE-alpine-r1.tar.gz` (353.3 MB), SHA-256 `210d9c0efb3c50374031336c46d6201f3cef02357b7d553ffc8cec89ab4aba11`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-docuseal-3.3.8-CE-alpine-r1.rebuild.json.sigstore ReadyStack-docuseal-3.3.8-CE-alpine-r1.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-docuseal-3.3.8-CE-alpine-r1.tar.gz
cd 3.3.8-CE-alpine-r1
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-docuseal-3.3.8-CE-alpine-r1.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/docuseal/recipe. The complete kit is the release download. Each release is a tag here.

— ReadyStack · https://readystack.dev
