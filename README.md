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

## Latest list — 2026-12-20 19:48 UTC

New packages created between 2026-12-20 18:21 UTC and 2026-12-20 19:48 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T19-48-02-447088Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 18:30:54 | [yampdf/yampdf](https://www.nuget.org/packages/yampdf%2Fyampdf) | 0.13.1 |  | YamPdf PHP binding distributed from the YamPdf monorepo root. |
| 2026-12-20 18:33:07 | [sabbirahmed/company-chat](https://www.nuget.org/packages/sabbirahmed%2Fcompany-chat) | v1.0.0 | Sabbir Ahmed | Ready-to-use floating company knowledge base chatbot for Laravel |
| 2026-12-20 19:10:31 | [hogansdesign/logictapcraft-sources](https://www.nuget.org/packages/hogansdesign%2Flogictapcraft-sources) | v0.1.0-beta.2 |  | Tapcraft Sources, for Logic Tapcraft: what other organizations publish, as valu… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
