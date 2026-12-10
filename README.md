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

## Latest list — 2026-12-10 19:21 UTC

New packages created between 2026-12-10 18:21 UTC and 2026-12-10 19:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T19-21-12-121198Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 18:22:22 | [tkotosz/phpstan-utility-types](https://www.nuget.org/packages/tkotosz%2Fphpstan-utility-types) | 1.0.0 |  | PHPDoc types computed from other types, for PHPStan: Exclude<T, U>, Extract<T,… |
| 2026-12-10 18:36:31 | [mapithq/laravel](https://www.nuget.org/packages/mapithq%2Flaravel) | v0.1.1 | Abdullah Dheir | Zero-config living map of your Laravel app |
| 2026-12-10 18:54:08 | [debuss-a/postino](https://www.nuget.org/packages/debuss-a%2Fpostino) | 0.1.0 | Alexandre Debusschère | Declarative HTTP clients for PHP: write an attribute-annotated interface, get a… |
| 2026-12-10 19:03:28 | [cornell-custom-dev/laravel-graph-mailer](https://www.nuget.org/packages/cornell-custom-dev%2Flaravel-graph-mailer) | v0.1.0 |  | A Laravel mail transport that sends through the Microsoft Graph sendMail API |
| 2026-12-10 19:06:28 | [adachsoft/secrets-keeper-bundle](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-bundle) | v0.1.0 | Arkadiusz Adach | A Symfony bundle that exposes the Secrets Keeper API for managing and deliverin… |
| 2026-12-10 19:16:44 | [tkotosz/phpstan-no-throw](https://www.nuget.org/packages/tkotosz%2Fphpstan-no-throw) | 1.0.0 |  | Code that declares it throws nothing, for PHPStan: @throws void or an attribute… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
