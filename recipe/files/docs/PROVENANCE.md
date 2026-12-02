# Provenance — DocuSeal (`3.4.0-CE-alpine-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/docusealco/docuseal
- Revision built: `3.4.0` (commit `15b6e77ef8ef63442382acea9b8f238998dad777`)
- Source tree: `ca679c90eeceb5af9dcd4f11d0a371ed28d13405758570d65f8bbfeb6a00f66f` over 1143 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-ruby`; base image `ruby:4.0.10-alpine`
- Built with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- Not compiled here, shipped as upstream's prebuilt files: the PDFium library (docusealco/pdfium-binaries, sha256-checked) and the field-detection ONNX model (docusealco/fields-detection) are DocuSeal's own prebuilt releases, downloaded by the vendor stage; the WordCraft library that converts Word documents to PDF (libwordcraft.so) is the prebuilt x86_64-linux-musl build inside DocuSeal's wordcraft gem (MIT, docusealco/wordcraft-ruby; the engine is storytold/wordcraft, Apache-2.0 or MIT), installed by Bundler from the version upstream's Gemfile.lock pins (0.11.0)
- SOURCE_DATE_EPOCH: `1796119122` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/docuseal:3.4.0-CE-alpine-r2` — index digest `sha256:8817b98fd79e056625409f0c152814358be90d3b2f9e859a24a101052f1c1997` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:414b591a2ced19df14105efa4af7bdca2d431052c1b4b969bbe5242a9383b826` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/docuseal:3.4.0-CE-alpine-r2`

## Pinned inputs, and why

- 18 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 1, files the vendor stage downloads 2, pins in the kit's dockerfiles 10, readystack's build engine 1, dependencies upstream chose 1).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-docuseal-3.4.0-CE-alpine-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-docuseal-3.4.0-CE-alpine-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/docuseal/trail/3.4.0-CE-alpine-r2.

