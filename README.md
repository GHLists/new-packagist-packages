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

## Latest list — 2026-12-08 07:18 UTC

New packages created between 2026-12-08 06:19 UTC and 2026-12-08 07:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T07-18-43-645882Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 06:20:03 | [cekrekening/sdk](https://www.nuget.org/packages/cekrekening%2Fsdk) | v1.0.0 | CekRekening.cloud | Official PHP SDK for CekRekening.cloud REST API — Cek Rekening Bank (126+ Bank)… |
| 2026-12-08 06:33:59 | [sbrodesser/update-status](https://www.nuget.org/packages/sbrodesser%2Fupdate-status) | v0.9.0 | Serjosha Brodesser | Shows the latest TYPO3 update and the remaining support period for the installe… |
| 2026-12-08 06:45:12 | [vtinnovations/typo3-accessplus](https://www.nuget.org/packages/vtinnovations%2Ftypo3-accessplus) | v1.0.0 | V&T Innovations Team | Barrierefreiheit direkt im TYPO3-Backend: findet die Probleme deiner Website in… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
