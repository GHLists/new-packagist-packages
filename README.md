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

## Latest list — 2026-12-02 19:19 UTC

New packages created between 2026-12-02 18:19 UTC and 2026-12-02 19:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T19-19-50-800426Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-admin](https://www.nuget.org/packages/pushinbr%2Fnimbus-admin) | v0.8.0 |  | Server-rendered admin panel over Arcano entities for Nimbus. |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-broadcasting](https://www.nuget.org/packages/pushinbr%2Fnimbus-broadcasting) | v0.8.0 |  | Event broadcasting for Nimbus: PAM sockets, Pusher protocol (Pusher, Soketi, Re… |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-full](https://www.nuget.org/packages/pushinbr%2Fnimbus-full) | v0.8.0 |  | Nimbus with every first-party package: the core plus admin, broadcasting, push… |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-notifications-push](https://www.nuget.org/packages/pushinbr%2Fnimbus-notifications-push) | v0.8.0 |  | APNs and FCM push notification channel for Nimbus notifications. |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-notifications-webhook](https://www.nuget.org/packages/pushinbr%2Fnimbus-notifications-webhook) | v0.8.0 |  | Signed webhook notification channel for Nimbus notifications. |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-openapi](https://www.nuget.org/packages/pushinbr%2Fnimbus-openapi) | v0.8.0 |  | OpenAPI 3.1 document, typed clients and compatibility checks generated from Nim… |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-otel](https://www.nuget.org/packages/pushinbr%2Fnimbus-otel) | v0.8.0 |  | OpenTelemetry traces and metrics for Nimbus requests, queries, jobs and HTTP ca… |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-profiler](https://www.nuget.org/packages/pushinbr%2Fnimbus-profiler) | v0.8.0 |  | Request profiler and development debug panel for Nimbus. |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-redis](https://www.nuget.org/packages/pushinbr%2Fnimbus-redis) | v0.8.0 |  | Redis connections and the Redis drivers of Nimbus: cache, locks, sessions, rate… |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-sentry](https://www.nuget.org/packages/pushinbr%2Fnimbus-sentry) | v0.8.0 |  | Sentry exception reporting with worker-safe scopes for Nimbus. |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-socialite](https://www.nuget.org/packages/pushinbr%2Fnimbus-socialite) | v0.8.0 |  | OAuth 2 social login for Nimbus account routes, over league/oauth2-client. |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-tenancy](https://www.nuget.org/packages/pushinbr%2Fnimbus-tenancy) | v0.8.0 |  | Tenant resolution middleware and Arcano tenant scopes for Nimbus. |
| 2026-12-02 18:31:49 | [pushinbr/nimbus-view](https://www.nuget.org/packages/pushinbr%2Fnimbus-view) | v0.8.0 |  | Blade-like `*.nim.php` templates, components and the view() helper for Nimbus. |
| 2026-12-02 19:01:42 | [kalamuna/sharefile-api](https://www.nuget.org/packages/kalamuna%2Fsharefile-api) | 2.0.0 | Jan Willem Kaper | A minimal implementation of ShareFile Api |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
