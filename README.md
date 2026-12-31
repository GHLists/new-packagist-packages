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

## Latest list — 2026-12-31 13:24 UTC

New packages created between 2026-12-31 12:19 UTC and 2026-12-31 13:24 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T13-24-38-066954Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 12:27:58 | [bfsgradar/typo3-alternativtexte](https://www.nuget.org/packages/bfsgradar%2Ftypo3-alternativtexte) | v1.0.0 | BFSG-Radar | Dashboard-Widget für TYPO3: zeigt Bilder ohne Alternativtext in sichtbaren Inha… |
| 2026-12-31 12:28:44 | [laradarapp/laradar-beacon](https://www.nuget.org/packages/laradarapp%2Flaradar-beacon) | v0.1.0 |  | Records what a Laravel application does and writes it to a local spool for Lara… |
| 2026-12-31 12:39:36 | [tollwerk/html-shrink](https://www.nuget.org/packages/tollwerk%2Fhtml-shrink) | v2.0.0 | tollwerk GmbH; Joschi Kuphal | Shrinks HTML, from whitespace onwards, without dependencies |
| 2026-12-31 12:45:14 | [nextras/coding-standard-plugin](https://www.nuget.org/packages/nextras%2Fcoding-standard-plugin) | v0.1 | Nextras Project | Shared Nextras coding standard for DressCode |
| 2026-12-31 12:48:33 | [mozzar/codeigniter4-elasticsearch](https://www.nuget.org/packages/mozzar%2Fcodeigniter4-elasticsearch) | v0.0.2 | moZZar | Unofficial Elasticsearch integration for CodeIgniter 4 |
| 2026-12-31 13:00:22 | [baimard/roundcube-navigation](https://www.nuget.org/packages/baimard%2Froundcube-navigation) | v1.0.0 | Benjamin Aimard; OpenAI Codex | Improve the Roundcube user experience by prioritizing folder clicks during auto… |
| 2026-12-31 13:03:17 | [kiltau/search-replace](https://www.nuget.org/packages/kiltau%2Fsearch-replace) | v1.0.0 | Dmitrij Kiltau | Backend module that finds text across all pages and replaces it in the personal… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
