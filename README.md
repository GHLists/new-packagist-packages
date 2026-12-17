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

## Latest list — 2026-12-17 18:20 UTC

New packages created between 2026-12-17 17:22 UTC and 2026-12-17 18:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T18-20-28-893369Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 17:40:07 | [thinkawitch/fdt-bin-reader](https://www.nuget.org/packages/thinkawitch%2Ffdt-bin-reader) | v0.0.1 | Andrew Sinkevitch | PHP lib to read .fdt/.bin files |
| 2026-12-17 17:41:27 | [graupl/icons](https://www.nuget.org/packages/graupl%2Ficons) | v1.0.0-beta.61 | Nick Milton | A plugin for Graupl that provides bare-minimum icon components. |
| 2026-12-17 17:50:52 | [empiricompany/maho-theme-kit](https://www.nuget.org/packages/empiricompany%2Fmaho-theme-kit) | 1.0.0 |  | Developer module for Maho storefront themes: the /theme-kit-dev UI preview and… |
| 2026-12-17 17:53:41 | [graupl/navigation-shelf](https://www.nuget.org/packages/graupl%2Fnavigation-shelf) | v1.0.0-beta.61 | Nick Milton | A plugin for Graupl that provides a navigation shelf component. |
| 2026-12-17 18:07:29 | [graupl/graupl](https://www.nuget.org/packages/graupl%2Fgraupl) | v1.0.0-beta.63 | Nick Milton | A modular and modern CSS framework. |
| 2026-12-17 18:10:11 | [podvoyskiy/notifier](https://www.nuget.org/packages/podvoyskiy%2Fnotifier) | v0.1.0 | podvoyskiy | simple library for sending alerts via telegram / bark |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
