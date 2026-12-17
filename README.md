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

## Latest list — 2026-12-17 09:22 UTC

New packages created between 2026-12-17 08:19 UTC and 2026-12-17 09:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T09-22-17-027275Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 08:36:58 | [itinerisltd/acf-gravityforms-field](https://www.nuget.org/packages/itinerisltd%2Facf-gravityforms-field) | 0.1.0 | Itineris Limited; Lee Hanbury… | Advanced Custom Fields field type for selecting a Gravity Form. |
| 2026-12-17 08:38:59 | [hogansdesign/switchcraft](https://www.nuget.org/packages/hogansdesign%2Fswitchcraft) | v0.1.0-beta.2 |  | Tap any execution path once; then change its rules without a release: what they… |
| 2026-12-17 08:41:21 | [psr-components/event-dispatcher](https://www.nuget.org/packages/psr-components%2Fevent-dispatcher) | 0.5.0 |  | A strict PSR-14 event dispatcher for PHP 8.5, with typed and attribute listener… |
| 2026-12-17 08:42:07 | [kariricode/rest-api](https://www.nuget.org/packages/kariricode%2Frest-api) | v1.0.0 | Walmir Silva | The HTTP conventions of a REST API for KaririCode: content negotiation, HAL and… |
| 2026-12-17 08:54:13 | [cornford/base93](https://www.nuget.org/packages/cornford%2Fbase93) | 1.0.0 | Bradley Cornford | An easy way to encode and decode binary data with Base93. |
| 2026-12-17 09:16:21 | [poliklot/onetapinbox](https://www.nuget.org/packages/poliklot%2Fonetapinbox) | v0.6.0 |  | Pre-rendered inbox buttons for PHP and Laravel, with locally hosted icons |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
