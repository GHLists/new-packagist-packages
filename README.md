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

## Latest list — 2026-12-02 12:20 UTC

New packages created between 2026-12-02 11:19 UTC and 2026-12-02 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T12-20-04-049341Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 11:21:27 | [servidge/connector-laravel](https://www.nuget.org/packages/servidge%2Fconnector-laravel) | v1.1.0 |  | Connects a Laravel application to the LivingWeb core: embeds the assistant widg… |
| 2026-12-02 11:21:29 | [servidge/connector-codeigniter](https://www.nuget.org/packages/servidge%2Fconnector-codeigniter) | v1.1.0 |  | Connects a CodeIgniter 4 application to the LivingWeb core: embeds the assistan… |
| 2026-12-02 11:31:31 | [ozkanozcan/laravel-turkiye](https://www.nuget.org/packages/ozkanozcan%2Flaravel-turkiye) | v1.0.0 | Özkan Özcan | Laravel 11-13 Turkish address data: provinces, districts, neighbourhoods and po… |
| 2026-12-02 11:32:54 | [robschmitt/motogp-analysis-parser](https://www.nuget.org/packages/robschmitt%2Fmotogp-analysis-parser) | v1.0.1 | Rob Schmitt | Parses the lap-by-lap Analysis PDFs published for MotoGP sessions into structur… |
| 2026-12-02 11:35:33 | [flexext/craft-stripe-payments](https://www.nuget.org/packages/flexext%2Fcraft-stripe-payments) | 1.0.0 | FlexExt | Lightweight Stripe Checkout payment forms, custom-amount donations, recurring p… |
| 2026-12-02 11:39:39 | [ctrlwebinc/laravel-site-portrait](https://www.nuget.org/packages/ctrlwebinc%2Flaravel-site-portrait) | 1.0.1 | ctrlweb | Site Portrait protocol for Laravel: lets a service chosen by the site owner sec… |
| 2026-12-02 12:08:25 | [j87nl/laravel-feedback](https://www.nuget.org/packages/j87nl%2Flaravel-feedback) | v0.1.0 | Johan | A feedback and bug report button for Laravel Inertia/Vue apps, with an annotate… |
| 2026-12-02 12:13:39 | [silarhi/cerfahub-php](https://www.nuget.org/packages/silarhi%2Fcerfahub-php) | v1.0.0 | SILARHI | PHP client of the CerfaHub API: fill the official French CERFA forms in PDF fro… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
