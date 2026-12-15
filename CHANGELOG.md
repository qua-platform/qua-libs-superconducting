## [Unreleased]

### Fixed

- Nightly smoke test: add an `x180_Square` operation to the fake QUAM so the continuous dynamical decoupling node builds, list node 40 as needing the node 35 confusion matrix, and update the expected 26c error text for quam-builder v0.9.0.

## [2026-12-15]

### Added

- Pulsed and continuous dynamical decoupling nodes (**06c** / **06d**), **40_cz_unitary_MEADD**, and supporting `calibration_utils` / tests from `qua-platform/qua-libs` main (`151494a8`).

### Changed

- Sync superconducting calibrations from `qua-platform/qua-libs` through `151494a8`; re-applied `qua_libs_core.telemetry` on Qualibration nodes after upstream copy.
- Pin `quam-builder` to git tag **v0.9.0** (LRU components moved upstream); workspace `override-dependencies` aligned.
- Lock `qua-libs-core` at 0.5.4, which requires `uptrace>=1.28.1`. This keeps the upgrade job from falling back to an old `uptrace` that fails to import with the current OpenTelemetry SDK.

### Removed

- Legacy `dynamical_decoupling` calibration utils and **06c_dynamical_decoupling** node (replaced by pulsed/continuous DD stack).
- Local `quam_config/lru_components.py` (use `quam-builder` v0.9.0 LRU types).

## [2026-12-09]

### Added

- Microwave **f-LRU** calibration nodes **26a** / **26c**, **27** driveline crosstalk matrix, and LRU/crosstalk `calibration_utils` and tests from `qua-platform/qua-libs` main (`3f36d18c`).

### Changed

- Sync superconducting calibrations from `qua-platform/qua-libs` through `3f36d18c`; re-applied `qua_libs_core.telemetry` on Qualibration nodes after upstream copy.
- Pin `qua-libs-core` to `>=0.5.2,<0.6` in the workspace, the calibration package, and the intro-to-QUAlibrate tutorial.
- Pin `quam-builder` to git tag `v0.7.0` in the calibration package (upstream LRU stack); workspace `override-dependencies` keeps `qualibration-libs` on the same tag.

### Fixed

- List LRU nodes **26a** / **26c** in nightly smoke `known_broken.txt` with their expected hardware-free QUAM errors.

## [2026-11-13]

### Added

- Shared **1Q/2Q RB** utilities (`calibration_utils/common_utils/rb/`), RB node updates (11a/11b, 37a/37b), and pytest coverage from `qua-platform/qua-libs` main (`84edacd3`).
- G/e/f confusion matrix support in **15_iq_blobs_gef** (`08dd3372`).
- Readout calibration nodes **23c–23f** (depletion validation, optimal integration weights, DRACHMA zeta/kappa) and supporting `calibration_utils` from `qua-platform/qua-libs` main (`878b2a8d`).
- Nightly smoke test that builds every superconducting calibration node's QUA program and hardware config on a hardware-free QUAM. Nodes that need prior calibration data are listed in `smoke_tests/known_broken.txt` with the error each is expected to raise; a different error, or a listed node that now builds, fails the job.

### Changed

- Sync superconducting calibrations from `qua-platform/qua-libs` through `84edacd3`; re-applied `qua_libs_core.telemetry` on Qualibration nodes after upstream copy.
- Pin `qua-libs-core` to `>=0.5.1,<0.6` in the workspace, the calibration package, and the intro-to-QUAlibrate tutorial. Pin `quam-builder` to git tag `v0.6.0` in the calibration package only; the tutorial's `quam-builder` dependency stays an unpinned git URL.
- Route daily work through `develop` and require a changelog on merges to `main`.

### Fixed

- Repair telemetry hook placement and run black on calibration nodes so CI formatting passes.
- Fix `uv sync --upgrade` failing on quam-builder and IBM build dependencies.

## [2026-09-25]

### Added

- Instrument QCA scripts and Qualibrate nodes with `qua_libs_core.telemetry`.
- Pin `qua-libs-core` to PyPI `>=0.3.0,<0.4`.
- `develop` integration branch, CI on `develop` and `main`, and a changelog check on merges to `main`.