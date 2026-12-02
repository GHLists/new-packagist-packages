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

## Latest list — 2026-12-02 10:20 UTC

New packages created between 2026-12-02 09:20 UTC and 2026-12-02 10:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T10-20-27-753185Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 09:46:28 | [zhangglnuo-art/kirby-crypto-address-validator](https://www.nuget.org/packages/zhangglnuo-art%2Fkirby-crypto-address-validator) | 1.0.0 | AllSwap Security Labs | Kirby CMS plugin for validating cryptocurrency wallet address syntax, determini… |
| 2026-12-02 09:57:04 | [wysio/laravel](https://www.nuget.org/packages/wysio%2Flaravel) | v0.0.1 | Rens Verhaeven | Laravel integration for Wysio Editor, a ProseMirror-based WYSIWYG editor. |
| 2026-12-02 09:57:26 | [neurophic/laravel](https://www.nuget.org/packages/neurophic%2Flaravel) | v0.1.0 |  | Laravel integration for the Neurophic memory API: a facade, per-user scoping an… |
| 2026-12-02 09:57:26 | [neurophic/neurophic](https://www.nuget.org/packages/neurophic%2Fneurophic) | v0.1.0 |  | Official PHP client for the Neurophic memory API |
| 2026-12-02 09:59:09 | [anselmocossa/filament-theme-grafite](https://www.nuget.org/packages/anselmocossa%2Ffilament-theme-grafite) | v1.0.0 | Anselmo Cossa | Grafite: a calm, neutral theme for Filament v4 and v5 panels. Charcoal primary,… |
| 2026-12-02 10:01:39 | [alt-design/alt-blog](https://www.nuget.org/packages/alt-design%2Falt-blog) | v1.0.0 |  | The logic behind the Alt blog starter kit: feed, structured data, related posts… |
| 2026-12-02 10:04:29 | [sendfern/sendfern](https://www.nuget.org/packages/sendfern%2Fsendfern) | v1.0.0 |  | The official PHP client for the Sendfern email API. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
