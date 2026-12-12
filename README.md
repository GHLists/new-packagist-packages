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

## Latest list — 2026-12-12 18:18 UTC

New packages created between 2026-12-12 17:22 UTC and 2026-12-12 18:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T18-18-56-006668Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 17:31:58 | [pustipd/ci3-sso](https://www.nuget.org/packages/pustipd%2Fci3-sso) | v1.0.0 | PUSTIPD UIN Raden Fatah Palem… | Official CodeIgniter 3 OAuth 2.0, OpenID Connect (OIDC + PKCE), and App-to-App… |
| 2026-12-12 17:33:51 | [pustipd/ci4-sso](https://www.nuget.org/packages/pustipd%2Fci4-sso) | v1.0.0 | PUSTIPD UIN Raden Fatah Palem… | Official CodeIgniter 4 OAuth 2.0, OpenID Connect (OIDC + PKCE), Filters, and Ap… |
| 2026-12-12 17:38:42 | [rabbybubun/filament-booking](https://www.nuget.org/packages/rabbybubun%2Ffilament-booking) | v0.1.0 | Md. Rabby Islam | Calendly-style booking for Laravel + Filament: event types, availability with t… |
| 2026-12-12 17:40:54 | [thefrosty/wp-api-endpoints](https://www.nuget.org/packages/thefrosty%2Fwp-api-endpoints) | 1.0.0 | Austin Passy | A base class for lightweight WordPress API endpoints loaded from mu-plugins: ea… |
| 2026-12-12 17:42:54 | [adachsoft/agent-knowledge-lib](https://www.nuget.org/packages/adachsoft%2Fagent-knowledge-lib) | v0.1.0 |  | Application services for agent knowledge retrieval, mutation, and status inspec… |
| 2026-12-12 17:47:49 | [snipershady/istat-rest-api](https://www.nuget.org/packages/snipershady%2Fistat-rest-api) | v1.0.1 | Stefano Perrini | Client PHP tipizzato per i web service SDMX REST dell'ISTAT (dataflow, codelist… |
| 2026-12-12 17:48:53 | [monitorio/sdk](https://www.nuget.org/packages/monitorio%2Fsdk) | 1.7.0 | Monitor.io | Official PHP & Laravel SDK for Monitor.io |
| 2026-12-12 17:53:14 | [adachsoft/agent-knowledge-tool](https://www.nuget.org/packages/adachsoft%2Fagent-knowledge-tool) | v0.1.0 | AdachSoft | AI tool adapter for the agent knowledge service contract. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
