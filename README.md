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

## Latest list — 2026-12-29 10:22 UTC

New packages created between 2026-12-29 09:20 UTC and 2026-12-29 10:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T10-22-51-854165Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 09:21:07 | [conciar/wordpress-plugin](https://www.nuget.org/packages/conciar%2Fwordpress-plugin) | v1.0.3 | Conciar | Connects WordPress and WooCommerce to Conciar: booking pages, lead forms, produ… |
| 2026-12-29 09:21:11 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.0.0 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-29 09:25:17 | [clicalmani/i18n](https://www.nuget.org/packages/clicalmani%2Fi18n) | v1.0.0 | clicalmani | A simple PHP library for internationalization (i18n) and localization (l10n) su… |
| 2026-12-29 09:39:46 | [genie/credential](https://www.nuget.org/packages/genie%2Fcredential) | v1.0.0 |  | Authentication and access control package for Laravel applications |
| 2026-12-29 09:39:52 | [sritterkh/integration-kit](https://www.nuget.org/packages/sritterkh%2Fintegration-kit) | v1.1.0 | Steffen Ritter | Building blocks for OpenID Connect integrations of frameworks and applications:… |
| 2026-12-29 09:39:52 | [sritterkh/wordpress-oidcauthentication](https://www.nuget.org/packages/sritterkh%2Fwordpress-oidcauthentication) | v1.1.0 | Steffen Ritter | OpenID Connect login for WordPress: secure by default, pushed authorization req… |
| 2026-12-29 09:45:26 | [phacoshare/laravel](https://www.nuget.org/packages/phacoshare%2Flaravel) | v0.1.0 | PhacoShare | Add a Share button, an Invite button and guest access (no account needed) to an… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
