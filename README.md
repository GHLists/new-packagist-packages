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

## Latest list — 2026-12-17 01:23 UTC

New packages created between 2026-12-17 00:19 UTC and 2026-12-17 01:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T01-23-17-481806Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 00:30:03 | [a7framework/a7](https://www.nuget.org/packages/a7framework%2Fa7) | v0.1.0 | Agência A7 Sites | Estrutura inicial para uma aplicação A7 |
| 2026-12-17 00:35:02 | [a7framework/installer](https://www.nuget.org/packages/a7framework%2Finstaller) | v0.1.0 | Agência A7 Sites | Instalador de aplicações A7 com acesso autorizado a dependências privadas |
| 2026-12-17 00:40:49 | [liddie/liddie-php](https://www.nuget.org/packages/liddie%2Fliddie-php) | v0.1.0 | Liddie | Official PHP library for the Liddie crypto payment API. Accept Bitcoin, Ethereu… |
| 2026-12-17 00:50:13 | [kariricode/hateoas](https://www.nuget.org/packages/kariricode%2Fhateoas) | v1.0.0 | Walmir Silva | Hypermedia for REST APIs on KaririCode: links with RFC 6570 URI templates, reso… |
| 2026-12-17 01:06:02 | [fkrs/multiplus-pix](https://www.nuget.org/packages/fkrs%2Fmultiplus-pix) | v0.1.2 | FKRS | Integração PIX com as soluções QRMultiplus e Multiplus Pay da Multiplus Card pa… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
