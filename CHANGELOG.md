# Changelog

All notable changes to the personal website will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.17] - 2027-01-01

### Changed

- fix(image): apk upgrade the nginx alpine base so busybox and ssl_client are patched (clears 9 HIGH scanner findings)

## [0.0.16] - 2026-12-22

### Changed

- The smoke test sends the user agent `tnoff-smoke/personal-website`, so its requests can be told apart from visitors in traces

## [0.0.15] - 2026-12-16

### Changed

- chore(deps): update nginx docker tag to v1.31.11

## [0.0.14] - 2026-11-28

### Changed

- Add a smoke test (`smoke/site-smoke.sh`, baked into the image as `site-smoke`) and a public probe workflow (`smoke-public.yml`) that runs it against tyler-north.com every 15 minutes and checks the certificate. The in-cluster CronJob in docker-apps runs the same script against the Service. Failures go to #smoke-tests.

## [0.0.13] - 2026-11-24

### Changed

- chore(deps): update nginx docker tag to v1.31.10

## [0.0.12] - 2026-10-27

### Changed

- chore(deps): update nginx docker tag to v1.31.8

## [0.0.11] - 2026-10-20

### Changed

- chore(deps): update nginx docker tag to v1.31.7

## [0.0.10] - 2026-10-13

### Changed

- chore(deps): update python docker tag to v3.15

## [0.0.9] - 2026-09-23

### Changed

- chore(deps): update nginx docker tag to v1.31.6

## [0.0.8] - 2026-09-04

### Changed

- chore(deps): update nginx docker tag to v1.31.5

## [0.0.7] - 2026-08-25

### Changed

- chore(deps): update nginx docker tag to v1.31.4

## [0.0.6] - 2026-08-23

### Changed

- Requests to `/_health/` are no longer traced. The endpoint is called by the kubelet's readiness and liveness probes and by nothing else, so every trace the site produced was a probe landing as its own single-span trace. Page views are traced exactly as before.

## [0.0.5] - 2026-07-21

### Changed

- chore(deps): update nginx docker tag to v1.31.3

## [0.0.4] - 2026-06-30

### Changed

- Bumped nginx to v1.31.2

## [0.0.3] - 2026-05-24

### Changed

- Bumped nginx to v1.31.1

## [0.0.2] - 2026-05-14

### Changed

- Bumped nginx to v1.31.0

## [0.0.1] - 2026-05-01

### Added

- Initial release.
