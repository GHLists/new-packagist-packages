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

## Latest list — 2026-12-19 04:23 UTC

New packages created between 2026-12-19 03:22 UTC and 2026-12-19 04:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T04-23-14-088568Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 03:54:26 | [splitstack/shaper](https://www.nuget.org/packages/splitstack%2Fshaper) | v0.1.0 | EmilienKopp | Declare a field's shape once with Laravel rule syntax; the same declaration bot… |
| 2026-12-19 04:01:34 | [a2a-forge/core](https://www.nuget.org/packages/a2a-forge%2Fcore) | 1.0.0 | A2A Forge contributors | Framework-independent PHP core for the Agent2Agent (A2A) protocol: native proto… |
| 2026-12-19 04:01:39 | [a2a-forge/client-http](https://www.nuget.org/packages/a2a-forge%2Fclient-http) | 1.0.0 | A2A Forge contributors | Bounded HTTP transport for A2A Forge: PSR-18 client with enforced per-request t… |
| 2026-12-19 04:01:44 | [a2a-forge/client](https://www.nuget.org/packages/a2a-forge%2Fclient) | 1.0.0 | A2A Forge contributors | Native A2A protocol client for A2A Forge CORE: JSON-RPC client implementing A2a… |
| 2026-12-19 04:01:48 | [a2a-forge/storage-sqlite](https://www.nuget.org/packages/a2a-forge%2Fstorage-sqlite) | 1.0.0 | A2A Forge contributors | SQLite/PDO implementation of the A2A Forge CORE task-store contract (A2aForge\C… |
| 2026-12-19 04:01:53 | [a2a-forge/mezzio](https://www.nuget.org/packages/a2a-forge%2Fmezzio) | 1.0.0 | A2A Forge contributors | Mezzio/PSR-15 integration for A2A Forge CORE: protocol handlers (JSON-RPC and H… |
| 2026-12-19 04:09:09 | [ismailelbery/laravel-transaction-guard](https://www.nuget.org/packages/ismailelbery%2Flaravel-transaction-guard) | v0.1.0 | Ismail Elbery | Detect Laravel HTTP client calls made while a database transaction is still ope… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
