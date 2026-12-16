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

## Latest list — 2026-12-16 16:19 UTC

New packages created between 2026-12-16 15:20 UTC and 2026-12-16 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T16-19-55-264415Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 15:21:43 | [brainappeal/brain-form-plus](https://www.nuget.org/packages/brainappeal%2Fbrain-form-plus) | v1.0.0 | Brain Appeal GmbH | Form Plus - Editorial translations and powermail-like element settings (mandato… |
| 2026-12-16 15:21:43 | [brainappeal/brain-powermail2form](https://www.nuget.org/packages/brainappeal%2Fbrain-powermail2form) | v1.0.0 | Brain Appeal GmbH | powermail to EXT:form migration - Migrates powermail forms and powermail plugin… |
| 2026-12-16 15:28:51 | [e5k1m0/voxsoft-api](https://www.nuget.org/packages/e5k1m0%2Fvoxsoft-api) | v1.1.0 | VoxGaming | Client PHP officiel de l'API VoxSoft : cote et fiche produit des jeux vidéo (EA… |
| 2026-12-16 15:42:56 | [gouveatech/security](https://www.nuget.org/packages/gouveatech%2Fsecurity) | v0.1.0 |  | A lightweight, framework-agnostic PHP security toolkit with CSRF protection, se… |
| 2026-12-16 15:53:03 | [brainappeal/brain-import](https://www.nuget.org/packages/brainappeal%2Fbrain-import) | v0.1.0 | Brain Appeal GmbH | TCA-driven batch imports for TYPO3 |
| 2026-12-16 16:00:17 | [opencolibri/sylius-free-gift-plugin](https://www.nuget.org/packages/opencolibri%2Fsylius-free-gift-plugin) | 0.1.0 |  | Free gift promotions for Sylius 2: put a free product in the cart when the prom… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
