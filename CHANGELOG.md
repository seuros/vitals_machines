# Changelog

## [0.6.1](https://github.com/seuros/vitals_machines/compare/vitals-machines-v0.6.0...vitals-machines-v0.6.1) (2026-12-16)


### Bug Fixes

* **deps:** require feedback-machines 0.8 ([496ce92](https://github.com/seuros/vitals_machines/commit/496ce9242972d444f3d1495e42e314b769e07417))

## [0.6.0](https://github.com/seuros/vitals_machines/compare/vitals-machines-v0.5.0...vitals-machines-v0.6.0) (2026-11-23)


### ⚠ BREAKING CHANGES

* **probe:** FormFactor gains Phone, FormFactorEvidence gains SystemProperty, and ThermalInfo gains the `android` field; all three are exhaustive.

### Features

* **probe:** Android probes ([b581677](https://github.com/seuros/vitals_machines/commit/b581677d7fec10bd5aefaad8d41290ef5c724933))

## [0.5.0](https://github.com/seuros/vitals_machines/compare/vitals-machines-v0.4.0...vitals-machines-v0.5.0) (2026-11-22)


### Features

* **probe:** ZFS pool probe with size, free space, capacity, health and read-only ([4e75fb4](https://github.com/seuros/vitals_machines/commit/4e75fb40623240554b48a2601f3c9d3343b27bb9))

## [0.4.0](https://github.com/seuros/vitals_machines/compare/vitals-machines-v0.3.0...vitals-machines-v0.4.0) (2026-11-21)


### ⚠ BREAKING CHANGES

* **probe:** native FreeBSD power, firmware, display and ACPI probes

### Features

* **probe:** native FreeBSD power, firmware, display and ACPI probes ([e651216](https://github.com/seuros/vitals_machines/commit/e6512167503b96353d0bf48d836d7a7800ec2800))

## [0.3.0](https://github.com/seuros/vitals_machines/compare/vitals-machines-v0.2.0...vitals-machines-v0.3.0) (2026-11-19)


### Features

* add Recovery::restored and Recovery::last_issued ([8f51983](https://github.com/seuros/vitals_machines/commit/8f51983a793c782316a99dce750169957c931291))

## [0.2.0](https://github.com/seuros/vitals_machines/compare/vitals-machines-v0.1.0...vitals-machines-v0.2.0) (2026-11-19)


### Features

* add Recovery::reset that keeps issuing fresh episodes ([b420350](https://github.com/seuros/vitals_machines/commit/b42035073ebba77f587337755a109e237a3687a3))

## 0.1.0 (2026-11-17)


### Features

* initial extraction ([522213f](https://github.com/seuros/vitals_machines/commit/522213fe80b08586e40760e48c6c8eb97f71acdf))
