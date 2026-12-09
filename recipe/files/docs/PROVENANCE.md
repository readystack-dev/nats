# Provenance — NATS (`v2.15.3-CE-ubuntu24.04-r7`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/nats-io/nats-server
- Revision built: `v2.15.3` (commit `2a9066eb57ff4aa50d8e6a979bdfbd6a8b9db251`)
- Source tree: `5b9cc2ec65654263c7b6900c150bd7fcbc5496b880f245a3d82459e96b491718` over 598 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796793841` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/nats:v2.15.3-CE-ubuntu24.04-r7` — index digest `sha256:c39cd0b2223392686f01b60d582bea23c81026c50e6994999bee4a1724ece31b` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:3e0a7cd291a7e4dc9a074e79bf324b63639685fbc5ea4fe4503e645e052c4feb` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nats:v2.15.3-CE-ubuntu24.04-r7`

## Pinned inputs, and why

- 22 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 3, pins in the kit's dockerfiles 5, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-nats-v2.15.3-CE-ubuntu24.04-r7.trail.json`, published beside this archive and signed with the release key (`ReadyStack-nats-v2.15.3-CE-ubuntu24.04-r7.trail.json.sigstore`), and readable at https://readystack.dev/products/nats/trail/v2.15.3-CE-ubuntu24.04-r7.

