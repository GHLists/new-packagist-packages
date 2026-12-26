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

## Latest list — 2026-12-26 00:19 UTC

New packages created between 2026-12-25 23:20 UTC and 2026-12-26 00:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T00-19-24-095721Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 23:30:25 | [lesname/event](https://www.nuget.org/packages/lesname%2Fevent) | 0.1.0 |  |  |
| 2026-12-25 23:48:45 | [bfsgradar/typo3-widerrufsbutton](https://www.nuget.org/packages/bfsgradar%2Ftypo3-widerrufsbutton) | v1.0.0 | BFSG-Radar | Widerrufsbutton nach § 356a BGB für TYPO3: barrierefreies Formular, Speicherung… |
| 2026-12-25 23:59:05 | [yii2-framework/starter-extensions](https://www.nuget.org/packages/yii2-framework%2Fstarter-extensions) | 0.1.0 |  | Feature layers for applications built from yii2-framework/starter: Yii extensio… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
