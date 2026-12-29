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

## Latest list — 2026-12-29 17:23 UTC

New packages created between 2026-12-29 16:19 UTC and 2026-12-29 17:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T17-23-15-729908Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 16:20:04 | [crawlora/7now](https://www.nuget.org/packages/crawlora%2F7now) | v0.1.0 |  | PHP client for Crawlora's hosted 7NOW API. Access store discovery, product cata… |
| 2026-12-29 16:20:04 | [crawlora/starbucks](https://www.nuget.org/packages/crawlora%2Fstarbucks) | v0.1.0 |  | PHP client for Crawlora's hosted Starbucks API. Access store locations, nationa… |
| 2026-12-29 16:20:05 | [crawlora/lazada](https://www.nuget.org/packages/crawlora%2Flazada) | v0.1.0 |  | PHP client for Crawlora's hosted Lazada API. Access regional storefronts, categ… |
| 2026-12-29 16:20:05 | [crawlora/whatnot](https://www.nuget.org/packages/crawlora%2Fwhatnot) | v0.1.0 |  | PHP client for Crawlora's hosted Whatnot API. Access marketplace categories, li… |
| 2026-12-29 16:20:06 | [crawlora/hackernews](https://www.nuget.org/packages/crawlora%2Fhackernews) | v0.1.0 |  | PHP client for Crawlora's hosted Hacker News API. Access story and comment sear… |
| 2026-12-29 16:20:06 | [crawlora/steamcharts](https://www.nuget.org/packages/crawlora%2Fsteamcharts) | v0.1.0 |  | PHP client for Crawlora's hosted SteamCharts API. Access game search, player co… |
| 2026-12-29 16:25:57 | [stijnhau/chat-bundle](https://www.nuget.org/packages/stijnhau%2Fchat-bundle) | v0.1.0 |  | Chat rooms for Symfony apps: short plain-text lines with mute, length and rate… |
| 2026-12-29 16:49:57 | [abysto/dummy-pkg](https://www.nuget.org/packages/abysto%2Fdummy-pkg) | 1.0.0 |  | Placeholder package that reserves the abysto vendor name on Packagist to preven… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
