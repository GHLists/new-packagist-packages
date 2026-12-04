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

## Latest list — 2026-12-04 07:22 UTC

New packages created between 2026-12-04 06:20 UTC and 2026-12-04 07:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T07-22-13-276717Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 06:20:44 | [ziraphp/router](https://www.nuget.org/packages/ziraphp%2Frouter) | v0.1.0 | Subhash | Attribute routing and route caching for ZiraPHP. |
| 2026-12-04 06:23:20 | [eugene-erg/assert-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fassert-icu-i18n-translator) | v0.1.0 |  | Messages of eugene-erg/assert in any language, machine-translated with eugene-e… |
| 2026-12-04 06:23:31 | [ziraphp/service-provider](https://www.nuget.org/packages/ziraphp%2Fservice-provider) | v0.1.0 | Subhash | Service provider auto-discovery and configuration loading for ZiraPHP. |
| 2026-12-04 07:03:43 | [informaticauco/simplesamlphp-module-ucowatchdog](https://www.nuget.org/packages/informaticauco%2Fsimplesamlphp-module-ucowatchdog) | 1.0.0 | Sergio Gómez | SimpleSAMLphp 2.x module for GlitchTip/Sentry error reporting, SAML error class… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
