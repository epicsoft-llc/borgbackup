# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
the versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

| Part | Raised when |
|---|---|
| **MAJOR** | existing commands or scripts can break — a new BorgBackup major line, a changed entrypoint, a removed package |
| **MINOR** | a package or a feature of the image is added, or the stable Alpine line moves on |
| **PATCH** | a rebuild with updated packages or a fix |

**A release is a git tag `X.Y.Z`.** CI builds `X.Y.Z`, `X.Y` and `X` from it on the stable Alpine line for
`linux/amd64` and `linux/arm64` and creates the GitHub release from the entry below; `latest` stays the weekly build
on `alpine:latest`. Each release entry names the contained versions: BorgBackup, Python and Alpine. The weekly builds
(`latest`, `edge`, `stable`) are not listed here.

## [1.1.2] - 2027-01-01

### Contents

- BorgBackup `1.4.5`, Python `3.14.11`, Alpine `3.25.1`

### Security

- musl `1.2.6-r9`: OVE-20261229-0001 and the rest of the fix for CVE-2026-107891
- SQLite `3.54.1-r2`: CVE-2026-154739 and CVE-2026-154740

## [1.1.1] - 2026-12-25

### Contents

- BorgBackup `1.4.5`, Python `3.14.11`, Alpine `3.25.1`

### Security

- BusyBox `1.38.0-r13`: CVE-2026-38753, CVE-2025-60876, CVE-2026-124747 and CVE-2026-38755

## [1.1.0] - 2026-12-13

### Contents

- BorgBackup `1.4.5`, Python `3.14.11`, Alpine `3.25.0`

### Changed

- The stable line moves to Alpine `3.25` (was `3.24`): `stable`, every release and the new tag `3.25` build on
  `alpine:3.25`; `3.24` is no longer rebuilt

## [1.0.2] - 2026-11-03

### Contents

- BorgBackup `1.4.5`, Python `3.14.10`, Alpine `3.24.3`

### Security

- BorgBackup `1.4.5`, which Alpine `3.24` ships now, with the fix for CVE-2026-62268
- musl `1.2.6-r3` (CVE-2026-107891), expat `2.10.0` (CVE-2026-113351, CVE-2026-115506, CVE-2026-117610,
  CVE-2026-118370), Python `3.14.10`, ca-certificates `20261020` and Alpine `3.24.3`

## [1.0.1] - 2026-10-18

### Contents

- BorgBackup `1.4.4`, Python `3.14.8`, Alpine `3.24.2`

### Security

- The packages of the base image are upgraded as well (`apk upgrade`). `apk add` only installs what is missing, so
  1.0.0 kept zlib from the `alpine` image without the fix for CVE-2026-85091, although Alpine `3.24` already offered
  it

### Changed

- The README examples use `1.0` instead of a single release

## [1.0.0] - 2026-10-18

### Contents

- BorgBackup `1.4.4`, Python `3.14.8`, Alpine `3.24.2`

### Added

- Releases from git tags `X.Y.Z` with the image tags `X.Y.Z`, `X.Y` and `X`, built on the stable Alpine line, and a
  GitHub release from this changelog

### Changed

- `stable` is built together with `3.24` and published on Docker Hub as well - it was only re-tagged in the GitLab
  registry, so `epicsoft/borgbackup:stable` on Docker Hub still dated from 2025-05-25
- The pipeline tests each image (`borg --version`) before it pushes it, and buildx reaches the TLS-secured `docker:dind`
  through a Docker context
- Registry logins and the Docker Hub description upload take their tokens over stdin or the environment instead of the
  command line
- The base image is selected with the build argument `ALPINE_VERSION`; `IMAGE_TAG` only fills the version label.
  Maintainer address in the labels: `info@epicsoft.one`

### Fixed

- README links to the branch `main` - the branch is `master`
