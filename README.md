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

## Latest list — 2026-12-08 12:20 UTC

New packages created between 2026-12-08 11:19 UTC and 2026-12-08 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T12-20-42-099322Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 11:22:01 | [sandermuller/mercalli](https://www.nuget.org/packages/sandermuller%2Fmercalli) | v0.1.0 | Sander Muller | Zoomable architecture map and incident triage for Laravel apps on Vapor and Lar… |
| 2026-12-08 11:27:05 | [codebar-ag/laravel-json-body-guard](https://www.nuget.org/packages/codebar-ag%2Flaravel-json-body-guard) | v14.0.1 | Sebastian Bürgin-Fix | Rejects JSON request bodies before Laravel decodes them, except on allow-listed… |
| 2026-12-08 11:34:35 | [beziworld/laravel-payments](https://www.nuget.org/packages/beziworld%2Flaravel-payments) | v1.0.0 | Kamil Ćwiertnia | Gateway-agnostic payments API for Laravel over Paynow, Przelewy24, PayU, Tpay,… |
| 2026-12-08 11:35:28 | [fastdesign/fitypo-media](https://www.nuget.org/packages/fastdesign%2Ffitypo-media) | 0.1.0 |  | fiTypo: image optimisation (fiTypo Media) and AI alt texts (fiTypo Visual AI) f… |
| 2026-12-08 11:42:38 | [eekes/sulu-form-builder-turnstile](https://www.nuget.org/packages/eekes%2Fsulu-form-builder-turnstile) | v1.0.0 | Ewald Vanderveken | Cloudflare Turnstile spam check for eekes/sulu-form-builder-bundle: switch it o… |
| 2026-12-08 11:43:43 | [beziworld/laravel-shipping](https://www.nuget.org/packages/beziworld%2Flaravel-shipping) | v1.0.0 | Kamil Ćwiertnia | Carrier-agnostic shipping layer for Laravel over the beziworld courier packages… |
| 2026-12-08 11:45:25 | [cleyversoncosta/convertroo-laravel](https://www.nuget.org/packages/cleyversoncosta%2Fconvertroo-laravel) | v0.1.0 |  | Add contacts (email, name, list and tags) to Convertroo from a Laravel applicat… |
| 2026-12-08 12:04:23 | [paymos/yii2-paymos](https://www.nuget.org/packages/paymos%2Fyii2-paymos) | v1.0.0 | Paymos Labs | Official Paymos custodial crypto payment gateway extension for Yii2 — accept 4… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
