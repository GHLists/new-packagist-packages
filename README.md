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

## Latest list — 2026-12-08 06:19 UTC

New packages created between 2026-12-08 05:20 UTC and 2026-12-08 06:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T06-19-57-136581Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 05:46:16 | [adachsoft/workflow-step-job-offer](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-job-offer) | v0.1.0 | Arkadiusz Adach | Reusable workflow steps and mappers for job-offer processing. |
| 2026-12-08 06:00:47 | [fontedeletra/nomes-personalizados](https://www.nuget.org/packages/fontedeletra%2Fnomes-personalizados) | v1.0.0 | Fonte de Letra | Nome personalizado para nick: gera nomes estilosos com letras Unicode (bolha, g… |
| 2026-12-08 06:12:08 | [presttec/laravel-modules](https://www.nuget.org/packages/presttec%2Flaravel-modules) | 1.0.0 | PrestTEC | Package base for managing Laravel modules. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
