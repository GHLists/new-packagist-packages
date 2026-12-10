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

## Latest list — 2026-12-10 20:21 UTC

New packages created between 2026-12-10 19:21 UTC and 2026-12-10 20:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T20-21-39-692339Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 19:32:17 | [infrangible/m2-catalog-product-unit-price](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-unit-price) | 1.0.0 | Andreas Knollmann | Shows the unit price per kilogram, liter, meter, square or cubic meter or wash… |
| 2026-12-10 19:32:37 | [ctors/pledge](https://www.nuget.org/packages/ctors%2Fpledge) | 2.4.0 | Tom Van Looy | OpenBSD pledge and unveil support for PHP |
| 2026-12-10 19:42:27 | [adachsoft/secrets-keeper-sdk](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-sdk) | v0.2.0 | Arkadiusz Adach | Typed PHP SDK (PSR-18) for the Secrets Keeper API, generated from its OpenAPI s… |
| 2026-12-10 20:04:03 | [ctrlwebinc/anonito](https://www.nuget.org/packages/ctrlwebinc%2Fanonito) | v0.1.0 | ctrlweb | Package Laravel d'anonito : anonymise la base de production sur place et restau… |
| 2026-12-10 20:12:07 | [pushinbr/pam-native-auth-session](https://www.nuget.org/packages/pushinbr%2Fpam-native-auth-session) | v0.1.0 |  | Sign in with OAuth 2.0 and OpenID Connect providers from PHP in PAM Native: ASW… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
