# Changelog

What changed in NextjsOvermindBoilerplate, newest first. It has no releases or tags, and the version in `package.json` has stayed at 1.0.0 since the start, so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps.

## 2026-09

### Added

- Docs: a Sponsor button (Buy Me a Coffee) and a clearer README.

## 2020-12

### Added

- First version: a Next.js starter in plain JavaScript with Overmind for state, Material-UI with a shared theme, and next-seo for page meta tags.
- `NodeFetchHelper`, a small fetch wrapper for GET, POST, PUT, DELETE and file uploads.
- Material-UI styles added on the server in `_document`, so pages don't flash unstyled.

### Changed

- File uploads with `NodeFetchHelper` take the form field name and the file separately.
- Helpers moved to `src/Utils`.

### Removed

- The sample user page and unused global helpers.
