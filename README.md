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

## Latest list — 2026-12-31 10:22 UTC

New packages created between 2026-12-31 09:19 UTC and 2026-12-31 10:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T10-22-50-180548Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 09:26:41 | [blockberg/media-s3](https://www.nuget.org/packages/blockberg%2Fmedia-s3) | v1.1.0 | Yang | A Blockberg Floe: keeps the files of Blockberg Media on Amazon S3 or Cloudflare… |
| 2026-12-31 09:33:24 | [raulfraile/centinela](https://www.nuget.org/packages/raulfraile%2Fcentinela) | v0.1.1 | Raul Fraile | PHPStan extension that finds security problems in PHP and Symfony code, with ta… |
| 2026-12-31 09:48:19 | [futbol11es/analizador-estadisticas-futbol](https://www.nuget.org/packages/futbol11es%2Fanalizador-estadisticas-futbol) | v1.0.0 | Futbol 11 Tools | Analizador de estadísticas de fútbol por 90 minutos en español (goles/90, asist… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
