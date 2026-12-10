# Firefly III for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Firefly III](https://github.com/firefly-iii/firefly-iii)
— a personal finance manager — for TerraMaster NAS
devices running TOS 7.0+.

Single container with embedded SQLite in the app
data folder; no external database is needed and the
data importer is not included. No credential is
packaged: register immediately after first start
(the first user is the owner; registration stays
open for others). Recurring transactions run daily.
Packaged from the official Docker Hub image,
`fireflyiii/core:version-6.7.15` (amd64 + arm64).

## License

Firefly III is released under the
**AGPL-3.0-or-later** license; see
`upstream-LICENSE.txt`.

## First run

WARNING: the web interface is plain HTTP and holds
financial data, so use it only on a trusted LAN and
never expose it to the internet. The first download
is about 289 MB.

## Package contents

The submitted package
(`firefly-iii-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `firefly-iii-fe2131art.lang`
and `firefly-iii-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
