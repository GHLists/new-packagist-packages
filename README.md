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

## Latest list — 2026-12-04 23:19 UTC

New packages created between 2026-12-04 22:21 UTC and 2026-12-04 23:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T23-19-40-116978Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 23:01:03 | [voidagency/onesignal](https://www.nuget.org/packages/voidagency%2Fonesignal) | 3.1.1 | George Anderson (geoanders) | Integrates OneSignal, a push notification service. |
| 2026-12-04 23:01:04 | [voidagency/improved_multi_select](https://www.nuget.org/packages/voidagency%2Fimproved_multi_select) | 1.9.1 |  | The Improved Multi Select module improve UX by replacing default multi-select b… |
| 2026-12-04 23:01:04 | [voidagency/search_api_ai](https://www.nuget.org/packages/voidagency%2Fsearch_api_ai) | 1.0.0-alpha4 |  | Provides AI integrations using Search API as a backend. |
| 2026-12-04 23:01:42 | [voidagency/advagg](https://www.nuget.org/packages/voidagency%2Fadvagg) | 6.1.1 | Mike Carper (mikeytown2); Nic… | Improved aggregation of CSS/JS files to speed up page load times. |
| 2026-12-04 23:01:47 | [voidagency/amp](https://www.nuget.org/packages/voidagency%2Famp) | 3.10.1 |  | Google AMP integration |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
