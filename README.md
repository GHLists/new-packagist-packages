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

## Latest list — 2026-12-22 22:20 UTC

New packages created between 2026-12-22 21:21 UTC and 2026-12-22 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T22-20-58-527926Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 21:23:34 | [upturnstudio/module-checkout](https://www.nuget.org/packages/upturnstudio%2Fmodule-checkout) | 1.0.0 | Brideo | A cleaner step-by-step Luma checkout for Magento / Mage-OS: Account (guest or l… |
| 2026-12-22 21:27:47 | [stijnhau/health-bundle](https://www.nuget.org/packages/stijnhau%2Fhealth-bundle) | v0.1.0 |  | Health checks for Symfony apps in containers: a /health page that asks the data… |
| 2026-12-22 21:32:35 | [jovian/topside-mindbrix](https://www.nuget.org/packages/jovian%2Ftopside-mindbrix) | 0.12.0 | Angel Gonzalez | Mindbrix Rasterizer Graphics Engine integration for Venusian Topside (A Venusia… |
| 2026-12-22 21:33:45 | [drupal/diyar](https://www.nuget.org/packages/drupal%2Fdiyar) | 1.0.0 |  | A multilingual real estate site template for Drupal CMS. |
| 2026-12-22 21:42:00 | [villesoftware/villeui-laravel-starter-kit](https://www.nuget.org/packages/villesoftware%2Fvilleui-laravel-starter-kit) | v1.0.1 | Chris Eskew | The Ville UI community starter kit for Laravel 13 and Inertia. |
| 2026-12-22 21:44:18 | [pushimo/pushimo-laravel-dashboard](https://www.nuget.org/packages/pushimo%2Fpushimo-laravel-dashboard) | v1.0.0 |  | Laravel notification dashboard for Pushimo: get errors, failed jobs, logins and… |
| 2026-12-22 21:47:28 | [miracledb/sdk](https://www.nuget.org/packages/miracledb%2Fsdk) | v1.0.0 |  | Official PHP client for MiracleDB, the SQL database that keeps every version of… |
| 2026-12-22 22:07:14 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.113.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
