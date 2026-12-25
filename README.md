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

## Latest list — 2026-12-25 13:20 UTC

New packages created between 2026-12-25 12:23 UTC and 2026-12-25 13:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T13-20-21-000777Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 12:54:13 | [typefoundry/letterpress](https://www.nuget.org/packages/typefoundry%2Fletterpress) | v1.0.0 |  | The core of Letterpress, HTML e-mails of components, independent of the templat… |
| 2026-12-25 12:54:16 | [typefoundry/letterpress-twig](https://www.nuget.org/packages/typefoundry%2Fletterpress-twig) | v1.0.0 |  | Letterpress for Twig, without a framework: e-mail templates of <Button> compone… |
| 2026-12-25 12:54:18 | [typefoundry/letterpress-blade](https://www.nuget.org/packages/typefoundry%2Fletterpress-blade) | v1.0.0 |  | Letterpress for Blade, without a framework: e-mail templates of <Button> compon… |
| 2026-12-25 12:54:20 | [typefoundry/letterpress-preview](https://www.nuget.org/packages/typefoundry%2Fletterpress-preview) | v1.0.0 |  | The preview of the e-mails of Letterpress and their export, for the development… |
| 2026-12-25 12:54:21 | [typefoundry/letterpress-bundle](https://www.nuget.org/packages/typefoundry%2Fletterpress-bundle) | v1.0.0 |  | Letterpress for Symfony: the configuration, the e-mails found among the templat… |
| 2026-12-25 12:54:23 | [typefoundry/letterpress-laravel](https://www.nuget.org/packages/typefoundry%2Fletterpress-laravel) | v1.0.0 |  | Letterpress for Laravel: the Mailables and the notifications whose view is an e… |
| 2026-12-25 12:54:25 | [typefoundry/letterpress-dev-bundle](https://www.nuget.org/packages/typefoundry%2Fletterpress-dev-bundle) | v1.0.0 |  | The development tools of Letterpress for Symfony: a preview of the e-mails, a p… |
| 2026-12-25 12:54:28 | [typefoundry/letterpress-laravel-dev](https://www.nuget.org/packages/typefoundry%2Fletterpress-laravel-dev) | v1.0.0 |  | The development tools of Letterpress for Laravel: a preview of the e-mails at /… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
