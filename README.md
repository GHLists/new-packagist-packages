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

## Latest list — 2026-12-14 03:21 UTC

New packages created between 2026-12-14 02:18 UTC and 2026-12-14 03:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T03-21-28-164842Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 02:43:56 | [ang3/php-normalizer](https://www.nuget.org/packages/ang3%2Fphp-normalizer) | v0.1.0 | Joanis ROUANET | Normalizers of dirty values: contracts, declarative options, text cleaning and… |
| 2026-12-14 02:49:29 | [ang3/php-intl-normalizer](https://www.nuget.org/packages/ang3%2Fphp-intl-normalizer) | v0.1.0 | Joanis ROUANET | Normalizers of countries, currencies and languages to their ISO codes, from cod… |
| 2026-12-14 02:49:34 | [ang3/php-phone-normalizer](https://www.nuget.org/packages/ang3%2Fphp-phone-normalizer) | v0.1.0 | Joanis ROUANET | Normalizer of phone numbers with libphonenumber: candidate regions, several num… |
| 2026-12-14 02:49:38 | [ang3/php-money-normalizer](https://www.nuget.org/packages/ang3%2Fphp-money-normalizer) | v0.1.0 | Joanis ROUANET | Normalizer of amounts with their currency into exact money values (moneyphp/mon… |
| 2026-12-14 02:49:43 | [ang3/php-person-name-normalizer](https://www.nuget.org/packages/ang3%2Fphp-person-name-normalizer) | v0.1.0 | Joanis ROUANET | Normalizer of person names: title, first name, last name and suffix, with name… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
