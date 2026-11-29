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

## Latest list — 2026-11-29 03:20 UTC

New packages created between 2026-11-29 02:20 UTC and 2026-11-29 03:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T03-20-32-222093Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 02:24:59 | [uams-web/aether-reusable-content](https://www.nuget.org/packages/uams-web%2Faether-reusable-content) | v0.1.0 | UAMS Web Services; Josh Daugh… | Reusable content for UAMS Statamic sites, packaged as a Statamic add-on. |
| 2026-11-29 02:35:54 | [uams-web/aether-campus](https://www.nuget.org/packages/uams-web%2Faether-campus) | v0.1.0 | UAMS Web Services; Josh Daugh… | Facilities, buildings and parking for Statamic, with address and parking resolv… |
| 2026-11-29 02:38:41 | [uams-web/aether-posts](https://www.nuget.org/packages/uams-web%2Faether-posts) | v0.1.0 | UAMS Web Services; Josh Daugh… | Posts, post categories and post tags for Statamic sites. |
| 2026-11-29 02:40:42 | [jeffersongoncalves/laravel-ip-reputation](https://www.nuget.org/packages/jeffersongoncalves%2Flaravel-ip-reputation) | 1.1.0 | Jefferson Gonçalves | Check IP address reputation (VirusTotal) from Laravel, with free-tier rate limi… |
| 2026-11-29 02:44:50 | [uams-web/aether-calculators](https://www.nuget.org/packages/uams-web%2Faether-calculators) | v0.1.0 | UAMS Web Services; Josh Daugh… | Calculators for Statamic: the calculators collection and its tools, as an add-o… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
