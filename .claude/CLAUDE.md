# node-builder

## Purpose

`farport/node-builder` is a family of Docker images used as a **build stage** for Node.js
projects. Downstream projects use one of these images to install dependencies and build
their application, then `COPY --from=builder` the result into a slim production image.

Each release is published to Docker Hub:

* https://hub.docker.com/r/farport/node-builder/

## Variants

Starting with the `node24` line, the builder is based on **Docker Hardened Images**
(`dhi.io`) instead of the public Docker Hub `node` images. There are three variants:

| Variant   | Builder base image (`-dev`)             | Matching final/runtime image      |
| --------- | ---------------------------------------- | --------------------------------- |
| `alpine`  | `dhi.io/node:24-alpine3.23-dev`          | `dhi.io/node:24-alpine3.23`       |
| `bookworm`| `dhi.io/node:24-debian12-dev`           | `dhi.io/node:24-debian12`         |
| `trixie`  | `dhi.io/node:24-debian13-dev`           | `dhi.io/node:24`                  |

The `-dev` variants contain shells, package managers (`apt` / `apk`) and build tooling
needed during the build stage. Downstream `Dockerfile`s should `FROM` the matching
non-`-dev` image for the final runtime stage.

The `bullseye` variant (previously based on `node:22.16-bullseye`) has been **removed**
in favour of `trixie` (Debian 13).

## Package managers

Each image supports **both `yarn` (berry, v4) and `pnpm` (v10)** via `corepack`, so a
single builder image can build projects regardless of which tool they use.

* `corepack enable` activates the yarn and pnpm shims that ship with Node 24.
* `yarn` is set to the `berry` channel and uses a global cache at `/var/cache/yarn`.
* `pnpm` uses a global store at `/var/cache/pnpm`.

Both cache directories are declared as `VOLUME`s so they can be mounted/persisted by
downstream build pipelines.

## Versioning

Image tags follow `<node-major>.<node-minor>.<builder-build>`. The builder-build number
is incremented for any change to the builder image even when the underlying Node
version is unchanged.

Every `Dockerfile` is updated with the actual versions of node, yarn, npm and pnpm in
the `LABEL` block — these are kept in sync with the `FROM` image and must be edited
whenever the base image is bumped:

```
LABEL maintainer="Marcos Lin <marcos.lin@farport.co>" \
    "app.fp8.docker.version.node"="24.x.y" \
    "app.fp8.docker.version.yarn"="4.x.y" \
    "app.fp8.docker.version.npm"="11.x.y" \
    "app.fp8.docker.version.pnpm"="10.x.y"
```

The `Makefile` `IMAGE_VERSION` variable should match the node version in the `LABEL`.

## Build / push

Standard targets in the [Makefile](Makefile):

```
make build              # builds alpine, bookworm, trixie
make push               # pushes all three tags
make alpine | bookworm | trixie
make push-alpine | push-bookworm | push-trixie
make connect-<variant>  # opens a shell in the freshly built image
make clean              # removes local images
```

All builds are pinned to `--platform linux/amd64`.

## Files

* `Dockerfile.alpine` — hardened Alpine 3.23 + Node 24
* `Dockerfile.bookworm` — hardened Debian 12 + Node 24
* `Dockerfile.trixie` — hardened Debian 13 + Node 24
* `bin/` — helper scripts copied into `/usr/local/bin/` of each image
* `Makefile` — build/push/clean targets
* `RELEASE.md` — release history
