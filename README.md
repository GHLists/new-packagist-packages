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

## Latest list — 2026-12-14 07:21 UTC

New packages created between 2026-12-14 06:20 UTC and 2026-12-14 07:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T07-21-44-628488Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 06:24:14 | [diarsa/laravel-native-pdf](https://www.nuget.org/packages/diarsa%2Flaravel-native-pdf) | v0.1.0 | Bayu Diarsa | Fast, memory-efficient PDF generation for Laravel with a native Rust renderer (… |
| 2026-12-14 06:58:16 | [se7enxweb/exp_attribute_validation](https://www.nuget.org/packages/se7enxweb%2Fexp_attribute_validation) | 1.0.0 | 7x | Exponential Attribute Validation: extra validation rules for the fields of exis… |
| 2026-12-14 07:00:58 | [se7enxweb/exp_attribute_tools](https://www.nuget.org/packages/se7enxweb%2Fexp_attribute_tools) | 1.0.0 | 7x | Exponential Attribute Tools: console commands to change content classes on a li… |
| 2026-12-14 07:04:15 | [se7enxweb/exp_content_archive](https://www.nuget.org/packages/se7enxweb%2Fexp_content_archive) | 1.0.0 | 7x | Exponential Content Archive: rule sets that move old content out of live sectio… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
