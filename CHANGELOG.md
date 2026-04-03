# AWS Image Handler Urls

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

## 2.0.0 - 2026-04-03
### Changed
- Added Craft CMS 5 compatibility
- Dropped Craft 3/4 support; now requires `craftcms/cms: ^5.0` and PHP `^8.2`
- Added `void` return type to `Plugin::init()` as required by Craft 5
- Added `$schemaVersion` property to the plugin class
- Fixed `buildUrl()` signature: `$transformParams` now correctly defaults to `[]`
- Added `array` return type to `getFunctions()` in the Twig extension

## 1.0.2
### Changed
- Changed issues and changelog URLs

## 1.0.1 - 2023-05-03
### Fixed
- New icon and minors changes in readme

## 1.0 - 2023-03-10
### Added
- Initial release
