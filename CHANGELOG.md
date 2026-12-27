# Changelog

All notable changes to this project will be documented in this file.

## 0.1.0 - 2026-02-10

- Initial scaffold for `@plasius/gpu-xr`.
- Added framework-agnostic WebXR support probing and session lifecycle APIs.
- Added unit tests, demo, and ADR documentation.

## [Unreleased]

## [0.1.21] - 2026-12-27

- Document how strict TypeScript consumers can load WebXR declarations while retaining existing ambient types (#43).

## [0.1.20] - 2026-12-02

- Patch the compatible development process-launcher lock entry and retain installed argument-parser/child-process regressions (#40).

- Align the tokenless publication client, final main check and isolated npm configuration with the Schema release contract (#40).

## [0.1.19] - 2026-11-22

- Refresh npm dependencies and require patched glob traversal in coverage tooling.

## [0.1.18] - 2026-11-17

### Fixed

- Restore automatic schema-template npm publication and validate renewed trusted publishing with a sealed package inventory.

- **Changed**
  - Refreshed compatible @plasius/* lockfile resolutions to the latest published releases.
 - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.

- **Fixed**
  - Added exact-commit CI dispatch and disabled package-manager cache finalization in both hosted validation jobs.

- **Security**
  - Refreshed the lockfile to remove the vulnerable `c8`/`test-exclude` dependency chain.
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to reviewed CI.
  - Moved reviewed CI to explicit GitHub-hosted runners while retaining the same-repository pull-request guard.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.

## [0.1.17] - 2026-07-11

- **Added**
  - (none)

- **Changed**
  - Refreshed the runtime `@plasius/gpu-shared` dependency to `^1.0.13`.
  - Refreshed ESLint to `^10.7.0` and TypeScript to `^7.0.2`; the package's
    JavaScript runtime and browser-native public API remain unchanged.

- **Fixed**
  - (none)

- **Security**
  - Production dependency audit remains clean.

## [0.1.16] - 2026-07-01

- **Added**

- **Changed**
  - Updated the runtime `@plasius/gpu-shared` dependency baseline to
    `^1.0.2`.

- **Fixed**

- **Security**

## [0.1.15] - 2026-06-22

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.14] - 2026-06-22

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.11] - 2026-05-13

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.10] - 2026-05-13

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.9] - 2026-04-02

- **Added**
  - Contract tests that keep the demo on the public `@plasius/gpu-shared`
    browser import surface.

- **Changed**
  - Updated the README to describe the live 3D XR staging scene and visible
    capability state correctly.

- **Fixed**
  - Removed the demo's deep import of `@plasius/gpu-shared` internals in favor
    of an import-map-backed package import.

- **Security**

## [0.1.8] - 2026-03-23

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.7] - 2026-03-14

- **Added**
  - Added XR frame-rate capability helpers for current, supported, and
    updatable runtime targets.
  - Added XR performance hints that align immersive sessions with `render` /
    `dag` worker-budget metadata for adaptive performance.
  - Added XR manager methods and store state for observing and updating active
    session frame targets.
  - Added ADR, TDR, and design docs for XR adaptive-performance integration.

- **Changed**
  - Clarified README guidance for negotiated XR frame targets and worker-budget
    alignment.
  - Updated GitHub Actions workflows to run JavaScript actions on Node 24,
    refreshed core workflow action versions, and switched Codecov uploads to
    the Codecov CLI.

- **Fixed**

- **Security**

## [0.1.6] - 2026-03-04

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.2] - 2026-03-01

- **Added**
  - `lint`, `typecheck`, and security audit scripts for local and CI enforcement.

- **Changed**
  - CI now fails early on lint/typecheck/runtime dependency audit before build/test.

- **Fixed**
  - Pack-check regex cleanup to remove an unnecessary path escape.

- **Security**
  - Runtime dependency vulnerability checks are now enforced in CI.

## [0.1.1] - 2026-02-28

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.0] - 2026-02-11

- **Added**
  - Initial release.

- **Changed**

- **Fixed**

- **Security**
[0.1.1]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.1
[0.1.2]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.2
[0.1.6]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.6
[0.1.7]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.7
[0.1.8]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.11
[0.1.14]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.14
[0.1.15]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.15
[0.1.16]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.16
[0.1.17]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.17

[Unreleased]: https://github.com/Plasius-LTD/gpu-xr/compare/v0.1.21...HEAD
[0.1.18]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.18
[0.1.19]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.19
[0.1.20]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.20
[0.1.21]: https://github.com/Plasius-LTD/gpu-xr/releases/tag/v0.1.21
