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

## Latest list — 2026-12-12 13:20 UTC

New packages created between 2026-12-12 12:19 UTC and 2026-12-12 13:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T13-20-01-529014Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 12:34:09 | [adachsoft/agent-knowledge-contract-tests](https://www.nuget.org/packages/adachsoft%2Fagent-knowledge-contract-tests) | v0.1.0 |  | Reusable contract tests and test doubles for knowledge service implementations. |
| 2026-12-12 12:47:31 | [se7enxweb/sevenx_slash](https://www.nuget.org/packages/se7enxweb%2Fsevenx_slash) | v0.0.1.1 | 7x | slash, the free social news engine behind slashnews.earth: the engine extension… |
| 2026-12-12 12:47:37 | [se7enxweb/sevenx_themes_slash](https://www.nuget.org/packages/se7enxweb%2Fsevenx_themes_slash) | v0.0.1.1 | 7x | The slashnews design of slash, the free social news engine behind slashnews.ear… |
| 2026-12-12 13:01:22 | [wepesi/zamu](https://www.nuget.org/packages/wepesi%2Fzamu) | v0.1.0 | bim-g | Local tracing for PHP apps: follow a browser action through its requests to wha… |
| 2026-12-12 13:09:15 | [programster/flash-data](https://www.nuget.org/packages/programster%2Fflash-data) | 1.0.0-alpha1 | Stuart Page | Flash data: values kept for the next request (or a number of requests), through… |
| 2026-12-12 13:12:59 | [firstlightui/quick-controls](https://www.nuget.org/packages/firstlightui%2Fquick-controls) | v1.0.0-beta1 |  | Control Center controls on iOS and Quick Settings tiles on Android for NativePH… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
