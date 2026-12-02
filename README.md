# zcash_binaries

Unofficial rebuilds of [ShieldedLabs/crosslink_monolith](https://github.com/ShieldedLabs/crosslink_monolith) releases
with `--features prometheus`, so the node's `[metrics]` endpoint works. Their release binaries (v19, v20) are built
without it. The source is unchanged.

Each release here holds `zebra-crosslink_<tag>_ubuntu` and its `.sha256`, built on Ubuntu 24.04.

## How it builds

`.github/workflows/build-release.yml`:

- Every 3 hours it checks upstream's latest release and builds it if this repo has no release for that tag yet.
- Or run it by hand: Actions > Build crosslink with metrics > Run workflow, with the upstream tag (e.g. `v20`).
- It refuses to publish unless the binary has the exporter, needs no newer glibc/libstdc++ than Ubuntu 24.04 has, and
  serves `/metrics` when started.
- An existing release is never rebuilt over: delete it first, since its checksum would change.

GitHub turns off scheduled workflows after 60 days without repo activity; re-enable it in the Actions tab if that happens.
