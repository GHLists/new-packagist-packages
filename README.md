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

## Latest list — 2026-12-26 05:21 UTC

New packages created between 2026-12-26 04:20 UTC and 2026-12-26 05:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T05-21-59-853096Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 04:46:20 | [tryhackx/flarum-topic-rating](https://www.nuget.org/packages/tryhackx%2Fflarum-topic-rating) | v2.7.0 | TryHackX | Star ratings for Flarum topics: half stars, a window with the spread of ratings… |
| 2026-12-26 04:55:31 | [runresq/sensor-php](https://www.nuget.org/packages/runresq%2Fsensor-php) | 0.1.0 | RunRESQ | RunRESQ sensor for PHP apps without Laravel: scrubs personal data inside the ap… |
| 2026-12-26 05:01:54 | [ngesend/ngesend-php](https://www.nuget.org/packages/ngesend%2Fngesend-php) | v0.1.0 | ngesend | Official zero-dependency PHP & Laravel SDK for the ngesend transactional email… |
| 2026-12-26 05:03:54 | [sunrice/visual-editor](https://www.nuget.org/packages/sunrice%2Fvisual-editor) | v0.1.0 |  | Visual template editor for Sunrice CMS: edits the site's Blade files in the bro… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
