# Changelog

## [0.5.4](https://github.com/Project-Colony/Grape/compare/v0.5.3...v0.5.4) (2026-12-31)


### Fixes

* **deps:** bump lofty to 0.26 and global-hotkey to 0.11 ([#94](https://github.com/Project-Colony/Grape/issues/94)) ([a3fc069](https://github.com/Project-Colony/Grape/commit/a3fc069cd3c630e19106862144dbd568e64f6383))
* **deps:** update zbus and zvariant for three security advisories ([#91](https://github.com/Project-Colony/Grape/issues/91)) ([3594413](https://github.com/Project-Colony/Grape/commit/35944137f026b26d270672e06fe49c3df9a4900c))

## [0.5.3](https://github.com/Project-Colony/Grape/compare/v0.5.2...v0.5.3) (2026-12-23)


### Fixes

* **deps:** bump the cargo-minor group across 1 directory with 65 updates ([#84](https://github.com/Project-Colony/Grape/issues/84)) ([2ab279a](https://github.com/Project-Colony/Grape/commit/2ab279a1afa55e345802f026d31ecb964426e958))
* **deps:** update serde_json to 1.0.157 and replace yanked crates ([#80](https://github.com/Project-Colony/Grape/issues/80)) ([03971d8](https://github.com/Project-Colony/Grape/commit/03971d89518346b10aa9af89071962cefea2d9b8))
* **deps:** update tray-icon to 0.27 ([#81](https://github.com/Project-Colony/Grape/issues/81)) ([a093dc9](https://github.com/Project-Colony/Grape/commit/a093dc9f3db4b25af0d14c593d2788805c47e46c))

## [0.5.2](https://github.com/Project-Colony/Grape/compare/v0.5.1...v0.5.2) (2026-11-24)


### Fixes

* **deps:** update dependencies and Rust to 1.100 and fix the open security advisories ([#69](https://github.com/Project-Colony/Grape/issues/69)) ([3093bf3](https://github.com/Project-Colony/Grape/commit/3093bf350d558d3457adddc62d7e3b2269d4eec6))

## [0.5.1](https://github.com/Project-Colony/Grape/compare/v0.5.0...v0.5.1) (2026-11-09)


### Fixes

* **deps:** update dependencies and Rust to 1.99 and fix the open security advisories ([#60](https://github.com/Project-Colony/Grape/issues/60)) ([962c8e4](https://github.com/Project-Colony/Grape/commit/962c8e43e470bb56fb32a3644886d1d4257bab74))

## [0.5.0](https://github.com/Project-Colony/Grape/compare/v0.4.1...v0.5.0) (2026-10-14)


### Features

* follow the system language with an English fallback, use the Colony typography and dyslexia font everywhere, and rebuild Preferences on the Colony design system ([#46](https://github.com/Project-Colony/Grape/issues/46)) ([b294203](https://github.com/Project-Colony/Grape/commit/b294203e43f4528b99fad6fa7f8acb1bd229d251))


### Fixes

* **cache:** clear only Grape's own cache files, never the folder a custom cache path points at ([#35](https://github.com/Project-Colony/Grape/issues/35)) ([7389d65](https://github.com/Project-Colony/Grape/commit/7389d65830dec5b54c8752999329d8eda22302d0))
* keep preferences and listening history in separate folders, keep using the old files when a copy fails, and remove the settings that did nothing ([#44](https://github.com/Project-Colony/Grape/issues/44)) ([08b670d](https://github.com/Project-Colony/Grape/commit/08b670d2548d2c2fb95aed4c000546422e82b47e))
* scale the player controls and text fields with the text size, and keep upgraded text sizes near their old size ([#50](https://github.com/Project-Colony/Grape/issues/50)) ([0c3f368](https://github.com/Project-Colony/Grape/commit/0c3f368b29c88d7932e7eeb6e241ab442926bbfe))
* **windows:** open without a console window and show the Grape icon ([#38](https://github.com/Project-Colony/Grape/issues/38)) ([98bc703](https://github.com/Project-Colony/Grape/commit/98bc703afdc0ecae9d5506e1d457669b5d53b1c2))


### Documentation

* say what CI and the release workflow really do ([#32](https://github.com/Project-Colony/Grape/issues/32)) ([f51c383](https://github.com/Project-Colony/Grape/commit/f51c3835351ffd2c78027aed4e2417d8e8ebdc3e))

## [0.4.1](https://github.com/Project-Colony/Grape/compare/v0.4.0...v0.4.1) (2026-10-08)


### Bug Fixes

* **deps:** update rustls to 0.23.45 (RUSTSEC-2026-0285) ([#29](https://github.com/Project-Colony/Grape/issues/29)) ([5eb1cf1](https://github.com/Project-Colony/Grape/commit/5eb1cf159c7171964f81fd04d79e12d660e96c55))

## [0.4.0](https://github.com/Project-Colony/Grape/compare/v0.3.2...v0.4.0) (2026-09-19)


### Features

* **media:** integrate native Linux and Windows controls ([#24](https://github.com/Project-Colony/Grape/issues/24)) ([e4c6af5](https://github.com/Project-Colony/Grape/commit/e4c6af574f4dec1555d3ff449204431c589222fd))

## [0.3.2](https://github.com/Project-Colony/Grape/compare/v0.3.1...v0.3.2) (2026-09-02)


### Bug Fixes

* **release:** keep the release drafted until every platform has uploaded ([#20](https://github.com/Project-Colony/Grape/issues/20)) ([7c3f010](https://github.com/Project-Colony/Grape/commit/7c3f0107d07b662f001e79b30ccb7cdd09a639cb))

## [0.3.1](https://github.com/Project-Colony/Grape/compare/v0.3.0...v0.3.1) (2026-09-02)


### Bug Fixes

* **release:** tell gh which repository, or the release publishes empty ([#18](https://github.com/Project-Colony/Grape/issues/18)) ([48f370e](https://github.com/Project-Colony/Grape/commit/48f370ef8f8223b07e2cc73e65130d6c71e6fe14))

## [0.3.0](https://github.com/Project-Colony/Grape/compare/v0.2.2...v0.3.0) (2026-08-31)


### Features

* bring Grape into line with Project Colony's shared design system and conventions ([4b1618f](https://github.com/Project-Colony/Grape/commit/4b1618f90198b6055d9f1822a7916905e535b60b))
* **cache:** move the library cache out of the user's music folder ([94578e8](https://github.com/Project-Colony/Grape/commit/94578e851737dd414bee511af85efc837d8776b5))
* **colony:** draw the preferences page the way every Colony program draws it ([606acb8](https://github.com/Project-Colony/Grape/commit/606acb85b66d7d5c0ebed888677ae1a291f9def1))
* **colony:** move onto the Colony filesystem layout, with a migration ([6f4707b](https://github.com/Project-Colony/Grape/commit/6f4707b47c1b0841925a85c0a1e400b8d0c615f5))
* **colony:** shared toggles, the theme toast, and the accessibility font ([2b259a2](https://github.com/Project-Colony/Grape/commit/2b259a293fca201f9ae4c92dd96dbde29d05ee68))
* **colony:** take the theme, the accents and the picker from colony-ui ([a5f860f](https://github.com/Project-Colony/Grape/commit/a5f860f70bd9ff4674e27f202431daed6099e4cd))


### Bug Fixes

* **metadata:** namespace overrides by library, and stop the suite writing to $HOME ([eabb989](https://github.com/Project-Colony/Grape/commit/eabb9893079daee7036fb3378ee80b79821e0192))
* **metadata:** stop "Clear cache" from deleting the user's own album edits ([7344e20](https://github.com/Project-Colony/Grape/commit/7344e2001ce52e82f96329e0fabb9e01af2e21da))

## [0.2.2](https://github.com/Project-Colony/Grape/compare/v0.2.1...v0.2.2) (2026-08-31)


### Bug Fixes

* **audio,tray:** repair four defects found reviewing the upgrade ([62e77d9](https://github.com/Project-Colony/Grape/commit/62e77d9adb9d27dcf868929879e225fe5aa93dc9))
* **deps:** upgrade every dependency to latest and clear 15 of 16 advisories ([eff6b73](https://github.com/Project-Colony/Grape/commit/eff6b734ede664840d379f75ffd72ac0122a29b6))
* **tray:** use ksni on Linux so enabling the tray stops aborting the process ([11429c9](https://github.com/Project-Colony/Grape/commit/11429c9c970738c74a4b83bb90e51e01aaaea0db))
* upgrade every dependency, clear all 16 advisories, and stop the Linux tray aborting the app ([d026413](https://github.com/Project-Colony/Grape/commit/d0264138b20dd3bd9ad324d36e14c86a31d88cb6))

## [0.2.1](https://github.com/Project-Colony/Grape/compare/v0.2.0...v0.2.1) (2026-08-01)


### Bug Fixes

* **ci:** tell gh which repository to upload the signatures to ([#7](https://github.com/Project-Colony/Grape/issues/7)) ([9882f53](https://github.com/Project-Colony/Grape/commit/9882f5386342fdd4b7154cdd099db8f1d20a4b64))

## [0.2.0](https://github.com/Project-Colony/Grape/compare/v0.1.5...v0.2.0) (2026-08-01)


### Features

* **ci:** sign release assets with the Project-Colony org key ([e5fdf9f](https://github.com/Project-Colony/Grape/commit/e5fdf9f1c736b2945becde1b1b39ced52d6974de))
* declare signed releases in the manifest ([72be1da](https://github.com/Project-Colony/Grape/commit/72be1daa3ed909ebcd50fcc23d87a60001698be3))

## [0.1.5](https://github.com/Project-Colony/Grape/releases/tag/v0.1.5) (2026-04-18)

Initial tracked release. Earlier versions (v0.1.0 → v0.1.4) were published via
per-push automated tagging and predate this changelog.

Future entries are generated automatically by
[release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/).
