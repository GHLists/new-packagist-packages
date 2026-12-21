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

## Latest list — 2026-12-21 16:22 UTC

New packages created between 2026-12-21 15:19 UTC and 2026-12-21 16:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T16-22-02-547159Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 15:22:36 | [e2k/pagination-bundle](https://www.nuget.org/packages/e2k%2Fpagination-bundle) | 7.0.1 | Cedrick Oka; Ernest KOUASSI | Symfony pagination bundle for Doctrine ORM and MongoDB ODM: page number and cur… |
| 2026-12-21 15:31:23 | [stijnhau/google-auth-bundle](https://www.nuget.org/packages/stijnhau%2Fgoogle-auth-bundle) | v0.1.3 |  | "Sign in with Google" for Symfony apps: the OAuth2/OpenID Connect round trip, s… |
| 2026-12-21 15:31:42 | [itspirit/pimcore-job-runner-bundle](https://www.nuget.org/packages/itspirit%2Fpimcore-job-runner-bundle) | v1.0.0-rc.1 | SP Consult GmbH | Job Runner for Pimcore Studio: define, start, schedule and monitor background j… |
| 2026-12-21 15:35:16 | [dancasdev/dqb-php](https://www.nuget.org/packages/dancasdev%2Fdqb-php) | v1.0.0 | Daniel Castillo | Multi-engine Dynamic Query Builder for PHP with automatic minimal JOINs, IN/NOT… |
| 2026-12-21 15:40:29 | [st-all-one/pkcs12](https://www.nuget.org/packages/st-all-one%2Fpkcs12) | v0.1.0 | St-all-one | Pure PHP PKCS#12 reader with a fallback for legacy PBE (RC2-40/128, 3DES, 2DES,… |
| 2026-12-21 15:49:03 | [blackcube/webauthn](https://www.nuget.org/packages/blackcube%2Fwebauthn) | 1.0.0 | Philippe Gaultier | Passkeys for Yii3: WebAuthn ceremony options and verification |
| 2026-12-21 15:59:40 | [datomatic/laravel-artisan-mcp](https://www.nuget.org/packages/datomatic%2Flaravel-artisan-mcp) | v1.0.0 |  | MCP server to let AI assistants run Artisan commands and read their output, wit… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
