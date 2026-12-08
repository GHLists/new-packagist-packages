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

## Latest list — 2026-12-08 19:22 UTC

New packages created between 2026-12-08 18:18 UTC and 2026-12-08 19:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T19-22-19-18458Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 18:47:36 | [kiri4tanker/k4t.indexnow](https://www.nuget.org/packages/kiri4tanker%2Fk4t.indexnow) | v1.1.1 |  | Уведомления IndexNow об изменениях страниц инфоблоков 1С-Битрикс |
| 2026-12-08 18:56:11 | [calmfox/neos-admin-invitation-package](https://www.nuget.org/packages/calmfox%2Fneos-admin-invitation-package) | v1.0.0 | Calmfox | Invite Neos CMS backend users by e-mail instead of handing out passwords: the i… |
| 2026-12-08 18:59:03 | [masilia/ibexa-menus](https://www.nuget.org/packages/masilia%2Fibexa-menus) | 0.1.1 | MasiliaLabs | The menus of an Ibexa site, managed in the admin (a drag-and-drop tree, languag… |
| 2026-12-08 19:09:55 | [idfocus/oauth2-http-client-jwt](https://www.nuget.org/packages/idfocus%2Foauth2-http-client-jwt) | v0.1.0 | Sebastiaan Veldhuisen | Private key JWT client authentication for benjaminfavre/oauth2-http-client, pow… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
