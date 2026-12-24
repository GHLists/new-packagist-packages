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

## Latest list — 2026-12-24 14:22 UTC

New packages created between 2026-12-24 13:22 UTC and 2026-12-24 14:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T14-22-47-664276Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 13:24:48 | [mohmad-dev/laravel-arabic-numbers](https://www.nuget.org/packages/mohmad-dev%2Flaravel-arabic-numbers) | v1.0.0 | mohmad-dev | Arabic number-to-words (Tafqeet) and currency spelling for Laravel 10, 11, and… |
| 2026-12-24 13:24:58 | [mohmad-dev/laravel-egypt-id](https://www.nuget.org/packages/mohmad-dev%2Flaravel-egypt-id) | v1.0.0 | mohmad-dev | Egyptian 14-digit National ID validator, birth date/governorate/gender parser,… |
| 2026-12-24 13:38:29 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.7.4 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 13:43:01 | [mohmad-dev/laravel-idempotency](https://www.nuget.org/packages/mohmad-dev%2Flaravel-idempotency) | v1.0.0 | mohmad-dev | Production-ready IETF Idempotency-Key middleware for Laravel 10, 11, and 12 wit… |
| 2026-12-24 13:44:06 | [mohmad-dev/laravel-stateflow](https://www.nuget.org/packages/mohmad-dev%2Flaravel-stateflow) | v1.0.0 | mohmad-dev | Lightweight PHP 8.1+ Enum-backed state machine for Laravel Eloquent models with… |
| 2026-12-24 13:47:14 | [inanepain/acl](https://www.nuget.org/packages/inanepain%2Facl) | 0.1.0 | Philip Michael Raab | Create, manage and query access control lists with roles, resources and privile… |
| 2026-12-24 13:51:39 | [vaksudha/learning-platform](https://www.nuget.org/packages/vaksudha%2Flearning-platform) | 1.0.0 |  | Reusable Laravel client for Vaksudha integrations |
| 2026-12-24 13:52:14 | [adawat-ar/arabic-match](https://www.nuget.org/packages/adawat-ar%2Farabic-match) | v0.6.0 | Saad Alshamrani | Arabic text normalization and fuzzy matching: spelling variants, typos, wrong k… |
| 2026-12-24 14:19:48 | [rapidez/statamic-semantic-search](https://www.nuget.org/packages/rapidez%2Fstatamic-semantic-search) | 1.0.0 | indy koning | Manage the Rapidez semantic search settings with Statamic globals |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
