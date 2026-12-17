# DocuSeal 3.4.1 — ReadyStack release `3.4.1-CE-alpine-r2`

Generated 2026-12-17 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/docuseal:3.4.1-CE-alpine-r2` (linux/amd64). Index digest `sha256:ea6dc7dbcf5aedaf8f6b24cc6962ddcffba67adbf65259b0b6d7f194b41d3c3c` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:783b7b87b3bfb4471d993d125b15098db2137c58c0e9270b2a0434abd81f2ff2` [`TARGET_DIGEST.txt`].
- **Upstream:** DocuSeal 3.4.1 built from source at `3.4.1` of https://github.com/docusealco/docuseal (the PDFium library (docusealco/pdfium-binaries, sha256-checked) and the field-detection ONNX model (docusealco/fields-detection) are DocuSeal's own prebuilt releases, downloaded by the vendor stage; the WordCraft library that converts Word documents to PDF (libwordcraft.so) is the prebuilt x86_64-linux-musl build inside DocuSeal's wordcraft gem (MIT, docusealco/wordcraft-ruby; the engine is storytold/wordcraft, Apache-2.0 or MIT), installed by Bundler from the version upstream's Gemfile.lock pins (0.11.0)) — upstream notes: https://github.com/docusealco/docuseal/releases/tag/3.4.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ruby:4.0.10-alpine`; runtime user `docuseal`.
- **Build:** `source-rebuild-ruby`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `3.4.1-CE-alpine-r1`.

## What changed in this release

- Upstream version unchanged (3.4.1); ReadyStack rebuild.
- DocuSeal 3.4.1 is unchanged from the release this supersedes (3.4.1-CE-alpine-r1); this release rebuilds it on the refreshed `ruby:4.0.10-alpine` base (Alpine 3.25.1, moving off 3.4.1-CE-alpine-r1's Alpine 3.24.4). Changes include: busybox, busybox-binsh and ssl_client move from 1.37.0-r32 to 1.38.0-r10 (CVE-2026-38753, CVE-2026-38754); musl moves from 1.2.6-r3 to 1.2.6-r7; openexr-libopenexrcore moves from 3.4.15-r0 to 3.4.19-r0 (CVE-2026-133466). Settings, ports and data volumes are those of 3.4.1-CE-alpine-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-17)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `docuseal` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/docuseal:3.4.1-CE-alpine-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Until the administrator is created, anyone who can reach http://<host>:3000/setup can create it: finish the setup before exposing the instance.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:783b7b87b3bfb4471d993d125b15098db2137c58c0e9270b2a0434abd81f2ff2`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /up` (200), `GET /setup` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-docuseal-83a283cb66`]

## Defects fixed

- 9 problems found before release and fixed before it shipped (9 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/docuseal:3.4.1-CE-alpine-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

