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

## Latest list — 2026-12-22 13:22 UTC

New packages created between 2026-12-22 12:22 UTC and 2026-12-22 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T13-22-26-319783Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 12:23:06 | [pw/bpjs](https://www.nuget.org/packages/pw%2Fbpjs) | v2.1.0 | Purwadi | Bpjs Vclaim Integration |
| 2026-12-22 12:28:22 | [hosni/scramble-model-examples](https://www.nuget.org/packages/hosni%2Fscramble-model-examples) | v0.1.0 | Hossein Hosni | Generate OpenAPI examples in Scramble from Laravel model factories and custom e… |
| 2026-12-22 12:48:39 | [survos/ner](https://www.nuget.org/packages/survos%2Fner) | 2.47.49 |  | Local named entity recognition with source spans for PHP |
| 2026-12-22 12:52:18 | [jonathannaylor/abstract-check](https://www.nuget.org/packages/jonathannaylor%2Fabstract-check) | v1.0.0 | Jonathan Naylor | Check a dissertation or thesis abstract for length, future tense, citations, un… |
| 2026-12-22 13:02:30 | [sydgren/laravel-ai-harness](https://www.nuget.org/packages/sydgren%2Flaravel-ai-harness) | v0.1.0 |  | A fast, uncompromising AI harness for Laravel: code quality, security, database… |
| 2026-12-22 13:18:06 | [matecat/jagua-psr-http](https://www.nuget.org/packages/matecat%2Fjagua-psr-http) | v1.0.1 | Domenico Lupinetti | PSR-15 request handler for the Jagua router: it dispatches PSR-7 requests to Re… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
