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

## Latest list — 2026-12-20 17:20 UTC

New packages created between 2026-12-20 16:21 UTC and 2026-12-20 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T17-20-44-456953Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 16:29:09 | [careem/laravel-multilingual](https://www.nuget.org/packages/careem%2Flaravel-multilingual) | 2.3.11 |  |  |
| 2026-12-20 16:33:20 | [eznix86/pestphp-states-plugin](https://www.nuget.org/packages/eznix86%2Fpestphp-states-plugin) | v0.1.0 | Bruno Bernard | Arch tests for your business rules: explores every order of calls, outside-serv… |
| 2026-12-20 16:33:36 | [sophisticatedmisfit/momentum-amp-php](https://www.nuget.org/packages/sophisticatedmisfit%2Fmomentum-amp-php) | V1.0.0 |  | Unofficial PHP client for the Momentum AMP Public API (JWT auth, OData lists, R… |
| 2026-12-20 16:38:57 | [kullworks/blade-react-bridge](https://www.nuget.org/packages/kullworks%2Fblade-react-bridge) | v1.0.0 |  | Native Blade to React SPA without writing React, with automatic site lightening. |
| 2026-12-20 16:52:39 | [motownict/ux-scrollspy](https://www.nuget.org/packages/motownict%2Fux-scrollspy) | v0.3.0 | Motown ICT | A sticky section bar for long pages: lists the sections, marks the one in view,… |
| 2026-12-20 16:52:39 | [motownict/ux-sort](https://www.nuget.org/packages/motownict%2Fux-sort) | v0.3.0 | Motown ICT | Client-side sorting of a list or grid already on the page, with toggle buttons… |
| 2026-12-20 16:52:39 | [motownict/ux-tabs](https://www.nuget.org/packages/motownict%2Fux-tabs) | v0.3.0 | Motown ICT | Accessible tabs after the WAI-ARIA tabs pattern, from markup that shows every p… |
| 2026-12-20 17:01:30 | [ahinest/laravel-invoice-scanner](https://www.nuget.org/packages/ahinest%2Flaravel-invoice-scanner) | v1.0.0 |  | Núcleo Laravel para validar facturas estructuradas y exportar sus productos a X… |
| 2026-12-20 17:07:47 | [vnrlabs/user-management-ui](https://www.nuget.org/packages/vnrlabs%2Fuser-management-ui) | v1.0.0 |  | Browser administration for Beehive User Management. |
| 2026-12-20 17:12:29 | [flexible-ux/cookie-bundle](https://www.nuget.org/packages/flexible-ux%2Fcookie-bundle) | v1.0.0 | David Romaní | Cookie consent for Symfony: a banner with its categories, a consent cookie writ… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
