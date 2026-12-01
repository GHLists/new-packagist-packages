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

## Latest list — 2026-12-01 07:19 UTC

New packages created between 2026-12-01 06:22 UTC and 2026-12-01 07:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T07-19-52-948324Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 06:38:04 | [adachsoft/data-backup-encryption](https://www.nuget.org/packages/adachsoft%2Fdata-backup-encryption) | v0.1.1 | Arkadiusz Adach | Encrypts and decrypts backup archives through a PSR-7 stream-based storage deco… |
| 2026-12-01 06:43:36 | [rasket/rasket-php](https://www.nuget.org/packages/rasket%2Frasket-php) | v0.1.0 |  | The Rasket PHP client. Typed against the API's own OpenAPI document; retries on… |
| 2026-12-01 06:48:08 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.0.0 |  | Framework-agnostic, production-ready LLM gateway client for PHP — Chinese provi… |
| 2026-12-01 06:48:45 | [eugene-erg/android-resources-formatter-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fandroid-resources-formatter-icu-i18n-translator) | 1.0.0 |  | Android string resources (strings.xml) for eugene-erg/icu-i18n-translator: prin… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
