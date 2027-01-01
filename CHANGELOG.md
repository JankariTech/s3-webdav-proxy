# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Added `S3_SECRET_KEY` environment variable to handle S3 secret key when using `--auth-proxy` mode

### Changed

- Bump rclone from 1.74.2 to 1.75.1
- Using `--auth-proxy` ignores `--auth-key` and requires proxy program to handle the secret.

### Fixed

### Security
