# DocuSeal 3.4.1 — ReadyStack release `3.4.1-CE-alpine-r1`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/docuseal:3.4.1-CE-alpine-r1` (linux/amd64). Index digest `sha256:4f5c135b2b0049b3bf8786260a3c5b2082d87589b5a74f52e5a094c62d81a5f8` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:4fa1aa58e850ce5626f86ff34415b368685b37b77d88fdb2beddffa8249e2479` [`TARGET_DIGEST.txt`].
- **Upstream:** DocuSeal 3.4.1 built from source at `3.4.1` of https://github.com/docusealco/docuseal (the PDFium library (docusealco/pdfium-binaries, sha256-checked) and the field-detection ONNX model (docusealco/fields-detection) are DocuSeal's own prebuilt releases, downloaded by the vendor stage; the WordCraft library that converts Word documents to PDF (libwordcraft.so) is the prebuilt x86_64-linux-musl build inside DocuSeal's wordcraft gem (MIT, docusealco/wordcraft-ruby; the engine is storytold/wordcraft, Apache-2.0 or MIT), installed by Bundler from the version upstream's Gemfile.lock pins (0.11.0)) — upstream notes: https://github.com/docusealco/docuseal/releases/tag/3.4.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ruby:4.0.10-alpine`; runtime user `docuseal`.
- **Build:** `source-rebuild-ruby`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `3.4.0-CE-alpine-r2`.

## What changed in this release

- Upstream version 3.4.0 → 3.4.1.
- This release moves DocuSeal from 3.4.0 to 3.4.1, a newer release of upstream's 3.4.x line: search of document content with Ctrl+F, and bug fixes. Upstream's release notes list what changed: https://github.com/docusealco/docuseal/releases/tag/3.4.1. 3.4.1 adds one database migration, which the application runs when it starts: it creates extended statistics on the templates table on PostgreSQL and changes nothing on the default SQLite database. Upstream's Gemfile.lock is unchanged from 3.4.0, and the image keeps websocket-driver at 0.9.1 or later (CVE-2026-140011, CVE-2026-140015, CVE-2026-140016). Replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-03)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 2 OpenVEX statements of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts each as fixable); runs as `docuseal` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/docuseal:3.4.1-CE-alpine-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Until the administrator is created, anyone who can reach http://<host>:3000/setup can create it: finish the setup before exposing the instance.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:4fa1aa58e850ce5626f86ff34415b368685b37b77d88fdb2beddffa8249e2479`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /up` (200), `GET /setup` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-docuseal-4f0b9e4139`]
- **low** (ReadyStack package): Docker Hub README: IMAGE_EVIDENCE.json scout.policies[fixable-vulnerabilities]: pass=false, docker_pass=false, '1 fixable critical/high vulnerability (1 high) in 1 package, e.g. [`RSD-docuseal-d2def1e3f9`] (carried from `3.4.0-CE-alpine-r1`, recorded there as `RSD-docuseal-76f8a9bfcc`)

## Defects fixed

- 2 problems found before release and fixed before it shipped (2 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/docuseal:3.4.1-CE-alpine-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

