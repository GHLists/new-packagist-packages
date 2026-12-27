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

## Latest list — 2026-12-27 18:21 UTC

New packages created between 2026-12-27 17:22 UTC and 2026-12-27 18:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T18-21-18-258146Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 17:29:08 | [adems/dapur-panduan](https://www.nuget.org/packages/adems%2Fdapur-panduan) | 1.0.0 | Ade M Saragih | Modul panduan untuk Dapur AdeMS: menampilkan folder berisi berkas Markdown seba… |
| 2026-12-27 17:35:11 | [skeeks/cms-site-blocks](https://www.nuget.org/packages/skeeks%2Fcms-site-blocks) | 1.0.1 | Semenov Alexander | Live data in the text of site pages for SkeekS CMS: blocks <sx-block> with safe… |
| 2026-12-27 18:05:21 | [ismailnakkar/laravel-sanctions](https://www.nuget.org/packages/ismailnakkar%2Flaravel-sanctions) | v1.0.0 | Ismail Nakkar | Tells whether a crypto wallet is on the US sanctions list (OFAC), from a copy i… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
