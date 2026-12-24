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

## Latest list — 2026-12-24 12:21 UTC

New packages created between 2026-12-24 11:19 UTC and 2026-12-24 12:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T12-21-23-581996Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 11:24:52 | [zawenpay/zawenpay-connect-laravel](https://www.nuget.org/packages/zawenpay%2Fzawenpay-connect-laravel) | v0.1.0 |  | SDK serveur PHP / Laravel pour ZawenConnect : place de marché, commissions, rem… |
| 2026-12-24 11:33:29 | [apimediaru/filament-quick-login](https://www.nuget.org/packages/apimediaru%2Ffilament-quick-login) | v0.1.1 |  | Quick login and account switching for local Filament development. |
| 2026-12-24 11:36:56 | [rasuvaeff/outbox-webhooks-bridge](https://www.nuget.org/packages/rasuvaeff%2Foutbox-webhooks-bridge) | v0.1.0 | Victor Razuvaev | Bridge between rasuvaeff/outbox and rasuvaeff/webhooks for durable at-least-onc… |
| 2026-12-24 11:46:51 | [saucebase/cookie-consent](https://www.nuget.org/packages/saucebase%2Fcookie-consent) | v0.1.0 | Saucebase | Laravel cookie consent for Saucebase: a banner with Accept, Reject and Preferen… |
| 2026-12-24 12:08:02 | [bnsware/ugiapi](https://www.nuget.org/packages/bnsware%2Fugiapi) | v1.4.0 |  | PHP client for ugiAPI, an unofficial Valorant API: rank, RR history, matches, a… |
| 2026-12-24 12:09:35 | [bankork/laravel-auth-token-fallback](https://www.nuget.org/packages/bankork%2Flaravel-auth-token-fallback) | v1.0.0 | Bankork | Restores the Authorization header from X-Auth-Token on hosts that strip it, so… |
| 2026-12-24 12:10:10 | [pdik/laravel-exact-online](https://www.nuget.org/packages/pdik%2Flaravel-exact-online) | v2.0.0-beta.1 | Pepijn Dik | Typed Laravel SDK for the Exact Online REST API: OAuth, OData queries, rate lim… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
