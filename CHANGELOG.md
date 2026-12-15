# Changelog

Notable changes to `go-itchio`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-15

### Changed

- Dependencies updated (go-httpkit v0.3.3).

## [0.1.1] - 2026-11-21

### Fixed

- An empty or dot-segment id is refused before it reaches the API path.
- `DownloadURL` ignores the caller's redirect policy, resolves a relative `Location` and refuses an https downgrade.
- `ValidPage` rejects the `www` host, matching `ParsePageURL`.

## [0.1.0] - 2026-11-08

### Added

- `Client` over the itch.io server-side API with the user's own key: `Me`, `SearchGames`, `Uploads` and
  `DownloadURL`, with answers capped at 16 MiB and cross-origin redirects refused.
- `ErrNeedsKey` and `ErrBadKey`, so a caller tells a missing key from one itch.io rejected, including its HTTP 200
  answers carrying an `invalid key` error.
- Page helpers `ValidPage`, `PageURL` and `ParsePageURL` for `<user>.itch.io/<game>` page ids.

[Unreleased]: https://github.com/Rethunk-Tech/go-itchio/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/Rethunk-Tech/go-itchio/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Rethunk-Tech/go-itchio/releases/tag/v0.1.0
