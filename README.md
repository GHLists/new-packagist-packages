# New Packagist packages

Hourly lists of packages newly created on
[Packagist.org](https://packagist.org/), the default package registry for
[Composer](https://getcomposer.org/). New packages are discovered through
Packagist's [metadata changes feed](
https://packagist.org/metadata/changes.json), which lists every package
updated since a cursor timestamp; because the feed does not distinguish new
packages from updates, each touched package is checked against its p2
metadata, whose earliest version release date decides whether the package was
created inside the window.
A GitHub Actions workflow runs every hour, fetches the packages created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-packagist-packages-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-16 21:20 UTC

New packages created between 2026-12-16 20:22 UTC and 2026-12-16 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T21-20-25-417549Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 20:34:45 | [lineofflight/bookland](https://www.nuget.org/packages/lineofflight%2Fbookland) | v1.1.0 | Hakan Ensari | Immutable, offline ISBN-10 and ISBN-13 library |
| 2026-12-16 20:46:56 | [gouveatech/multitenant](https://www.nuget.org/packages/gouveatech%2Fmultitenant) | v0.1.0 | Angelo Gouvêa | A framework-agnostic PHP library for tenant resolution, context management and… |
| 2026-12-16 20:47:51 | [iperamuna/filament-auto-timezone](https://www.nuget.org/packages/iperamuna%2Ffilament-auto-timezone) | v1.0.0 | Indunil Peramuna | Automatically capture each visitor's browser timezone on page load and login, a… |
| 2026-12-16 20:57:10 | [svenjuergens/minifill](https://www.nuget.org/packages/svenjuergens%2Fminifill) | 1.0.0 | Sven Juergens | Fetches missing files of local storages from one remote domain, configured in t… |
| 2026-12-16 21:06:57 | [luilliarcec/laravel-username-generator](https://www.nuget.org/packages/luilliarcec%2Flaravel-username-generator) | 6.0.2 | Luis Andrés Arce C. | Laravel Username Generator is a package that allows the versatile generation of… |
| 2026-12-16 21:08:45 | [hakuryo/apogee-ws-client](https://www.nuget.org/packages/hakuryo%2Fapogee-ws-client) | v1.0.0 | KEVIN DERE | PHP client for Apogee SOAP web services |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
