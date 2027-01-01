# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

* Pass github token to compact update as well as script download.

* Resolve `latest` to the newest stable compiler version before choosing the cache key, so a new release is cached under a new key and reused on later runs.

* Order cache keys as `compact-<os>-<arch>-<version>` so `restore-keys` prefixes match.

## [v1.0.0]

Initial release of github action to install compact compiler:

```yaml
uses: midnightntwrk/setup-compact-action@v1
```
