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

## Latest list — 2026-12-12 19:18 UTC

New packages created between 2026-12-12 18:18 UTC and 2026-12-12 19:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T19-18-57-14226Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 18:19:25 | [laboratory/laravel-monitoring](https://www.nuget.org/packages/laboratory%2Flaravel-monitoring) | v1.0.0 |  | Laravel client SDK for LABORATORY: exception, queue and scheduler failure repor… |
| 2026-12-12 18:52:35 | [thorrdu/filament-state-transitions](https://www.nuget.org/packages/thorrdu%2Ffilament-state-transitions) | v0.1.0 | Thorrdu | State workflows for Filament: turn PHP enums or spatie/laravel-model-states int… |
| 2026-12-12 18:54:28 | [adamhaley/prism-cms-blog](https://www.nuget.org/packages/adamhaley%2Fprism-cms-blog) | v0.1.0 | Adam Haley | Prism CMS blog: posts with a rich text editor, LaTeX equations rendered with Ka… |
| 2026-12-12 19:12:58 | [spacecatninja/imager-x-aws-dit-transformer](https://www.nuget.org/packages/spacecatninja%2Fimager-x-aws-dit-transformer) | 1.0.0 | SPACECATNINJA | Dynamic Image Transformation for Amazon CloudFront (AWS DIT) transformer for Im… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
