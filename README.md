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

## Latest list — 2026-11-29 02:20 UTC

New packages created between 2026-11-29 01:19 UTC and 2026-11-29 02:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T02-20-58-701021Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 01:29:20 | [flareia/php-sdk](https://www.nuget.org/packages/flareia%2Fphp-sdk) | 0.1.6 | FlareIA | Report exceptions from plain PHP applications to FlareIA. |
| 2026-11-29 01:39:58 | [noas/jwt](https://www.nuget.org/packages/noas%2Fjwt) | v0.1.0 |  | Zero-dependency native JWT verifier and signer for Noas. |
| 2026-11-29 01:59:28 | [jaizendra-netizen/ad-creative-fatigue-check](https://www.nuget.org/packages/jaizendra-netizen%2Fad-creative-fatigue-check) | v1.0.0 | OneGTMLab | PHP CLI and library: flag the weeks where an ad creative's click-through rate d… |
| 2026-11-29 01:59:41 | [jaizendra-netizen/ai-sdr-review-router](https://www.nuget.org/packages/jaizendra-netizen%2Fai-sdr-review-router) | v1.0.0 | OneGTMLab | PHP CLI and library: route AI-written outreach drafts to auto send or human rev… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
