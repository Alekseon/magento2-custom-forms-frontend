# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed
### Fixed
### Added
### Removed

## [100.2.5] - 2026-12-22
### Fixed
- PHP 8.5 compatibility: null is no longer used as an array offset for fields without `frontend_input_block` and for an empty select value ([#5](https://github.com/Alekseon/magento2-custom-forms-frontend/pull/5))

## [100.2.4] - 2026-12-01
### Changed
### Fixed
### Added
- field width CSS class on field wrapper: `field-width-25`, `field-width-50`, `field-width-75`, `field-width-100`
- Luma grid styles for field widths ("Frontend View" in Alekseon_WidgetForms)
### Removed
- margins of Static Text, Static Heading and CMS Block content (`.form-content-*`), spacing comes from the fields grid

## [100.2.3] - 2026-11-23
### Fixed
- Luma styles for Static Text, Static Heading and CMS Block field types

## [100.2.0]
### Changed
### Fixed
- XSS: field container class (built from field identifier) is now escaped in templates and sanitized in `getContainerClass()`
- `data-validate` attribute is now quoted and escaped in field templates
### Added
- Static Text, Static Heading and CMS Block field types
- static field types have no frontend label and cannot be required
### Removed
- `FieldsetModifier` observer, label and is required are handled by CustomFormsBuilder

## [100.1.12] - 2026-05-15
### Added
- New attribute data-msg-required for radio button and checkbox

## [100.1.11] - 2026-02-15
### Added
- Clickable images

## [100.1.10] - 2026-02-19
### Changed
- use frontend notes for fields

## [100.1.9] - 2025-12-02
### Added
- check field visibility before display

## [100.1.8] - 2025-11-17
### Fixed
- hide field label for hidden field types

## [100.1.7] - 2025-02-12
### ### Changed
- Move note block inside control div (https://github.com/Alekseon/magento2-custom-forms-builder/issues/19)

## [100.1.6] - 2024-12-19
### Added
- getEmptyOptionLabel method for select (it has empty value, but it can be changed by plugin)

## [100.1.5] - 2024-11-28
### Added
- frontendBlock for date field

## [100.1.4] - 2024-11-17
### Added
- changes for postal code validator
### Removed
- removed file inputs validators (moved to Alekseon_CusetomFormsBuidler) 

## [100.1.3] - 2024-06-06
### Fixed
- Fix validation-mixin (https://github.com/Alekseon/magento2-custom-forms-frontend/pull/1)

## [100.1.2] - 2023-12-03
### Added
- Image file frontend validation

## [100.1.1] - 2023-10-06
### Changed
- getLabelAllowedTags method, to allow a tags - to allow tag <a href> in labels, for case with link to 'agreements'

## [100.1.0] - 2023-06-21
### Changed
- frontend inputs moved from Alekseon_WidgetForms to Alekseon_CustonFormsFrontend
- form label moved to separated template
### Added
- container classes for div elements 

## [100.0.7] - 2023-05-15
### Fixed
- fix for invalid argument type error (https://github.com/Alekseon/magento2-widget-forms/issues/18)

## [100.0.6] - 2023-05-06
### Fixed
- fixed error: explode(): Passing null to parameter

## [100.0.5] - 2023-05-06
### Added
- code quality improvements
- github action
- introduced strict_types

## [100.0.4] - 2023-04-23
### Fixed
- fix for Exception: Warning: Undefined array key "height"
- plugin for alekseon/custom-forms-email-notification in version 100.2.0 and above
- moved frontendBlocks to global area to be used in emails
- frontendblock for rating field

## [100.0.3] - 2022-11-19
### Added
- template for image field
### Added
- warning log when field is missing in form but used in template

## [100.0.2] - 2022-10-27
### Fixed
- fix for magento 2.4

## [100.0.1] - 2022-10-22
### Added
- aroundGetSuccessTitle plugin 
### Removed
- removed aroundGetFailureMessage plugin

## [100.0.0] - 2022-10-22
### Added
- init
