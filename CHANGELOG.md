# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.4.15] - 2026-12-28

### Changed

- **`itzg/mc-proxy:2026.12.1` moved to `itzg/mc-proxy:2026.12.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.4.14] - 2026-12-18

### Changed

- **`itzg/mc-proxy:2026.12.0` moved to `itzg/mc-proxy:2026.12.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.4.13] - 2026-12-06

### Changed

- **`itzg/mc-proxy:2026.11.3` moved to `itzg/mc-proxy:2026.12.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.4.12] - 2026-11-29

### Changed

- **`itzg/mc-proxy:2026.11.2` moved to `itzg/mc-proxy:2026.11.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.4.11] - 2026-11-23

### Changed

- **`itzg/mc-proxy:2026.11.1` moved to `itzg/mc-proxy:2026.11.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.4.10] - 2026-11-09

### Changed

- **`itzg/mc-proxy:2026.11.0` moved to `itzg/mc-proxy:2026.11.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.4.9] - 2026-11-08

### Changed

- **The README says what healthy means here.** The image's check pings Velocity, which with `ping-passthrough = "DISABLED"` answers itself: measured on 2026-11-08, the container was healthy in 54 seconds with no backend reachable, the reply reading `online=0`. Kept that way on purpose, so a backend restart does not mark the proxy unhealthy; the README says so, and that the check asks from inside the container.
## [1.4.8] - 2026-11-03

### Changed

- **`itzg/mc-proxy:2026.10.2` moved to `itzg/mc-proxy:2026.11.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **What to do when a plugin's download host is down**, in the README. On 2026-10-30 `download.geysermc.org` served an untrusted certificate and, on the server this template comes from, every world restarted in a loop for about seven minutes. Deleting the URL from `MINECRAFT_SERVER_PLUGINS` also deletes the jar it installed; listing a local copy by container path is what held.

## [1.4.7] - 2026-10-27

### Fixed

- **The proxy's memory limit was half its heap.** Since 1.2.0 `MINECRAFT_SERVER_PROXY_MEMORY_LIMIT` defaulted to 1g while `MINECRAFT_SERVER_MEMORY` gives the proxy's JVM a 2G heap, initial and maximum (the image sets both from it). The kernel kills a container that passes its limit, so a proxy whose heap grew past about 1 GB would be OOM-killed, taking every player off at once. CI did not see it: an idle proxy never grows its heap that far. The limit now defaults to 2560m, the 2G heap plus a quarter for what the JVM keeps outside it. If you change the heap in `.env`, change the limit with it; a limit you already set there is untouched.

## [1.4.6] - 2026-10-21

### Changed

- **`itzg/mc-proxy:2026.10.1` moved to `itzg/mc-proxy:2026.10.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.4.5] - 2026-10-17

### Changed

- **`itzg/mc-proxy:2026.10.0` moved to `itzg/mc-proxy:2026.10.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.4.4] - 2026-10-02

### Changed

- **`itzg/mc-proxy:2026.9.2` moved to `itzg/mc-proxy:2026.10.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.4.3] - 2026-09-19

### Changed

- **`itzg/mc-proxy:2026.9.1` moved to `itzg/mc-proxy:2026.9.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.4.2] - 2026-09-12

### Changed

- **`itzg/mc-proxy:2026.9.0` moved to `itzg/mc-proxy:2026.9.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.4.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.

 as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

### Changed

- `itzg/mc-proxy` 2026.8.2 to 2026.9.0.

## [1.3.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.2.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.1.0] - 2026-09-02

### Added

- **`update.sh`**: unattended updates to the newest tagged release,
  and nothing else: a tag is cut only after CI has booted the pinned
  images and passed the smoke tests, so "update to the latest tag" means
  "update to a combination a machine has already run". It refuses to
  cross a major version on its own (`--allow-major` after reading the
  notes), refuses a checkout with local modifications, and supports
  `--dry-run`. Put it on a cron timer for hands-off minor/patch updates.

## [1.0.0] - 2026-09-01

### Fixed (the shipped config was silently ignored)

- **`velocity.toml` was mounted over the `/config` directory itself**,
  which the itzg image ignores. Velocity started with its defaults and
  listened on 25577 while the compose published 25565, so the proxy
  never answered on the advertised port. The file is now mounted as
  `/config/velocity.toml`, which the image copies into `/server` on
  startup (the same mount works on every OS; the old per-OS comment
  block is gone).

### Changed

- **`itzg/mc-proxy:latest` → pinned `2026.8.2` by `tag@sha256:digest`**
  in the compose `x-images` block; all variables have working defaults,
  so an empty `.env` boots the stack.

### Added

- **Deployment Verification workflow**: actionlint; Trivy scan of the
  pinned image; weekly `check-pin-freshness` (digest drift + itzg
  release lag); and a deploy-and-test job that boots the proxy and
  requires Velocity to load Geyser/Floodgate and listen on 25565.
- `.gitignore` entries for `.env` and the runtime server data.

[Unreleased]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.15...HEAD
[1.4.15]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.14...v1.4.15
[1.4.14]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.13...v1.4.14
[1.4.13]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.12...v1.4.13
[1.4.12]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.11...v1.4.12
[1.4.11]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.10...v1.4.11
[1.4.10]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.9...v1.4.10
[1.4.9]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.8...v1.4.9
[1.4.8]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.7...v1.4.8
[1.4.7]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.6...v1.4.7
[1.4.6]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.5...v1.4.6
[1.4.5]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.4...v1.4.5
[1.4.4]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.3...v1.4.4
[1.4.3]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/minecraft-server-proxy-docker-compose/releases/tag/v1.0.0
