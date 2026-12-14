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

## Latest list — 2026-12-14 19:19 UTC

New packages created between 2026-12-14 18:19 UTC and 2026-12-14 19:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T19-19-47-566757Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 18:21:57 | [davix/module-clerk-hyva](https://www.nuget.org/packages/davix%2Fmodule-clerk-hyva) | 1.0.0 | Davix | Hyvä compatibility for the Clerk.io Magento 2 extension (clerk/magento2). Track… |
| 2026-12-14 18:27:13 | [google/protobuf-ext](https://www.nuget.org/packages/google%2Fprotobuf-ext) | v5.37.0 |  | Protocol Buffers PHP Extension |
| 2026-12-14 19:03:54 | [foamycastle/counter](https://www.nuget.org/packages/foamycastle%2Fcounter) | 0.1.1 |  | A library of objects that count |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
