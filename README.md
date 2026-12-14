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

## Latest list — 2026-12-14 04:21 UTC

New packages created between 2026-12-14 03:21 UTC and 2026-12-14 04:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T04-21-46-702893Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 03:24:19 | [se7enxweb/exp_share](https://www.nuget.org/packages/se7enxweb%2Fexp_share) | 1.0.0 | 7x | Exponential Share: one quiet Share button that opens a grid of sharing actions… |
| 2026-12-14 03:28:27 | [defectivecode/qrcode](https://www.nuget.org/packages/defectivecode%2Fqrcode) | 5.0.0 | Corey McCormick | A Laravel-first QR code package for PHP. |
| 2026-12-14 03:38:21 | [ang3/php-etl-engine](https://www.nuget.org/packages/ang3%2Fphp-etl-engine) | v0.1.1 | Joanis ROUANET | Declarative ETL engine normalizing data row by row, with a constant memory foot… |
| 2026-12-14 03:39:04 | [ang3/php-etl-normalizer-transformer](https://www.nuget.org/packages/ang3%2Fphp-etl-normalizer-transformer) | v0.1.0 | Joanis ROUANET | The normalizers of ang3/php-normalizer as transformers: options described from… |
| 2026-12-14 03:39:09 | [ang3/php-etl-validator-transformer](https://www.nuget.org/packages/ang3%2Fphp-etl-validator-transformer) | v0.1.0 | Joanis ROUANET | Validation of the values and rows with any Symfony constraint (symfony/validato… |
| 2026-12-14 03:57:22 | [pressloom/free-tools](https://www.nuget.org/packages/pressloom%2Ffree-tools) | v1.0.0 |  | Open-source press release, AP-style, newsroom SEO, and journalist outreach brow… |
| 2026-12-14 04:09:10 | [daepa/encdec-base32](https://www.nuget.org/packages/daepa%2Fencdec-base32) | 1.0.0 | Mustafa Talaeezadeh Khouzani | Base-32 encoding and decoding |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
