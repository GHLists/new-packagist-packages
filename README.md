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

## Latest list — 2026-12-20 12:23 UTC

New packages created between 2026-12-20 11:20 UTC and 2026-12-20 12:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T12-23-12-555028Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 11:31:56 | [survos/voicestudio-php](https://www.nuget.org/packages/survos%2Fvoicestudio-php) | 2.47.38 |  | PSR-18 client for the native VoiceStudio API, portable personas, synthesis and… |
| 2026-12-20 11:32:10 | [survos/voicestudio-bundle](https://www.nuget.org/packages/survos%2Fvoicestudio-bundle) | 2.47.36 |  | Symfony connections and HTTP caching for the VoiceStudio client |
| 2026-12-20 11:43:35 | [paymos/fakerphp-paymos](https://www.nuget.org/packages/paymos%2Ffakerphp-paymos) | v1.0.0 | Paymos Labs | FakerPHP provider generating structurally valid test fixtures, signed webhook e… |
| 2026-12-20 11:46:06 | [pierotto/phpunit-deprecation-filter](https://www.nuget.org/packages/pierotto%2Fphpunit-deprecation-filter) | 1.0.0 | Petr Gala | PHPUnit deprecation filter: fail on deprecated calls in your own code, ignore t… |
| 2026-12-20 12:12:49 | [suri4uall/indic-pii-guard](https://www.nuget.org/packages/suri4uall%2Findic-pii-guard) | v0.1.0 | Suresh Grandhi | Mask Indian PII (Aadhaar, PAN, GSTIN, UPI, phone, ABHA, UAN...) before prompts… |
| 2026-12-20 12:17:12 | [marktopper/dots-icons](https://www.nuget.org/packages/marktopper%2Fdots-icons) | v0.2.0 |  | Static Dots Icons for PHP and Laravel Blade |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
