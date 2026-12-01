# Changelog

All notable changes are listed here, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/) and the project uses [Semantic Versioning](https://semver.org/). Entries before 1.2.1 were written from the commit history when this file was added.

## [Unreleased]

## [1.2.1] - 2026-12-01

No change to the library; this release updates the package page on nuget.org.

### Changed
- The README has a Support section with links to GitHub Sponsors and Buy Me a Coffee.

## [1.2.0] - 2026-11-19

### Added
- A `net11.0` build alongside `net10.0`. From .NET 11 the `Microsoft.Extensions` abstractions are part of the shared framework, so only the `net10.0` build depends on those packages.

## [1.1.0] - 2026-10-26

### Changed
- Parser faults are contained, login times out, pending lines are bounded and the IAC byte is rejected.
- `Unknown()` helper, and `NotNullWhen` on the `Try` methods.
- The packed README shows the icon on nuget.org.

## [1.0.0] - 2026-10-15

First release: the cross-platform FICS client split out of MyChess, with framing, typed message parsing, style-12 boards and an optional pluggable timeseal codec.
