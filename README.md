# kubeos-containerd

**What a KubeOS node's containerd version is, and the only thing that can change it.**

containerd ships as `containerd.io` from Docker's repository. Upstream keeps moving it,
and a containerd upgrade restarts the runtime and can disrupt pods. A KubeOS node must
therefore not follow that feed.

This repository holds:

| Path | What it is |
|---|---|
| `PINNED` | the exact version and sha256 of the containerd.io deb KubeOS ships |
| `bin/mirror.sh` | downloads that deb, verifies it, publishes it to `repo.kubeos.in` |
| `debian/` | the `kubeos-containerd` metapackage: `Depends: containerd.io (= …)` plus the config generator |

## The model

The deb is **byte-identical** to upstream: same version (`2.4.2-4~debian.13~trixie`), same
files, same maintainer scripts, same checksum. Nothing is rebuilt and nothing is
re-versioned, so it behaves exactly like the upstream release — but it is reachable only
from `repo.kubeos.in`, because the `download.docker.com` line is **not** configured on a
KubeOS node.

The result: `apt update && apt upgrade` moves containerd **only** to a version KubeOS has
mirrored, while `kubeos-containerd` answers "which containerd does this node run?" and
pins it with `=`.

## Moving containerd

1. Edit the upstream line in `bin/mirror.sh` if the repository moved.
2. Update `PINNED` with the new version and sha256 from the upstream `Packages` index.
3. Bump `debian/changelog` and the `Depends:` pin in `debian/control`.
4. Build and publish the metapackage.
5. Run `bin/mirror.sh` from the builder.

## Licence

The metapackage in `debian/`, `PINNED`, `bin/mirror.sh` and this README are KubeOS's own
work, licensed AGPL-3.0 (see `LICENSE`).

The `containerd.io` deb that `bin/mirror.sh` mirrors is **not** part of this repository's source
and is **not** AGPL-3.0: it is the upstream containerd.io package, licensed Apache-2.0, copied
byte for byte. Its copyright file is installed on a node at `/usr/share/doc/containerd.io/copyright`.
