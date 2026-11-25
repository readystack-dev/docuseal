# Provenance — DocuSeal (`3.3.8-CE-alpine-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/docusealco/docuseal
- Revision built: `3.3.8` (commit `a628dd30daafde9f2e7b9ef161a3a9b7c6f4d9fc`)
- Source tree: `5c4cbfec124071809d16abd6eb75c35e936ed204f0a15523e3b1da168e2f4f5f` over 1142 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-ruby`; base image `ruby:4.0.10-alpine`
- Built with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- Not compiled here, shipped as upstream's prebuilt files: the PDFium library (docusealco/pdfium-binaries, sha256-checked) and the field-detection ONNX model (docusealco/fields-detection) are DocuSeal's own prebuilt releases, downloaded by the vendor stage; the WordCraft library that converts Word documents to PDF (libwordcraft.so) is the prebuilt x86_64-linux-musl build inside DocuSeal's wordcraft gem (MIT, docusealco/wordcraft-ruby; the engine is storytold/wordcraft, Apache-2.0 or MIT), installed by Bundler from the version upstream's Gemfile.lock pins (0.11.0)
- SOURCE_DATE_EPOCH: `1795311451` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/docuseal:3.3.8-CE-alpine-r1` — index digest `sha256:0cd31b23199b7adfcaef1b86eee2006c84007b5b1b723fe2e2c058caafd34bd9` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:1edba6d16f30502c2b2765c3dd4ecbb6a1b61445f4802025630cc3162efab0fc` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/docuseal:3.3.8-CE-alpine-r1`

## Pinned inputs, and why

- 18 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 1, files the vendor stage downloads 2, pins in the kit's dockerfiles 10, readystack's build engine 1, dependencies upstream chose 1).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-docuseal-3.3.8-CE-alpine-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-docuseal-3.3.8-CE-alpine-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/docuseal/trail/3.3.8-CE-alpine-r1.

