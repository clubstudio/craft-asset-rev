# Asset Rev Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## 8.0.1 - 2026-12-01
### Changed
- Updated development dependencies to resolve security advisories (craftcms/cms, guzzlehttp/guzzle, guzzlehttp/psr7, phpoffice/phpspreadsheet, enshrined/svg-sanitize, symfony/yaml)
- Pinned Composer's platform PHP version to 8.2 so the lock file stays installable across supported PHP versions

## 8.0.0 - 2024-02-26
### Added
- Craft CMS 5 compatibility

## 7.0.0 - 2022-03-18
### Added
- Craft CMS 4 compatibility (Thanks, Matt Stein!)

## 6.0.2 - 2018-11-20
### Changed
- Updated plugin icon

## 6.0.1 - 2018-07-10
### Added
- Fixes a bug where the plugin may cause Twig to be loaded before it should be, and another bug where the extension might not be available if the Template Mode ever changes from CP to Site, or vise-versa. (Thanks @brandonkelly)

## 6.0.0 - 2017-10-22
### Added
- Initial Craft 3 support
