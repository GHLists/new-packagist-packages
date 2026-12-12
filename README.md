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

## Latest list — 2026-12-12 10:22 UTC

New packages created between 2026-12-12 09:19 UTC and 2026-12-12 10:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T10-22-11-29611Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 09:20:00 | [allsweb/nixi-epp](https://www.nuget.org/packages/allsweb%2Fnixi-epp) | v1.0.0 | AllsWeb | EPP client for the .IN Registry (NIXI, operated by Tucows Registry Services): r… |
| 2026-12-12 09:20:22 | [adachsoft/mailbox-replica](https://www.nuget.org/packages/adachsoft%2Fmailbox-replica) | v0.1.0 | Arkadiusz Adach | Provider-independent local mailbox replication with resumable synchronization a… |
| 2026-12-12 09:23:00 | [typephp/typephp-noctud-collection](https://www.nuget.org/packages/typephp%2Ftypephp-noctud-collection) | v1.0.0 |  | Make Noctud Collection enforce Reified generics at runtime with TypePHP |
| 2026-12-12 09:24:35 | [phramecms/theme](https://www.nuget.org/packages/phramecms%2Ftheme) | v0.3.0 |  | Shared Theming & View Layer for PhrameCMS: hexagonal Twig ACL, isolated admin/s… |
| 2026-12-12 09:37:28 | [nathan-emanuel/congressus](https://www.nuget.org/packages/nathan-emanuel%2Fcongressus) | v0.1.0 | OpenAPI; Nathan Emanuel | # Introduction The Congressus API allows you to interact with your Congressus a… |
| 2026-12-12 10:08:21 | [phramecms/form](https://www.nuget.org/packages/phramecms%2Fform) | v0.3.0 |  | Twig-free, HTTP-free Interactive Form Engine for PhrameCMS: schema-driven form… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
