# DocuSeal 3.3.8 — ReadyStack release `3.3.8-CE-alpine-r1`

Generated 2026-11-23 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/docuseal:3.3.8-CE-alpine-r1` (linux/amd64). Index digest `sha256:0cd31b23199b7adfcaef1b86eee2006c84007b5b1b723fe2e2c058caafd34bd9` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:1edba6d16f30502c2b2765c3dd4ecbb6a1b61445f4802025630cc3162efab0fc` [`TARGET_DIGEST.txt`].
- **Upstream:** DocuSeal 3.3.8 built from source at `3.3.8` of https://github.com/docusealco/docuseal (the PDFium library (docusealco/pdfium-binaries, sha256-checked) and the field-detection ONNX model (docusealco/fields-detection) are DocuSeal's own prebuilt releases, downloaded by the vendor stage; the WordCraft library that converts Word documents to PDF (libwordcraft.so) is the prebuilt x86_64-linux-musl build inside DocuSeal's wordcraft gem (MIT, docusealco/wordcraft-ruby; the engine is storytold/wordcraft, Apache-2.0 or MIT), installed by Bundler from the version upstream's Gemfile.lock pins (0.11.0)) — upstream notes: https://github.com/docusealco/docuseal/releases/tag/3.3.8 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ruby:4.0.10-alpine`; runtime user `docuseal`.
- **Build:** `source-rebuild-ruby`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `3.3.5-CE-alpine-r1`.

## What changed in this release

- Upstream version 3.3.5 → 3.3.8.
- This release moves DocuSeal from 3.3.5 to 3.3.8, a newer release of upstream's 3.3.x line. Upstream's release notes list what changed: https://github.com/docusealco/docuseal/releases/tag/3.3.8. The image is built on Ruby 4.0.10 (was 4.0.9), which fixes Ruby's regular-expression and string case-conversion vulnerabilities announced 2026-11-18 (GHSA-34m4-m9fh-gqp5, GHSA-7x2q-68qv-6p8x, GHSA-3p8q-wmhx-vm2w, critical), and on the current Alpine 3.24 packages. It supersedes 3.3.5-CE-alpine-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-11-23)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `docuseal` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/docuseal:3.3.8-CE-alpine-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Until the administrator is created, anyone who can reach http://<host>:3000/setup can create it: finish the setup before exposing the instance.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:1edba6d16f30502c2b2765c3dd4ecbb6a1b61445f4802025630cc3162efab0fc`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /up` (200), `GET /setup` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-docuseal-229245e0de`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/docuseal:3.3.8-CE-alpine-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

