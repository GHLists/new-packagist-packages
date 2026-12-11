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

## Latest list — 2026-12-11 17:19 UTC

New packages created between 2026-12-11 16:19 UTC and 2026-12-11 17:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T17-19-36-691114Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 16:22:08 | [fridzema/laravel-exact](https://www.nuget.org/packages/fridzema%2Flaravel-exact) | v0.1.0-alpha.1 | Robert Fridzema | Exact Online for Laravel: safe OAuth, encrypted tokens, rate limits and picqer'… |
| 2026-12-11 17:01:37 | [jmfenixdev/php-motion-engine](https://www.nuget.org/packages/jmfenixdev%2Fphp-motion-engine) | v0.1.0 |  | Render seekable HTML animation to MP4: seek a JS timeline frame by frame in hea… |
| 2026-12-11 17:01:40 | [jmfenixdev/php-motion-composition](https://www.nuget.org/packages/jmfenixdev%2Fphp-motion-composition) | v0.1.0 |  | Narrated motion-graphics videos from a composition JSON: scene timing from narr… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
