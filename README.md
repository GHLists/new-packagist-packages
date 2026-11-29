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

## Latest list — 2026-11-29 04:20 UTC

New packages created between 2026-11-29 03:20 UTC and 2026-11-29 04:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T04-20-47-448573Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 03:35:31 | [jaizendra-netizen/objection-handling-report](https://www.nuget.org/packages/jaizendra-netizen%2Fobjection-handling-report) | v1.0.0 | OneGTMLab | PHP CLI and library: count the sales objections in a CSV you labelled, and show… |
| 2026-11-29 03:35:44 | [jaizendra-netizen/next-step-hygiene-report](https://www.nuget.org/packages/jaizendra-netizen%2Fnext-step-hygiene-report) | v1.0.0 | OneGTMLab | PHP CLI and library: check a CSV of open deals for missing, undated and overdue… |
| 2026-11-29 03:49:12 | [uams-web/aether-logo-list](https://www.nuget.org/packages/uams-web%2Faether-logo-list) | v0.1.0 | UAMS Web Services; Josh Daugh… | A Statamic add-on for the logo list items collection and its category and label… |
| 2026-11-29 03:51:50 | [nocustpay/nocustpay-php](https://www.nuget.org/packages/nocustpay%2Fnocustpay-php) | v1.0.0 |  | PHP SDK for the NoCustPay crypto payment API. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
