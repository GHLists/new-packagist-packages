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

## Latest list — 2026-12-15 07:19 UTC

New packages created between 2026-12-15 06:19 UTC and 2026-12-15 07:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T07-19-51-003117Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 06:22:32 | [cybersealin/zia-list-lint](https://www.nuget.org/packages/cybersealin%2Fzia-list-lint) | v0.1.0 | CyberSeal Infosec Solutions | Small PHP library to validate, normalize and de-duplicate URL/domain lists befo… |
| 2026-12-15 06:26:27 | [crawlora/hltv](https://www.nuget.org/packages/crawlora%2Fhltv) | v0.1.0 |  | PHP client for Crawlora's hosted HLTV API. Access Counter-Strike fixtures, resu… |
| 2026-12-15 06:26:39 | [crawlora/livescore](https://www.nuget.org/packages/crawlora%2Flivescore) | v0.1.0 |  | PHP client for Crawlora's hosted LiveScore API. Access live and dated scores, m… |
| 2026-12-15 06:27:07 | [crawlora/netshort](https://www.nuget.org/packages/crawlora%2Fnetshort) | v0.1.0 |  | PHP client for Crawlora's hosted NetShort API. Access short-drama discovery, se… |
| 2026-12-15 06:38:45 | [ww-site/zaslon](https://www.nuget.org/packages/ww-site%2Fzaslon) | v0.01 | Goncharov Stepan | Zaslon — Laravel 12 клиент для API «Заслон» (defender.wwsite.ru): проверка заяв… |
| 2026-12-15 06:48:40 | [tranvantri/laravel-modules-language](https://www.nuget.org/packages/tranvantri%2Flaravel-modules-language) | v1.1.1 | Lam Tran Bao; Tran Van Tri | Laravel Module Language |
| 2026-12-15 07:01:58 | [kevinkaske/pooch_passwordless](https://www.nuget.org/packages/kevinkaske%2Fpooch_passwordless) | v0.1.0 | Kevin Kaske | Passwordless sign-in for Pooch apps: one-time email links, stored hashed, with… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
