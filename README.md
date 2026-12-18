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

## Latest list — 2026-12-18 19:22 UTC

New packages created between 2026-12-18 18:20 UTC and 2026-12-18 19:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T19-22-12-65345Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 18:27:08 | [mage2expert/hyva-compat-request-quote](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-request-quote) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Request A Quote (mage2expert/mo… |
| 2026-12-18 18:33:50 | [playwright-php/playwright-symfony-ux](https://www.nuget.org/packages/playwright-php%2Fplaywright-symfony-ux) | v0.1.0 | Simon André; Playwright PHP C… | Browser tests for Symfony UX with Playwright PHP |
| 2026-12-18 18:38:54 | [alianet/well-known-bundle](https://www.nuget.org/packages/alianet%2Fwell-known-bundle) | v0.1.0 | Mariusz Kaczanowski | Symfony integration for Alianet Well-Known. |
| 2026-12-18 18:50:29 | [alianet/well-known-cli](https://www.nuget.org/packages/alianet%2Fwell-known-cli) | v0.1.0 | Mariusz Kaczanowski | Command-line interface for Alianet Well-Known. |
| 2026-12-18 18:51:08 | [alibabacloud/qwenb2bmed-20261218](https://www.nuget.org/packages/alibabacloud%2Fqwenb2bmed-20261218) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud QwenB2BMed (20261218) SDK Library for PHP |
| 2026-12-18 19:17:01 | [granam/serbian-vocative](https://www.nuget.org/packages/granam%2Fserbian-vocative) | 1.0.0 | Jaroslav Týc | Vocative of Serbian names: Petar → Petre, Miloš → Miloše, Петар → Петре |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
