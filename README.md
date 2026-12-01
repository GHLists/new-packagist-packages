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

## Latest list — 2026-12-01 04:22 UTC

New packages created between 2026-12-01 03:22 UTC and 2026-12-01 04:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T04-22-02-286512Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 03:26:19 | [artisanpack-ui/ecommerce-admin-inertia](https://www.nuget.org/packages/artisanpack-ui%2Fecommerce-admin-inertia) | v1.0.0 | Jacob Martella | Inertia admin for the ArtisanPack UI ecommerce engine: routes, controllers and… |
| 2026-12-01 03:34:09 | [augustdai/jyim-oauth2-php](https://www.nuget.org/packages/augustdai%2Fjyim-oauth2-php) | v1.0.0 | Orion Team | PHP SDK for the Orion OAuth 2.0 / OpenID Connect public account platform (autho… |
| 2026-12-01 03:37:38 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v0.6.0 |  | Framework-agnostic, production-ready LLM gateway client for PHP — Chinese provi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
