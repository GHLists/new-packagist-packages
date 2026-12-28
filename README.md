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

## Latest list — 2026-12-28 22:18 UTC

New packages created between 2026-12-28 21:21 UTC and 2026-12-28 22:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T22-18-59-198376Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 21:23:30 | [nivcoo/laravel-invoicing](https://www.nuget.org/packages/nivcoo%2Flaravel-invoicing) | v2.1.0 |  | Invoice and credit note issuance, PDF archives and sales journals for Laravel,… |
| 2026-12-28 21:28:14 | [andreapollastri/checkin-client](https://www.nuget.org/packages/andreapollastri%2Fcheckin-client) | 1.0.0 | Andrea Pollastri | Single sign-on client for Laravel applications — log in with Checkin (OpenID Co… |
| 2026-12-28 21:32:13 | [infrangible/m2-security-patches](https://www.nuget.org/packages/infrangible%2Fm2-security-patches) | 1.0.0 | Andreas Knollmann | Checks every hour whether the shop lacks security patches of Adobe or uses pack… |
| 2026-12-28 21:42:07 | [forumwright/bookings](https://www.nuget.org/packages/forumwright%2Fbookings) | 0.1.0 | Forumwright | Members book a time with a coach, a consultant, or anybody else who offers one. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
