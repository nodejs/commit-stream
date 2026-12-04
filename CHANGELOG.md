## [3.0.7](https://github.com/nodejs/commit-stream/compare/v3.0.6...v3.0.7) (2026-12-04)

### Trivial Changes

* **deps-dev:** bump semantic-release from 25.0.9 to 26.0.1 ([#44](https://github.com/nodejs/commit-stream/issues/44)) ([a8d102a](https://github.com/nodejs/commit-stream/commit/a8d102adc1c816f811390a641b0757059106c75e))

## [3.0.6](https://github.com/nodejs/commit-stream/compare/v3.0.5...v3.0.6) (2026-12-01)

### Trivial Changes

* **deps-dev:** bump @types/node from 24.19.4 to 26.6.11 ([#43](https://github.com/nodejs/commit-stream/issues/43)) ([3acb4f9](https://github.com/nodejs/commit-stream/commit/3acb4f96a8b49b4c809a34346521e6b2f738d2dd))

## [3.0.5](https://github.com/nodejs/commit-stream/compare/v3.0.4...v3.0.5) (2026-11-28)

### Bug Fixes

* match green-button (#N) only on the summary line ([#42](https://github.com/nodejs/commit-stream/issues/42)) ([d011e37](https://github.com/nodejs/commit-stream/commit/d011e37d730f6ed770b42ee6ecf26efe0b24f3a1)), closes [#N](https://github.com/nodejs/commit-stream/issues/N) [#N](https://github.com/nodejs/commit-stream/issues/N) [#12](https://github.com/nodejs/commit-stream/issues/12) [#7](https://github.com/nodejs/commit-stream/issues/7)

## [3.0.4](https://github.com/nodejs/commit-stream/compare/v3.0.3...v3.0.4) (2026-11-20)

### Bug Fixes

* keep summary when it contains CVE-ID ([#41](https://github.com/nodejs/commit-stream/issues/41)) ([59b2bb5](https://github.com/nodejs/commit-stream/commit/59b2bb556cd024191e909be158046c98d679d890))

## [3.0.3](https://github.com/nodejs/commit-stream/compare/v3.0.2...v3.0.3) (2026-11-20)

### Bug Fixes

* require colon after PR/PR-URL in body lines ([#40](https://github.com/nodejs/commit-stream/issues/40)) ([8dc0a80](https://github.com/nodejs/commit-stream/commit/8dc0a80605db85f5f2f142aae20de955635b7725))

## [3.0.2](https://github.com/nodejs/commit-stream/compare/v3.0.1...v3.0.2) (2026-11-03)

### Bug Fixes

* recognize decorated commit headers ([#39](https://github.com/nodejs/commit-stream/issues/39)) ([4af8b86](https://github.com/nodejs/commit-stream/commit/4af8b86dc79203e2ebfca1f0368707cfb91a6cfe))

## [3.0.1](https://github.com/nodejs/commit-stream/compare/v3.0.0...v3.0.1) (2026-11-02)

### Bug Fixes

* pass parse errors to transform callback instead of throwing ([#38](https://github.com/nodejs/commit-stream/issues/38)) ([f0d2a32](https://github.com/nodejs/commit-stream/commit/f0d2a329101ce1134a85208d4ee5c8c13ed68ffc))

## [3.0.0](https://github.com/nodejs/commit-stream/compare/v2.2.7...v3.0.0) (2026-11-02)

### ⚠ BREAKING CHANGES

* package exports restrict imports to the package root

### Features

* add types and exports; modernise tests ([#37](https://github.com/nodejs/commit-stream/issues/37)) ([0ab5289](https://github.com/nodejs/commit-stream/commit/0ab5289388059ad6ab4f5a535b7d823ae84ae2a0))

## [2.2.7](https://github.com/nodejs/commit-stream/compare/v2.2.6...v2.2.7) (2026-11-02)

### Trivial Changes

* remove split2 ([#36](https://github.com/nodejs/commit-stream/issues/36)) ([d67bff9](https://github.com/nodejs/commit-stream/commit/d67bff9c8c520db7d8a76d7e729239f12a1f57c0))

## [2.2.6](https://github.com/nodejs/commit-stream/compare/v2.2.5...v2.2.6) (2026-11-02)

### Trivial Changes

* **deps:** remove plugins bundled with semantic-release ([#34](https://github.com/nodejs/commit-stream/issues/34)) ([06f60dc](https://github.com/nodejs/commit-stream/commit/06f60dc4361d6fa77b9ac924737a030bdeae8f09))

## [2.2.5](https://github.com/nodejs/commit-stream/compare/v2.2.4...v2.2.5) (2026-11-02)

### Trivial Changes

* remove readable-stream ([#35](https://github.com/nodejs/commit-stream/issues/35)) ([a26c5f2](https://github.com/nodejs/commit-stream/commit/a26c5f2aca82ae06aa4b1679b957e0dfa577020c))

## [2.2.4](https://github.com/nodejs/commit-stream/compare/v2.2.3...v2.2.4) (2026-11-02)

### Trivial Changes

* **ci:** drop old Node.js release lines ([#32](https://github.com/nodejs/commit-stream/issues/32)) ([c7cb219](https://github.com/nodejs/commit-stream/commit/c7cb21921ffd583312552ee40951224af2e57c91))

## [2.2.3](https://github.com/nodejs/commit-stream/compare/v2.2.2...v2.2.3) (2026-11-02)

### Trivial Changes

* **deps:** remove through2 and bl ([#31](https://github.com/nodejs/commit-stream/issues/31)) ([6b16a9e](https://github.com/nodejs/commit-stream/commit/6b16a9e3bf4eee0d21edcef4b489d245b949f991))

## [2.2.2](https://github.com/nodejs/commit-stream/compare/v2.2.1...v2.2.2) (2026-11-02)

### Trivial Changes

* replace strip-ansi with util.stripVTControlCharacters ([#25](https://github.com/nodejs/commit-stream/issues/25)) ([629f38c](https://github.com/nodejs/commit-stream/commit/629f38c439a9c9f72a22ba7842464dbfa98c640a))

## [2.2.1](https://github.com/nodejs/commit-stream/compare/v2.2.0...v2.2.1) (2026-11-02)

### Bug Fixes

* accept CVE IDs with 4 or more sequence digits ([0888618](https://github.com/nodejs/commit-stream/commit/088861884642d6019d5174a39d536b5d57479cae))

### Tests

* migrate from tape to node test runner ([#24](https://github.com/nodejs/commit-stream/issues/24)) ([e851881](https://github.com/nodejs/commit-stream/commit/e85188170ae20deea426a4843b9807147c1dd373))

### Trivial Changes

* **ci:** setup oidc releases, update dependabot config ([#27](https://github.com/nodejs/commit-stream/issues/27)) ([c5b5780](https://github.com/nodejs/commit-stream/commit/c5b578013335ea18bf8582249f9bd0497c66b2f4))
* downgrade broken changelog maker ([#22](https://github.com/nodejs/commit-stream/issues/22)) ([09a279b](https://github.com/nodejs/commit-stream/commit/09a279b94c163400a735e2f909aa7c731caafee2))

## [2.2.0](https://github.com/nodejs/commit-stream/compare/v2.1.0...v2.2.0) (2024-11-27)

### Features

* add cveId support ([6c82ccd](https://github.com/nodejs/commit-stream/commit/6c82ccd24e44167433126ba2bf4e95c8c4f41297))

### Bug Fixes

* add permissions: write to create release action ([776bc30](https://github.com/nodejs/commit-stream/commit/776bc302aebaef471870b56586572225325af238))

### Tests

* add CVE-ID test ([0748578](https://github.com/nodejs/commit-stream/commit/0748578e475534d96be8e4b9f306f5d84c7e383a))
* fix sha cve id pr ([670b4ab](https://github.com/nodejs/commit-stream/commit/670b4abd056ca4099e8dcb02d31504a857db991c))

## [2.1.0](https://github.com/rvagg/commit-stream/compare/v2.0.1...v2.1.0) (2023-05-16)


### Features

* add support for green-button merges ([9e87160](https://github.com/rvagg/commit-stream/commit/9e87160f261d67ea0a3a6c4a02136b5c50ecfa42))

## [2.0.1](https://github.com/rvagg/commit-stream/compare/v2.0.0...v2.0.1) (2023-04-04)


### Trivial Changes

* **deps:** bump actions/setup-node from 3.5.1 to 3.6.0 ([d4c0cac](https://github.com/rvagg/commit-stream/commit/d4c0cacb25482c5e16523fab70ec90b30fde42d9))

## [2.0.0](https://github.com/rvagg/commit-stream/compare/v1.0.2...v2.0.0) (2023-04-04)


### ⚠ BREAKING CHANGES

* refactor, format, and update

### Features

* refactor, format, and update ([4fbc36a](https://github.com/rvagg/commit-stream/commit/4fbc36ae62345b86d6573786d05c50e880a1ff45))


### Bug Fixes

* check for and handle process erorrs ([f3db5f7](https://github.com/rvagg/commit-stream/commit/f3db5f7bea4c115d2057e1f4920b59d061d48339))
* full-depth checkout to make tests work ([2c69ecd](https://github.com/rvagg/commit-stream/commit/2c69ecd878de30273c3b8c31df5d84f1bcd6f7d5))
* release from main, not master ([2f458df](https://github.com/rvagg/commit-stream/commit/2f458dfd0eb330b66b2f8b4f83fe2b3176fe5e52))
* use pipeline to catch errors ([090d127](https://github.com/rvagg/commit-stream/commit/090d127f5238d67de258b90e03fd2402c270aabb))


### Trivial Changes

* **ci:** add auto-release ([5ca9a54](https://github.com/rvagg/commit-stream/commit/5ca9a5436f19e85a2dcbbf16305e970521171dc8))
* update strip-ansi to 6.x ([#5](https://github.com/rvagg/commit-stream/issues/5)) ([b232087](https://github.com/rvagg/commit-stream/commit/b23208796d7e3fd08b36f6106aa7f027aa827137))
