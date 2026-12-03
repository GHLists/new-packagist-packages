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

## Latest list — 2026-12-03 15:19 UTC

New packages created between 2026-12-03 14:21 UTC and 2026-12-03 15:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T15-19-49-78724Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 14:22:46 | [perturbatio/phpstan-cwe](https://www.nuget.org/packages/perturbatio%2Fphpstan-cwe) | v1.0.0 | Kris Kelly | Identify *potential* CWE (Common Weakness Enumeration) vulnerabilities in your… |
| 2026-12-03 14:26:18 | [zwo3/fe-magiclink](https://www.nuget.org/packages/zwo3%2Ffe-magiclink) | 0.1.1 | Gregor Agnes; Markus Cousin | Passwordless frontend login for TYPO3 via magic link sent by e-mail |
| 2026-12-03 14:29:56 | [simonet85/laravel-saspay](https://www.nuget.org/packages/simonet85%2Flaravel-saspay) | v1.0.0 | Simonet | Laravel package for the SasPay API: mobile money and card payments, payouts, wa… |
| 2026-12-03 14:38:18 | [spyck/sonata-extension](https://www.nuget.org/packages/spyck%2Fsonata-extension) | 1.0.0 | Willem Verspyck | Sonata Extension for Symfony |
| 2026-12-03 14:38:45 | [spyck/visualization-sonata-bundle](https://www.nuget.org/packages/spyck%2Fvisualization-sonata-bundle) | 1.0.0 | Willem Verspyck | Visualization Sonata Bundle for Symfony |
| 2026-12-03 14:41:29 | [spyck/automation-sonata-bundle](https://www.nuget.org/packages/spyck%2Fautomation-sonata-bundle) | 1.0.0 | Willem Verspyck | Automation Sonata Bundle for Symfony |
| 2026-12-03 15:17:37 | [clearance-rest/sdk](https://www.nuget.org/packages/clearance-rest%2Fsdk) | v0.0.1 |  | PHP SDK for clearance.rest: numbers, emails, captchas, webhooks |
| 2026-12-03 15:17:42 | [inspector-rest/sdk](https://www.nuget.org/packages/inspector-rest%2Fsdk) | v0.0.1 | Yakup Yigit | PHP SDK for inspector.rest: records the HTTP requests your application makes (G… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
