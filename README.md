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

## Latest list — 2026-11-29 12:20 UTC

New packages created between 2026-11-29 11:19 UTC and 2026-11-29 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T12-20-40-662947Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 11:33:16 | [basescale/spectar](https://www.nuget.org/packages/basescale%2Fspectar) | 0.0.1 | siddhantsr | spectar |
| 2026-11-29 11:33:29 | [basescale/basescale](https://www.nuget.org/packages/basescale%2Fbasescale) | 0.0.1 | siddhantsr | basescale |
| 2026-11-29 11:35:45 | [kcabor/kcabor-laravel](https://www.nuget.org/packages/kcabor%2Fkcabor-laravel) | v1.0.0 | Kcabor | Official Laravel package for the Kcabor Developer API: service provider, facade… |
| 2026-11-29 11:44:49 | [drupal/mutamad_project](https://www.nuget.org/packages/drupal%2Fmutamad_project) | 1.0.0-alpha1 | iSpectra; Mutamad maintainers | Project template for the Mutamad distribution. |
| 2026-11-29 12:13:51 | [jamframe/jamframe](https://www.nuget.org/packages/jamframe%2Fjamframe) | 0.1.0 | Alphacloud Technologies Pte L… | PHP client for the JamFrame API: render templates to images, carousels, PDFs an… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
