# DocuSeal: ReadyStack build kit

The offline build kit for the Docker image `readystack/docuseal:3.3.8-CE-alpine-r1`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [3.3.8-CE-alpine-r1](https://github.com/readystack-dev/docuseal/releases/tag/3.3.8-CE-alpine-r1)
- Image: [`docker.io/readystack/docuseal:3.3.8-CE-alpine-r1`](https://hub.docker.com/r/readystack/docuseal/tags), manifest digest `sha256:1edba6d16f30502c2b2765c3dd4ecbb6a1b61445f4802025630cc3162efab0fc`
- Product page: https://readystack.dev/products/docuseal
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=docuseal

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
