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

## Latest list — 2026-11-29 09:21 UTC

New packages created between 2026-11-29 08:21 UTC and 2026-11-29 09:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T09-21-09-543772Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 08:31:38 | [jaizendra-netizen/talk-listen-ratio](https://www.nuget.org/packages/jaizendra-netizen%2Ftalk-listen-ratio) | 1.0.0 | OneGTMLab | PHP CLI and library: add up the seconds each speaker talked per call from a CSV… |
| 2026-11-29 08:31:39 | [jaizendra-netizen/website-domain-cleaner](https://www.nuget.org/packages/jaizendra-netizen%2Fwebsite-domain-cleaner) | 1.0.0 | OneGTMLab | PHP CLI and library: turn the website column of a CSV into plain domains with f… |
| 2026-11-29 08:45:23 | [programster/web-push-wrapper](https://www.nuget.org/packages/programster%2Fweb-push-wrapper) | 0.1.0 | Stuart Page | Send push notifications to browsers and installed web apps, as a small, type-sa… |
| 2026-11-29 08:53:35 | [damoscky/ecommerce](https://www.nuget.org/packages/damoscky%2Fecommerce) | v1.0.1 | Damilola Akinwunmi | Adds the ecommerce package to package.app |
| 2026-11-29 09:08:33 | [socialdept/atp-host](https://www.nuget.org/packages/socialdept%2Fatp-host) | v0.1.0 |  | Host your users' AT Protocol accounts on a PDS your Laravel app runs |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
