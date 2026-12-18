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

## Latest list — 2026-12-18 18:20 UTC

New packages created between 2026-12-18 17:23 UTC and 2026-12-18 18:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T18-20-27-470754Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 17:23:12 | [orbel/php](https://www.nuget.org/packages/orbel%2Fphp) | v0.1.0 |  | Start an Orbel API project in PHP: versioned, validated and AI-friendly from th… |
| 2026-12-18 17:32:53 | [mage2expert/hyva-compat-zip-restriction](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-zip-restriction) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Zip Code Restriction (mage2expe… |
| 2026-12-18 17:33:31 | [themismin/phpanalysis](https://www.nuget.org/packages/themismin%2Fphpanalysis) | 20261219.1 | liumingzhi | The PHP library for phpanalysis |
| 2026-12-18 17:36:04 | [uspdev/moodle-block_extensao](https://www.nuget.org/packages/uspdev%2Fmoodle-block_extensao) | 1.0.2 | Thiago Gomes Verissimo; Talit… | Bloco Moodle para criação de ambientes dos cursos de Cultura e Extensão da USP |
| 2026-12-18 17:49:00 | [directorytree/imap](https://www.nuget.org/packages/directorytree%2Fimap) | v1.0.0 | Steve Bauman | A native PHP client for the IMAP protocol |
| 2026-12-18 17:55:59 | [mage2expert/hyva-compat-pre-order](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-pre-order) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Pre Order (mage2expert/module-p… |
| 2026-12-18 18:14:58 | [orbel/capsule](https://www.nuget.org/packages/orbel%2Fcapsule) | v0.2.0 |  | Docker environment for Orbel projects: choose the PHP version and add PostgreSQ… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
