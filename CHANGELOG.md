# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.3] - 2026-12-23

### Fixed

- auto-merge major Dependabot updates (#78)
- use org publisher and pin core dependency
- correct publisher name typo and repository URLs in package.json (#24)

### Changed

- deps-dev(deps-dev): bump mocha from 11.7.5 to 12.0.3 (#85)
- deps-dev(deps-dev): bump the dev-tools group across 1 directory with 5 updates (#81)
- deps-dev(deps-dev): bump webpack-cli from 6.0.1 to 7.3.3 (#86)
- deps-dev(deps-dev): bump glob from 14.0.6 to 15.0.8 (#84)
- bump @winccoa-tools-pack/npm-winccoa-core (#82)
- deps-dev(deps-dev): bump @vscode/test-electron from 2.5.2 to 4.0.0 (#83)
- deps-dev(deps-dev): bump @types/node (#80)
- add pull request activity labels (#79)
- deps-dev(deps-dev): bump fast-uri from 3.1.0 to 3.1.9 (#62)
- deps-dev(deps-dev): bump glob from 13.0.6 to 14.0.6 (#53)
- bump css-what and @vscode/vsce (#72)
- bump postcss from 8.5.8 to 8.5.35 in /webview (#48)
- bump source-map-js from 1.2.1 to 1.3.0 in /webview (#60)
- bump vite from 6.4.1 to 6.4.6 in /webview (#47)
- bump @babel/core from 7.29.0 to 7.29.19 in /webview (#68)
- deps-dev(deps-dev): bump typescript from 5.9.3 to 6.0.3 (#45)
- bump js-yaml from 4.1.1 to 4.3.3 (#73)
- bump linkify-it from 5.0.0 to 5.0.3 (#66)
- deps-dev(deps-dev): bump @vscode/test-cli (#70)
- bump uuid and @azure/identity (#64)
- deps-dev(deps-dev): bump brace-expansion from 1.1.12 to 1.1.22 (#59)
- deps-dev(deps-dev): bump undici from 7.22.0 to 7.30.5 (#57)
- deps-dev(deps-dev): bump qs from 6.15.0 to 6.17.2 (#54)
- deps-dev(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 (#52)
- deps-dev(deps-dev): bump the dev-tools group across 1 directory with 6 updates (#49)
- deps-dev(deps-dev): bump terser from 5.46.1 to 5.51.4 (#50)
- bump smol-toml and markdownlint-cli (#51)
- deps-dev(deps-dev): bump @types/node (#46)
- deps-dev(deps-dev): bump globals from 17.4.0 to 17.15.0 (#44)
- deps-dev(deps-dev): bump browserslist from 4.28.1 to 4.29.6 (#63)
- align .github with the template (workflows, rulesets, settings) (#42)

## [0.2.0] - 2026-03-22

### Added

- Auto-setup wizard on "Open DP Inspector": checks server status, installs via git clone + npm build + PMON manager registration
- `winccoa.dpInspector.setup` command — full server setup (clone → install → build → register)
- `winccoa.dpInspector.rebuild` command — pull latest changes and rebuild the server
- `winccoa.dpInspector.serverStatus` command — shows modal with install and progs entry status
- PMON live manager registration via `@winccoa-tools-pack/npm-winccoa-core` (no project restart needed)
- Fallback to direct progs file entry when PMON is unavailable
- Settings `winccoa.dpInspector.server.repoUrl` and `winccoa.dpInspector.server.branch` for custom server source
- `getCurrentProjectInfo()` helper using Project Admin API (`projectDir`, `id`, `version`)

## [0.1.0] - 2026-02-23

### Added

- Initial release: DP Inspector webview panel with live datapoint subscription
- WebSocket connection to dp-inspector-server on configurable host/port
- Wildcard DP search (`dpSearch` protocol)
- Subscribe/unsubscribe to datapoint elements
- Real-time value display and time-series charts
- Integration with WinCC OA Project Admin extension for project detection

## [Unreleased]
