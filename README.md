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

## Latest list — 2026-12-07 08:19 UTC

New packages created between 2026-12-07 07:20 UTC and 2026-12-07 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T08-19-52-392128Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 07:54:35 | [xloid/sdk](https://www.nuget.org/packages/xloid%2Fsdk) | v0.1.0 |  | Official Xloid SDK for PHP - Login with Xloid (OAuth 2.0 / OIDC + PKCE) and Xlo… |
| 2026-12-07 08:08:12 | [se7enxweb/sevenx-themes-react](https://www.nuget.org/packages/se7enxweb%2Fsevenx-themes-react) | v0.0.1.0 | 7x | 7x Themes : React - the design react_media for Exponential 6: the media design… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
