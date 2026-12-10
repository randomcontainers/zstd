# zstd

Container images with [Zstandard](https://meta.github.io/zstd/) (zstd), the lossless compression tool from Meta, for `.zst` files and streams. zstd is compiled from the signed release tarball on Ubuntu and Alpine, with gzip, xz, lzma and lz4 support, for `linux/amd64` and `linux/arm64`. The images are rebuilt when zstd publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by Meta or the Zstandard project. Report problems with the image in this repository and zstd bugs at [meta/zstd](https://github.com/meta/zstd/issues).

## Quick start

Compress a file at level 19 with one thread per CPU core. zstd writes `data.csv.zst` next to it and keeps the original:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd -19 -T0 data.csv
```

The entrypoint runs `zstd` under `tini`, so zstd's options go after the image name. A few more commands:

```sh
# Decompress to data.csv
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd -d data.csv.zst

# Show the frames, sizes and ratio of a compressed file
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd -l data.csv.zst

# Compress a stream; -i passes stdin to the container
pg_dump mydb | docker run --rm -i ghcr.io/randomcontainers/zstd -T0 > mydb.sql.zst

# Decompress a stream
docker run --rm -i ghcr.io/randomcontainers/zstd -d < mydb.sql.zst | psql mydb
```

Levels go from 1 to 19 (the default is 3), up to 22 with `--ultra`, and below 1 with `--fast=<n>`. For large inputs with repeats far apart, such as database dumps or disk images, `--long=27` lets zstd find matches up to 128 MiB back. Frames written with `--long=28` or higher need the same `--long` option to decompress. The [zstd manual](https://github.com/meta/zstd/blob/dev/programs/zstd.1.md) lists every option, and running the image without arguments prints them.

## Archives with tar

The images have GNU tar, which runs zstd for `.tar.zst` archives. Set the entrypoint to `tar`:

```sh
# Pack a directory at level 19 with all cores
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint tar \
  ghcr.io/randomcontainers/zstd -I 'zstd -19 -T0' -cf project.tar.zst project

# Unpack it; tar recognizes zstd when it reads the archive
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint tar \
  ghcr.io/randomcontainers/zstd -xf project.tar.zst
```

`tar --zstd -cf` packs at zstd's default level. On Ubuntu, GNU tar is part of the base image. On Alpine, the image installs it in place of BusyBox tar, so `tar` takes the same options on both.

## Other formats

zstd also writes gzip, xz, lzma and lz4 with `--format=gzip`, `--format=xz`, `--format=lzma` or `--format=lz4`. When it decompresses, zstd detects the format of each file, so one command unpacks `.zst`, `.gz`, `.xz`, `.lzma` and `.lz4` files:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd -d logs.gz archive.xz
```

## Dictionaries and patches

Small files of one kind, such as JSON records or log lines, compress much better with a dictionary trained on samples of them. Train it once, then pass it with `-D` to compress and to decompress:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd --train samples/*.json -o records.dict
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd -D records.dict record.json
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd -d -D records.dict record.json.zst
```

`--patch-from` compresses a file against an older version of it, which gives a small binary patch when the two are similar. `--patch-apply` rebuilds the new file from the old one and the patch:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd --patch-from=app-1.0.bin app-1.1.bin -o app-1.1.patch.zst
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/zstd --patch-apply=app-1.0.bin app-1.1.patch.zst -o app-1.1.bin
```

## What is in the image

- `zstd` in `/usr/local/bin`, with `zstdcat`, `unzstd` and `zstdmt` as links to it. `zstdcat` decompresses to stdout and passes uncompressed input through unchanged, `unzstd` is `zstd -d` and `zstdmt` is `zstd -T0`.
- The zstd library, compiled into the `zstd` binary. Apart from the C library, `zstd` loads only the distro's zlib, liblzma and liblz4, for the gzip, xz, lzma and lz4 formats. `zstd -vvV` lists the formats and shows that multithreading is compiled in.
- GNU tar.

Not included: `zstdgrep` (pipe `zstdcat` into `grep` instead), `zstdless`, `pzstd`, the libzstd library and its headers, and the man pages. zstd does not decode the legacy formats of zstd versions before 1.0 (v0.x frames), which upstream builds leave out since 1.6.0. The make flags are in `/usr/local/share/randomcontainers/zstd/buildinfo`.

## Default or slim

zstd's default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is a zstd release such as `1.6.0`. `<minor>` and `<major>` are its shorter forms, `1.6` and `1`, and follow the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<minor>`, `<minor>-slim`, `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<minor>-ubuntu`, `<minor>-slim-ubuntu`, `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<minor>-alpine`, `<minor>-slim-alpine`, `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current zstd version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

zstd writes each output file next to its input, so the mounted directory must be writable, and keeps the input unless you pass `--rm`. Without `-it`, zstd cannot ask whether to replace an existing output file, so it leaves that file alone; pass `-f` to replace it.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new zstd release and are rebuilt when the base image changes. Switch to root to install more, then back:

```dockerfile
FROM ghcr.io/randomcontainers/zstd:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

With `curl`, a script can download a `.tar.zst` and unpack it in one pipeline. On Alpine, start from `slim-alpine` and use `apk add --no-cache curl`. The entrypoint is `["tini", "--", "zstd"]`; set your own `ENTRYPOINT` if your image runs something else. To pick up new zstd releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/zstd/` holds the version, the source URLs, the build options, the license files and `runtime-deps`, the list of distro packages zstd needs at run time. On Alpine the list includes `tar`.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/zstd:latest \
  --repo randomcontainers/zstd --signer-repo randomcontainers/ci
```

Images published since November 2026 also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures. Tags last built before then have only the attestation.

```sh
cosign verify ghcr.io/randomcontainers/zstd:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/zstd
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/zstd:latest --format '{{ json .SBOM }}'
```

Before compiling, the build checks the tarball against the SHA-256 recorded in `package.yml` and its signature against the Zstandard Release Signing Key in `keys/zstd-release.gpg` (fingerprint `4EF4 AC63 455F C9F4 545D 9B7D EF8F E995 28B5 2FFD`). The zstd maintainers announced this key in [meta/zstd#2520](https://github.com/meta/zstd/issues/2520) in 2021.

## Updates

The project checks the releases of [meta/zstd](https://github.com/meta/zstd/releases) every 15 minutes. A release is picked up once it is 24 hours old and its signature is published. Its tarball is checked against the release's `zstd-<version>.tar.gz.sha256` file and the digest GitHub records for the asset, the new version and the tarball's SHA-256 are committed to `package.yml`, and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_SHA256=<sha256 from package.yml> \
  -t zstd:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs.

## Licenses

zstd is available under a three-clause BSD license or the GNU General Public License, version 2, at your choice (SPDX `BSD-3-Clause OR GPL-2.0-only`). Its dictionary builder includes libdivsufsort-lite by Yuta Mori, under the MIT license, which is compiled into `zstd`. The image's license label is `(BSD-3-Clause OR GPL-2.0-only) AND MIT`. zstd's `LICENSE` and `COPYING` and the MIT notice from `lib/dictBuilder/divsufsort.c` (`COPYING.divsufsort`) are in `/usr/local/share/randomcontainers/zstd/licenses/`. When a release adds a compiled source file without zstd's dual-license header, the build stops until the label is checked again. The Ubuntu and Alpine packages in the image keep their own licenses, for example GPL-3.0-or-later for GNU tar. The SBOM lists them.

The corresponding source for each image:

- zstd: every version has a GitHub release in this repository, named `v<version>`, with the exact `zstd-<version>.tar.gz` that was compiled and its signature. The build applies no patches. `/usr/local/share/randomcontainers/zstd/source` lists that release and the upstream download URLs.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label. The Dockerfiles hold every make flag.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The files in this repository are available under the MIT license, see [LICENSE](LICENSE).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
