# Changelog

## [2.2.2](https://github.com/gravity-ui/sdk/compare/v2.2.1...v2.2.2) (2026-12-23)


### Bug Fixes

* preserve HTTP status when the error payload omits it ([#40](https://github.com/gravity-ui/sdk/issues/40)) ([52f013a](https://github.com/gravity-ui/sdk/commit/52f013a9b4b9583dc4b47e56f998aef4c2e124cd))

## [2.2.1](https://github.com/gravity-ui/sdk/compare/v2.2.0...v2.2.1) (2026-12-19)


### Bug Fixes

* configure trusted publishing ([#38](https://github.com/gravity-ui/sdk/issues/38)) ([fa0ccdd](https://github.com/gravity-ui/sdk/commit/fa0ccddbdd72241ee62b9c6a0b5e6fd04641b934))

## [2.2.0](https://github.com/gravity-ui/sdk/compare/v2.1.1...v2.2.0) (2026-11-09)


### Features

* support streaming responses with the stream option ([#36](https://github.com/gravity-ui/sdk/issues/36)) ([5fbb66e](https://github.com/gravity-ui/sdk/commit/5fbb66eee000c0944999222c29203b2b53509970))

## [2.1.1](https://github.com/gravity-ui/sdk/compare/v2.1.0...v2.1.1) (2026-11-02)


### Bug Fixes

* correct CSRF retry, interceptors, cancellation and package entry points ([#33](https://github.com/gravity-ui/sdk/issues/33)) ([299bc1a](https://github.com/gravity-ui/sdk/commit/299bc1af1be4b97fb3b6769d2e4b7f33b68cf747))

## [2.1.0](https://github.com/gravity-ui/sdk/compare/v2.0.0...v2.1.0) (2026-04-24)


### Features

* add function for checking ACCOUNT_CHANGED and SESSION_EXPIRED codes ([#30](https://github.com/gravity-ui/sdk/issues/30)) ([a62b09c](https://github.com/gravity-ui/sdk/commit/a62b09c4e3af36c7cb439b7202e8a59173343eec))


### Bug Fixes

* correct return type annotation in isNeedResetError (AccountChanged -&gt; SessionExpired) ([#32](https://github.com/gravity-ui/sdk/issues/32)) ([40e4157](https://github.com/gravity-ui/sdk/commit/40e41576fe2383ddb39e2122cb14665ee5c7bccf))

## [2.0.0](https://github.com/gravity-ui/sdk/compare/v1.6.0...v2.0.0) (2025-05-06)


### ⚠ BREAKING CHANGES

* update ts version and build cjs and esm separatelly

### Features

* update ts version and build cjs and esm separatelly ([fa520fb](https://github.com/gravity-ui/sdk/commit/fa520fb0ebc7ef4a2d0921d41d29d974aa009af6))

## [1.6.0](https://github.com/gravity-ui/sdk/compare/v1.5.1...v1.6.0) (2025-02-21)


### Features

* added the ability to connect request interceptors ([#25](https://github.com/gravity-ui/sdk/issues/25)) ([7903aed](https://github.com/gravity-ui/sdk/commit/7903aed1833935f7f02b9139a3257aff7809f41a))

## [1.5.1](https://github.com/gravity-ui/sdk/compare/v1.5.0...v1.5.1) (2024-09-18)


### Bug Fixes

* @gravity-ui/axios-wrapper version bump ([#21](https://github.com/gravity-ui/sdk/issues/21)) ([fc73562](https://github.com/gravity-ui/sdk/commit/fc73562b2e4546a2658b771e4b900ddee73f043d))

## [1.5.0](https://github.com/gravity-ui/sdk/compare/v1.4.1...v1.5.0) (2024-08-22)


### Features

* adds an ability to change CSRF header name ([#17](https://github.com/gravity-ui/sdk/issues/17)) ([a390adb](https://github.com/gravity-ui/sdk/commit/a390adbb6fc59b10b236bb93c83fb340eb7fba6f))

## [1.4.1](https://github.com/gravity-ui/sdk/compare/v1.4.0...v1.4.1) (2024-07-16)


### Bug Fixes

* **CancellablePromise:** allSettled return type ([#15](https://github.com/gravity-ui/sdk/issues/15)) ([ea87568](https://github.com/gravity-ui/sdk/commit/ea875687230a93fb339f62bb4091f1f6009ba4e2))

## [1.4.0](https://github.com/gravity-ui/sdk/compare/v1.3.0...v1.4.0) (2024-07-10)


### Features

* **CancellablePromise:** add the allSettled static method ([#13](https://github.com/gravity-ui/sdk/issues/13)) ([478ee1a](https://github.com/gravity-ui/sdk/commit/478ee1aa68c7919cc78780d4cc1eba90bcfac634))

## [1.3.0](https://github.com/gravity-ui/sdk/compare/v1.2.1...v1.3.0) (2024-03-27)


### Features

* **main:** add support for updating CSRF token from header ([#11](https://github.com/gravity-ui/sdk/issues/11)) ([b1cca85](https://github.com/gravity-ui/sdk/commit/b1cca85f4835268d1a6e514264ba1d8461ee6f19))

## [1.2.1](https://github.com/gravity-ui/sdk/compare/v1.2.0...v1.2.1) (2024-02-16)


### Bug Fixes

* update peerDependency ([#9](https://github.com/gravity-ui/sdk/issues/9)) ([db8985e](https://github.com/gravity-ui/sdk/commit/db8985e20fdd62e98d7e11dd261606bf407c398f))

## [1.2.0](https://github.com/gravity-ui/sdk/compare/v1.1.0...v1.2.0) (2023-12-01)


### Features

* add decorator ([#6](https://github.com/gravity-ui/sdk/issues/6)) ([ad61830](https://github.com/gravity-ui/sdk/commit/ad618309b7eac4d2eb7cbe0c5f9e91d96b897614))

## [1.1.0](https://github.com/gravity-ui/sdk/compare/v1.0.0...v1.1.0) (2023-11-07)


### Features

* **main:** add option to update CSRF token ([#4](https://github.com/gravity-ui/sdk/issues/4)) ([e6fe8b6](https://github.com/gravity-ui/sdk/commit/e6fe8b629de4b57f8bc8f2f643ee4d8d08230b7f))

## 1.0.0 (2023-08-25)


### Features

* first version ([0f581bc](https://github.com/gravity-ui/sdk/commit/0f581bc08e1e1c6ba92731a12cd011c3a548e3b4))
