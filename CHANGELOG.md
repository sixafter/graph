# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Date format: `YYYY-MM-DD`

---
## [Unreleased]

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security

---
## [0.16.1] - 2026-12-31

### Added
### Changed
- **debt:** Upgraded CI dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.16.0] - 2026-12-24

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.
- **debt:** Update copyright year in headers.

### Deprecated
### Removed
### Fixed
### Security
- **risk:** Specify full `go version` in [go.mod](go.mod).

---
## [0.15.0] - 2026-12-06

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.14.0] - 2026-08-22

### Added
### Changed
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.13.0] - 2026-08-22

### Added
### Changed
- **debt:** Upgraded to [Go 1.27](https://go.dev/doc/go1.27).
- **debt:** Upgraded dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.12.2] - 2026-07-12

### Added
### Changed
### Deprecated
- **debt:** Deprecated the use of `golang.org/x/exp/constraints`.

### Removed
### Fixed
### Security
- **debt:** Upgraded dependencies to their latest stable versions.

---
## [0.12.1] - 2026-01-16

### Added
### Changed
### Deprecated
### Removed
### Fixed
- **defect:** Fix `all` Make target.

### Security

---
## [0.12.0] - 2025-12-17

### Added
- **risk:** Added digital signature to release artifacts for integrity verification.

### Changed
### Deprecated
### Removed
### Fixed
### Security

---
## [0.11.0] - 2025-12-17

### Added
- **risk:** Added release and module verification make targets.

### Changed
- **debt:** Upgraded all dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.10.0] - 2025-11-07

### Added
### Changed
- **debt:** Upgraded all dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.9.0] - 2025-10-14

### Added
### Changed
- **debt:** Upgraded all dependencies to their latest stable versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.8.0] - 2025-09-01

### Added
### Changed
- **debt:** Upgraded all dependencies to their latest stable versions.
- **risk:** Updated copyright to reflect date range through present year.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.7.0] - 2025-08-14

### Added
### Changed
- **debt:** Updated to Go `1.25` to leverage the latest language features and performance improvements.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.6.0] - 2025-07-03

### Added
- **debt:** Upgraded all dependencies to the latest supported versions.

### Changed
### Deprecated
### Removed
### Fixed
### Security

---
## [0.5.0] - 2025-07-03

### Added
- **feature:** Added `FNV-1a` hash function for graph nodes.
- **feature:** Added `Sha256Hash` hash function for graph nodes.

### Changed
### Deprecated
### Removed
### Fixed
### Security

---
## [0.4.1] - 2025-07-01

### Added
### Changed
- **debt**: Upgraded all dependencies to the latest supported versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.4.0] - 2025-04-16

### Added
- **risk:** Added copyright notice to GitHub Actions workflows.
- **debt:** Organized badges in `README.md`.

### Changed
- **debt**: Upgraded all dependencies to the latest supported versions.

### Deprecated
### Removed
### Fixed
### Security

---
## [0.3.0] - 2025-02-13

### Added
### Changed
- **debt:** Upgraded to Go 1.24.
### Deprecated
### Removed
### Fixed
### Security

---
## [0.2.0] - 2024-12-29

### Added
- **feature:** Added graph metrics for:
  - Average Path Length
  - Brande's Betweenness Centrality
  - Closeness Centrality
  - Clustering Coefficient
  - Degree Centrality
  - Density
  - Diameter
  - Eigenvector Centrality
  - Global Clustering Coefficient
  - Modularity
  - PageRank
  - Transitivity

### Changed
### Deprecated
### Removed
### Fixed
### Security

---
## [0.1.0] - 2024-12-27

### Added
- **feature:** Initial commit.

### Changed
### Deprecated
### Removed
### Fixed
### Security

[Unreleased]: https://github.com/sixafter/graph/compare/v0.16.1...HEAD
[0.16.1]: https://github.com/sixafter/graph/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/sixafter/graph/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/sixafter/graph/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/sixafter/graph/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/sixafter/graph/compare/v0.12.2...v0.13.0
[0.12.2]: https://github.com/sixafter/graph/compare/v0.12.1...v0.12.2
[0.12.1]: https://github.com/sixafter/graph/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/sixafter/graph/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/sixafter/graph/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/sixafter/graph/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/sixafter/graph/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/sixafter/graph/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/sixafter/graph/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/sixafter/graph/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/sixafter/graph/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/sixafter/graph/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/sixafter/graph/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/sixafter/graph/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/sixafter/graph/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/sixafter/graph/compare/c13c255fffdeb319e99e86f5909e84edab8277b3...v0.1.0

[MUST]: https://datatracker.ietf.org/doc/html/rfc2119
[MUST NOT]: https://datatracker.ietf.org/doc/html/rfc2119
[SHOULD]: https://datatracker.ietf.org/doc/html/rfc2119
[SHOULD NOT]: https://datatracker.ietf.org/doc/html/rfc2119
[MAY]: https://datatracker.ietf.org/doc/html/rfc2119
[SHALL]: https://datatracker.ietf.org/doc/html/rfc2119
[SHALL NOT]: https://datatracker.ietf.org/doc/html/rfc2119
[REQUIRED]: https://datatracker.ietf.org/doc/html/rfc2119
[RECOMMENDED]: https://datatracker.ietf.org/doc/html/rfc2119
[NOT RECOMMENDED]: https://datatracker.ietf.org/doc/html/rfc2119
