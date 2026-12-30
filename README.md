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

## Latest list — 2026-12-30 22:19 UTC

New packages created between 2026-12-30 21:22 UTC and 2026-12-30 22:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T22-19-00-759028Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 21:29:57 | [quiet-guard/filament-monitor](https://www.nuget.org/packages/quiet-guard%2Ffilament-monitor) | v0.1.0 | Alexandre Ribes | A Filament page that shows the state of a site monitored by Quiet Guard: uptime… |
| 2026-12-30 21:35:30 | [easy-life-agents/error-message-scanner](https://www.nuget.org/packages/easy-life-agents%2Ferror-message-scanner) | 0.2.0 |  | Finds hidden errors and vague error messages in PHP, Twig, JavaScript, Python a… |
| 2026-12-30 21:38:20 | [ericktucto/touch-phpunit-testing](https://www.nuget.org/packages/ericktucto%2Ftouch-phpunit-testing) | v0.1.0 | Erick Tucto | Test a Touch application with PHPUnit: send requests without a server and asser… |
| 2026-12-30 21:51:49 | [ericktucto/touch-pest-testing](https://www.nuget.org/packages/ericktucto%2Ftouch-pest-testing) | v0.1.0 | Erick Tucto | Test a Touch application with Pest: functions like postJson() to send requests… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
