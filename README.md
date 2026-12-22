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

## Latest list — 2026-12-22 01:19 UTC

New packages created between 2026-12-22 00:20 UTC and 2026-12-22 01:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T01-19-12-715281Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 00:23:11 | [ruvelo/laravel-pivot-events](https://www.nuget.org/packages/ruvelo%2Flaravel-pivot-events) | v1.0.0 | François Bultez | Eloquent events for attach(), detach(), sync(), toggle() and updateExistingPivo… |
| 2026-12-22 00:29:02 | [ruvelo/laravel-dump-server](https://www.nuget.org/packages/ruvelo%2Flaravel-dump-server) | v1.0.0 | François Bultez | Send dump() output to a terminal instead of the page, in Laravel 12 and 13: a d… |
| 2026-12-22 00:45:24 | [pierreminiggio/github-action-run-starter](https://www.nuget.org/packages/pierreminiggio%2Fgithub-action-run-starter) | 1.0.0 |  | Starts a Github Action (workflow_dispatch) run, locates it, waits for completio… |
| 2026-12-22 00:48:01 | [pierreminiggio/github-api-client](https://www.nuget.org/packages/pierreminiggio%2Fgithub-api-client) | 1.0.0 |  | A tiny Github REST API client on top of pierreminiggio/http-transport, shared b… |
| 2026-12-22 00:50:51 | [pierreminiggio/github-release-detailer](https://www.nuget.org/packages/pierreminiggio%2Fgithub-release-detailer) | 1.0.0 |  | Finds a Github release by tag and lists its assets |
| 2026-12-22 00:53:20 | [pierreminiggio/github-release-asset-downloader](https://www.nuget.org/packages/pierreminiggio%2Fgithub-release-asset-downloader) | 1.0.0 |  | Downloads a Github release asset to a local file, without leaking the token to… |
| 2026-12-22 00:55:25 | [pierreminiggio/github-release-deleter](https://www.nuget.org/packages/pierreminiggio%2Fgithub-release-deleter) | 1.0.0 |  | Deletes a Github release (and optionally its git tag) |
| 2026-12-22 01:05:07 | [pierreminiggio/voice-generator](https://www.nuget.org/packages/pierreminiggio%2Fvoice-generator) | 1.0.0 |  | Generates speech in a cloned voice: runs the voice-generator Github Action, wai… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
