# Changelog

## Unreleased
- OpenDXP 1.x support (`opendxp` branch): composer type `opendxp-bundle`, `extra.opendxp`, `AbstractOpenDxpBundle`, `OpenDxp\` classes, bundle config moved to `Resources/config/opendxp/`, attribute routing. Pimcore is no longer supported on this branch.
- The bundle version comes from Composer via `PackageVersionTrait`.
- Fix: every stamp gets a random part (`pchc_rand`), so forms sent from the same IP within the same minute no longer share one stamp and fail with `pchc.invalid.try-again`. Stamps without `pchc_rand` are still accepted.
- Fix: ajax forms (`.pchc-form-ajax`) fetch their stamp on submit again; the previous version only did this for `.js-elhc-form-ajax` and called an undefined `elementsHashCash`.

## v1.0.0
- Initial creation for Pimcore 10
- Create Readme