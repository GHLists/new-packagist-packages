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

## Latest list — 2026-12-10 22:20 UTC

New packages created between 2026-12-10 21:18 UTC and 2026-12-10 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T22-20-50-355203Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 21:19:54 | [pavlovich-app/phpquery](https://www.nuget.org/packages/pavlovich-app%2Fphpquery) | 1.0.0 | Oleksandr Pavlovych; didier B… | phpQuery is a server-side, chainable, CSS3 selector driven Document Object Mode… |
| 2026-12-10 21:26:56 | [shlink/mezzio-valinor](https://www.nuget.org/packages/shlink%2Fmezzio-valinor) | v1.1.0 |  | Mezzio and Valinor integration layer: convert PSR-7 requests to well-typed data… |
| 2026-12-10 21:32:03 | [tomorrow/forms](https://www.nuget.org/packages/tomorrow%2Fforms) | v0.1.1 | Tomorrow Studio | Front-end forms for WordPress built from ACF field groups |
| 2026-12-10 21:50:15 | [lucaspalomba/backskin](https://www.nuget.org/packages/lucaspalomba%2Fbackskin) | v1.0.0 |  | Backend themes for October CMS 4: the engine that theme plugins require (themes… |
| 2026-12-10 21:57:17 | [digisoul/statamic-block-clipboard](https://www.nuget.org/packages/digisoul%2Fstatamic-block-clipboard) | v1.0.0 |  | Copy a Replicator block and paste it on another page in the Statamic Control Pa… |
| 2026-12-10 22:03:39 | [voku/portable-utf8-emoji-data](https://www.nuget.org/packages/voku%2Fportable-utf8-emoji-data) | 1.0.0 | Nicolas Grekas; Hamid Sarfraz… | Ordered emoji mappings for portable-utf8. |
| 2026-12-10 22:03:53 | [voku/portable-ascii-mapping-data](https://www.nuget.org/packages/voku%2Fportable-ascii-mapping-data) | 1.0.0 | Lars Moelleken | Lazy Unicode transliteration banks for portable-ascii. |
| 2026-12-10 22:18:41 | [geoto/laravel](https://www.nuget.org/packages/geoto%2Flaravel) | v1.0.0 |  | Laravel client for the Geoto API: validated Dutch addresses (BAG) by postcode +… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
