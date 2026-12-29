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

## Latest list — 2026-12-29 15:21 UTC

New packages created between 2026-12-29 14:21 UTC and 2026-12-29 15:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T15-21-30-312222Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 14:22:20 | [apex-cms/sdk](https://www.nuget.org/packages/apex-cms%2Fsdk) | v1.0.0 |  | Official PHP client for Apex CMS (Modern Headless CMS) |
| 2026-12-29 14:23:22 | [middag-io/test-cases](https://www.nuget.org/packages/middag-io%2Ftest-cases) | v0.1.0 | MIDDAG | What a web framework has to do, as cases in JSON: a situation and the expected… |
| 2026-12-29 14:32:58 | [anooserve/better-context](https://www.nuget.org/packages/anooserve%2Fbetter-context) | v0.1.0 | Andrew Downey | Tag-and-drop context reduction for Laravel AI SDK agents. |
| 2026-12-29 14:36:50 | [crawlora/therealreal](https://www.nuget.org/packages/crawlora%2Ftherealreal) | v0.1.0 |  | PHP client for Crawlora's hosted The RealReal API. Access luxury consignment li… |
| 2026-12-29 14:36:51 | [crawlora/mcdonalds](https://www.nuget.org/packages/crawlora%2Fmcdonalds) | v0.1.0 |  | PHP client for Crawlora's hosted McDonald's API. Access restaurant locations, n… |
| 2026-12-29 14:36:53 | [crawlora/doordash](https://www.nuget.org/packages/crawlora%2Fdoordash) | v0.1.0 |  | PHP client for Crawlora's hosted DoorDash API. Access local store discovery, re… |
| 2026-12-29 14:36:55 | [crawlora/ubereats](https://www.nuget.org/packages/crawlora%2Fubereats) | v0.1.0 |  | PHP client for Crawlora's hosted Uber Eats API. Access local restaurant discove… |
| 2026-12-29 14:36:57 | [crawlora/yahooauctions](https://www.nuget.org/packages/crawlora%2Fyahooauctions) | v0.1.0 |  | PHP client for Crawlora's hosted Yahoo! Auctions API. Access open and completed… |
| 2026-12-29 14:36:59 | [crawlora/yuyutei](https://www.nuget.org/packages/crawlora%2Fyuyutei) | v0.1.0 |  | PHP client for Crawlora's hosted Yuyu-tei API. Access trading card games, sets,… |
| 2026-12-29 14:37:01 | [crawlora/cardtrader](https://www.nuget.org/packages/crawlora%2Fcardtrader) | v0.1.0 |  | PHP client for Crawlora's hosted CardTrader API. Access trading card games and… |
| 2026-12-29 14:37:02 | [crawlora/hltb](https://www.nuget.org/packages/crawlora%2Fhltb) | v0.1.0 |  | PHP client for Crawlora's hosted HowLongToBeat API. Access game completion time… |
| 2026-12-29 14:52:05 | [gentecsys/normalized-fields](https://www.nuget.org/packages/gentecsys%2Fnormalized-fields) | v1.0.0-rc.1 |  | NF: ACF-compatible custom fields stored in typed, pivot and lookup tables. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
