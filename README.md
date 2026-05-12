# farport/node-builder

Simple docker image to help with building node based project for docker.

Starting with the `node24` release, the builder is based on **Docker Hardened Images**
(`dhi.io`). Three variants are published — pick the one that matches the final runtime
image used by your project:

| Variant   | Builder base (`-dev`)               | Final / runtime image            |
| --------- | ----------------------------------- | -------------------------------- |
| `alpine`  | `dhi.io/node:24-alpine3.23-dev`     | `dhi.io/node:24-alpine3.23`      |
| `bookworm`| `dhi.io/node:24-debian12-dev`       | `dhi.io/node:24-debian12`        |
| `trixie`  | `dhi.io/node:24-debian13-dev`       | `dhi.io/node:24`                 |

Each image ships **both `yarn` (berry / v4) and `pnpm` (v10)** via `corepack`, so a
single builder can build projects regardless of which package manager they use. Cache
volumes are exposed at `/var/cache/yarn` and `/var/cache/pnpm`.

#### Version Naming

The version naming uses the major and minor version of the underlying node version. The
build number is used to increment any changes implemented in the `node-builder` docker
image.

* `node major`.`node minor`.`node-builder version`

#### Build and Push

There is no integration with docker hub at the moment. As result, do the following to
push:

```
make build
make push
```

Per-variant targets are also available: `make alpine | bookworm | trixie`,
`make push-alpine | push-bookworm | push-trixie`.

#### Run Docker Image

To check the content of an existing image, do:

```
docker run --rm -it farport/node-builder:24.0.0-alpine sh
```

# Reference

* node: https://nodejs.org/en/about/previous-releases
* debian: https://www.debian.org/releases/
* docker hardened images: https://hub.docker.com/orgs/dhi
* pnpm: https://pnpm.io/
* yarn (berry): https://yarnpkg.com/
