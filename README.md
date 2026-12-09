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

## Latest list — 2026-12-09 04:19 UTC

New packages created between 2026-12-09 03:18 UTC and 2026-12-09 04:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T04-19-24-470913Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 03:33:50 | [smindel/silverstripe-rag](https://www.nuget.org/packages/smindel%2Fsilverstripe-rag) | 0.0.0 | Andreas Piening | Silverstripe Retrieval-Augmented Generation (AI) client |
| 2026-12-09 03:36:33 | [jmromias/donetf](https://www.nuget.org/packages/jmromias%2Fdonetf) | v1.0.0 |  | Don Framework (Donetf) — Hybrid PHP + Vanilla JS SPA Starter Framework |
| 2026-12-09 03:50:58 | [psikiyatri-rehberi/site-kiti](https://www.nuget.org/packages/psikiyatri-rehberi%2Fsite-kiti) | v1.0.2 | Psikiyatri Rehberi | Türkiye'deki psikolog, psikolojik danışman ve psikiyatrist web siteleri için JS… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
