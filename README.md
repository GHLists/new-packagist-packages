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

## Latest list — 2026-12-31 01:23 UTC

New packages created between 2026-12-31 00:19 UTC and 2026-12-31 01:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T01-23-56-06497Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 00:21:04 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.9.2 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-31 00:32:01 | [patientassistance/oe-module-patientassistance](https://www.nuget.org/packages/patientassistance%2Foe-module-patientassistance) | v1.0.0 | PatientAssistance.com | PatientAssistance.com Medication Help — checks each medicine on a patient's med… |
| 2026-12-31 00:38:40 | [make-dev/livewire-security](https://www.nuget.org/packages/make-dev%2Flivewire-security) | v0.1.0 | Michael Craig | Ban the IPs that probe your Livewire app. Hard-bans requests carrying PHP objec… |
| 2026-12-31 00:38:52 | [anonsession/anonsession](https://www.nuget.org/packages/anonsession%2Fanonsession) | v0.3.2 | Bytewave | Official AnonSession PHP SDK for anonymous sessions, zero-hop local JWKS verifi… |
| 2026-12-31 01:03:23 | [se7enxweb/client-common](https://www.nuget.org/packages/se7enxweb%2Fclient-common) | 2.7.5.1 | Márk Sági-Kazár; 7x | Common HTTP Client implementations and tools for HTTPlug (se7enxweb copy of php… |
| 2026-12-31 01:16:14 | [mortise/framework](https://www.nuget.org/packages/mortise%2Fframework) | v0.1.0 |  | Mortise: a PHP frontend framework your coding agent can check |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
