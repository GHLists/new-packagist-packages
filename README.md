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

## Latest list — 2026-12-12 22:21 UTC

New packages created between 2026-12-12 21:19 UTC and 2026-12-12 22:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T22-21-23-091133Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 21:27:03 | [larisaberdnikova/clinic-profitability-benchmarks](https://www.nuget.org/packages/larisaberdnikova%2Fclinic-profitability-benchmarks) | v1.0.1 | Dr. Larisa Berdnikova, MD | Empirical P&L benchmarks, 70%+ dental implant case acceptance formulas, front-d… |
| 2026-12-12 21:30:09 | [smart-associates/smartwire](https://www.nuget.org/packages/smart-associates%2Fsmartwire) | v0.2.12 | Smart Associates Limited | PHP driver for IBM Netezza (NPS) through FFI over libsmartwire, the SmartWire C… |
| 2026-12-12 21:47:10 | [kevinkaske/pooch_images](https://www.nuget.org/packages/kevinkaske%2Fpooch_images) | v0.1.0 | Kevin Kaske | Image uploads for Pooch apps: checked by content, saved under random names, wit… |
| 2026-12-12 21:52:49 | [uams-web/aether-publishing](https://www.nuget.org/packages/uams-web%2Faether-publishing) | v0.1.0 | UAMS Web Services; Josh Daugh… | The save-time publishing workflow for UAMS Statamic sites: keeps an entry's pub… |
| 2026-12-12 21:56:50 | [tidkula/core](https://www.nuget.org/packages/tidkula%2Fcore) | v0.0.1 | Yoveno GmbH; Tidkula contribu… | Symfony bundle that makes public temporal content, like calendars, events and s… |
| 2026-12-12 22:02:35 | [fed/std-ui-layer2](https://www.nuget.org/packages/fed%2Fstd-ui-layer2) | 0.1.0 | fed | ewma layer2 (st fork) |
| 2026-12-12 22:08:57 | [anclp/email-verifier](https://www.nuget.org/packages/anclp%2Femail-verifier) | v1.3.0 |  | High-performance domain-level email verification for PHP, powered by a Go share… |
| 2026-12-12 22:15:16 | [infinovae/infinovae-php](https://www.nuget.org/packages/infinovae%2Finfinovae-php) | v0.50.0 | Régis Houssin | PHP client for the Infinovae REST API: every operation as a method, retries, id… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
