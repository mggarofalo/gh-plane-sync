# Changelog

## [1.0.1](https://github.com/mggarofalo/gh-plane-sync/compare/v1.0.0...v1.0.1) (2026-12-31)


### Bug Fixes

* **deps:** update module modernc.org/sqlite to v1.64.0 ([#18](https://github.com/mggarofalo/gh-plane-sync/issues/18)) ([7cabb8a](https://github.com/mggarofalo/gh-plane-sync/commit/7cabb8ab51f166881d205720a206dca4175b84bf))

## 1.0.0 (2026-03-17)


### Features

* **config:** add sync interval and convert to long-running daemon ([#6](https://github.com/mggarofalo/gh-plane-sync/issues/6)) ([2b2e992](https://github.com/mggarofalo/gh-plane-sync/commit/2b2e9925442df4c2b3804fa5f9d60f41a3470c5b))
* **config:** implement YAML config parsing and CLI flags ([#3](https://github.com/mggarofalo/gh-plane-sync/issues/3)) ([c222664](https://github.com/mggarofalo/gh-plane-sync/commit/c222664b99d8fe60a9137c674a52fa75cc7492b0))
* **log:** add structured JSON logging with dry-run support ([#2](https://github.com/mggarofalo/gh-plane-sync/issues/2)) ([428f35b](https://github.com/mggarofalo/gh-plane-sync/commit/428f35bc595df2029349f69a1fda88ae220dd85f))
* **store:** SQLite mapping store for issue and comment sync ([#4](https://github.com/mggarofalo/gh-plane-sync/issues/4)) ([7ad9556](https://github.com/mggarofalo/gh-plane-sync/commit/7ad9556b7004a9f5b4667b9c2ffa9da4a468a3d3))
* **sync:** GitHub -&gt; Plane comment sync (one-way) ([#8](https://github.com/mggarofalo/gh-plane-sync/issues/8)) ([a7fb0bd](https://github.com/mggarofalo/gh-plane-sync/commit/a7fb0bdb2ca1437bc16be9559af4e25d641c2adc))
* **sync:** implement GitHub-&gt;Plane initial issue sync ([#7](https://github.com/mggarofalo/gh-plane-sync/issues/7)) ([7e8c68a](https://github.com/mggarofalo/gh-plane-sync/commit/7e8c68a36985433e323e9ce4526cd77a7e6f1283))
* **sync:** Plane -&gt; GitHub state sync (close loop) ([#9](https://github.com/mggarofalo/gh-plane-sync/issues/9)) ([4df886a](https://github.com/mggarofalo/gh-plane-sync/commit/4df886a64deb386b2b356ca3ec200eeab3d49890))
