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

## Latest list — 2026-12-31 12:19 UTC

New packages created between 2026-12-31 11:21 UTC and 2026-12-31 12:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T12-19-20-074629Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 11:30:59 | [forumwright/job-board](https://www.nuget.org/packages/forumwright%2Fjob-board) | 0.1.0 | Forumwright | Employers post jobs, members find them, and you decide what goes up. |
| 2026-12-31 11:35:48 | [andrey-tech/pdepend-cognitive-complexity-php](https://www.nuget.org/packages/andrey-tech%2Fpdepend-cognitive-complexity-php) | 1.0.0 |  | Cognitive Complexity for the standard PHP Depend XML summary |
| 2026-12-31 11:51:01 | [codehq-dk/my-dashboard-intervals-icu-widget](https://www.nuget.org/packages/codehq-dk%2Fmy-dashboard-intervals-icu-widget) | 1.0.0 | Jesper Østergaard Jensen | CodeHq-dk - Mydashboard widget module for Intervals.icu integration |
| 2026-12-31 12:00:42 | [fisharebest/diff](https://www.nuget.org/packages/fisharebest%2Fdiff) | 1.0.0 | Greg Roach | Compare sequences using the Myers diff algorithm. |
| 2026-12-31 12:09:58 | [controleonline/health](https://www.nuget.org/packages/controleonline%2Fhealth) | v1.0.0-rc.1 | Controle Online | ControleOnline health module: wearable/scale devices and body metrics per person |
| 2026-12-31 12:15:05 | [fisharebest/graph](https://www.nuget.org/packages/fisharebest%2Fgraph) | 1.0.0 | Greg Roach | Shortest paths and connected components in graphs. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
