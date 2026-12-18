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

## Latest list — 2026-12-18 20:19 UTC

New packages created between 2026-12-18 19:22 UTC and 2026-12-18 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T20-19-51-069716Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 19:28:54 | [nimbly/entitle](https://www.nuget.org/packages/nimbly%2Fentitle) | 1.0 | Brent Scheffler | A simple library and middleware to add role and resource grants to your API or… |
| 2026-12-18 19:54:32 | [tr33m4n/composer-npm-bridge](https://www.nuget.org/packages/tr33m4n%2Fcomposer-npm-bridge) | 5.1.0 | Erin Millard; Daniel Doyle | NPM integration for Composer packages. |
| 2026-12-18 20:02:38 | [aayushgauba/aiwaf](https://www.nuget.org/packages/aayushgauba%2Faiwaf) | v1.2.0 | Aayush Gauba | Adaptive Intelligent Web Application Firewall for PHP |
| 2026-12-18 20:12:26 | [krosskomm/store-kit](https://www.nuget.org/packages/krosskomm%2Fstore-kit) | v1.0.0 |  | Relier un site sur mesure à KrossKomm : vérifier les demandes signées, exécuter… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
