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

## Latest list — 2026-12-04 13:19 UTC

New packages created between 2026-12-04 12:19 UTC and 2026-12-04 13:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T13-19-15-637687Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 12:21:06 | [anselmocossa/filament-help](https://www.nuget.org/packages/anselmocossa%2Ffilament-help) | v1.1.0 | Anselmo Cossa | In-panel help for Filament v4 and v5: a topics side panel, ? dots on fields, co… |
| 2026-12-04 12:26:40 | [traineratwot/requestlog](https://www.nuget.org/packages/traineratwot%2Frequestlog) | 1.0.0 |  | Incoming and outgoing HTTP request logging for Laravel, with an optional Filame… |
| 2026-12-04 12:35:49 | [evva/partner-sdk](https://www.nuget.org/packages/evva%2Fpartner-sdk) | v0.1.0 | Veriton Consulting SRL | Official server-side PHP SDK for the EVVA Partner Integration Platform: OAuth c… |
| 2026-12-04 13:02:44 | [xddesigners/silverstripe-passwordless-login](https://www.nuget.org/packages/xddesigners%2Fsilverstripe-passwordless-login) | 1.0.0 | XD designers | Passwordless primary login for Silverstripe CMS using single-use one-time codes… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
