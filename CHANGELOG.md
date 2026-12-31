# Changelog

## [2.0.0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/compare/v1.2.3...v2.0.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* **deps:** requires rafalmasiarek/dashboard-kit ^7.0 and PHP ^8.3.

### Bug Fixes

* rename includes to footer_includes in README.yml ([#18](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/issues/18)) ([439a2ce](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/439a2ce2dee9ae9a86c81beec0dbb9a467727693))
* **schema:** import AuthKit SchemaProviderInterface from its actual namespace ([c18f43e](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/c18f43eb4691f04c9fd7c3835bdb5ae41526dc21))


### Miscellaneous Chores

* **deps:** bump actions/checkout from 4 to 7 ([dae8786](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/dae8786d99a09eabdc77204548c44e9f7530011e))
* **deps:** bump actions/checkout from 4 to 7 ([c68993b](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/c68993b7f48be0d4fc3e14b7b056f0c939d66769))
* **deps:** bump stefanzweifel/git-auto-commit-action from 5 to 7 ([dea4cc1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/dea4cc15475d1884bf968638673825e05734935f))
* **deps:** bump stefanzweifel/git-auto-commit-action from 5 to 7 ([ac4f881](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/ac4f881ee86e3a3912cd68108da48be5718c85a2))


### Build System

* **deps:** require dashboard-kit 7 and PHP 8.3 ([381e5cd](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/381e5cd0e0fc9903cb3519ea52f12683183b9a18))

## [1.2.3](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/compare/v1.2.2...v1.2.3) (2026-11-01)


### Miscellaneous Chores

* **deps:** accept any dashboard-kit &gt;=5.0, not just the current major ([#15](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/issues/15)) ([093741c](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/093741c47db836aef064c4a641d1da079f17245e))

## [1.2.2](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/compare/v1.2.1...v1.2.2) (2026-10-05)


### Bug Fixes

* **clock:** follow dashboard-kit's Util to Utils namespace move ([#12](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/issues/12)) ([6ce2048](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/6ce2048ecf753cb0975efa9997bedb0e8e2eb800))

## [1.2.1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/compare/v1.2.0...v1.2.1) (2026-10-05)


### Bug Fixes

* **clock:** type-hint TaskContext::$clock as ClockInterface ([#10](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/issues/10)) ([8180d42](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/8180d426d4a4844346dc6338a24a67f0deaaff2b))

## [1.2.0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/compare/v1.1.0...v1.2.0) (2026-10-05)


### Features

* **model:** migrate PdoStateStore CRUD onto dashboard-kit's Model ([#7](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/issues/7)) ([63c6cc5](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/63c6cc5c8d4a765070e36c2c9deb0cc9b549739c))

## [1.1.0](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/compare/v1.0.1...v1.1.0) (2026-09-15)


### Features

* add OutputPolicyInterface for normalized, standardized task results ([95a7b11](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/95a7b11ae97d71172389e33d6c72ea75180bda0f))
* add OutputPolicyInterface for normalized, standardized task results ([52055d5](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/52055d5fcc1d5bd75341e0117f3ec56a50791912))

## [1.0.1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/compare/v1.0.0...v1.0.1) (2026-09-13)


### Miscellaneous Chores

* bootstrap release-please manifest ([e344d8a](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/e344d8a534d29ce2fe617fae31002f65f30011fc))
* set Change License to BUSL-1.1 (perpetual, no MIT conversion) ([7c2b73f](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/7c2b73f96625eac067dee5b0609b63423a99eae7))
* set release-please manifest to 1.0.0 ([c70e03f](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/c70e03f58a83f0a647927c2561aa986a634059ab))
* sync shared config ([#1](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/issues/1)) ([e51a28b](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/e51a28b3402c64bdbf0cb52698364dff3aa9c5fb))
* sync shared config ([#2](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/issues/2)) ([780a603](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/780a603d2aeee1f01701a20f5a49d694055f10b9))
* sync shared config ([#4](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/issues/4)) ([9a9938b](https://github.com/rafalmasiarek/php-dashboard-kit-addon-scheduler/commit/9a9938b4763fdd7913dd388f26bb12ba4bc53188))
