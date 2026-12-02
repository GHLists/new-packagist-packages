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

## Latest list — 2026-12-02 20:19 UTC

New packages created between 2026-12-02 19:19 UTC and 2026-12-02 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T20-19-58-702349Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 19:23:24 | [inilim/v4a-diff](https://www.nuget.org/packages/inilim%2Fv4a-diff) | 0.0.20261203 | inilim |  |
| 2026-12-02 19:35:20 | [greenter/sunat-catalog](https://www.nuget.org/packages/greenter%2Fsunat-catalog) | v1.0.0 | Giancarlos Salas | Catálogos de SUNAT (Anexo 8) y códigos de retorno de los comprobantes electróni… |
| 2026-12-02 19:36:03 | [logs-inspector/logs-inspector](https://www.nuget.org/packages/logs-inspector%2Flogs-inspector) | 1.0.0 |  | Streaming log inspector for PHP, Symfony and Laravel. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
