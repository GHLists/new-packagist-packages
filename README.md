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

## Latest list — 2026-12-08 22:19 UTC

New packages created between 2026-12-08 21:22 UTC and 2026-12-08 22:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T22-19-06-762592Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 21:26:57 | [wispr/database](https://www.nuget.org/packages/wispr%2Fdatabase) | v0.1.0-alpha |  | Zero-dependency PDO connections, a bound-value query builder, a schema builder… |
| 2026-12-08 21:27:34 | [flytachi/winter-ai](https://www.nuget.org/packages/flytachi%2Fwinter-ai) | v1.0.0 | Flytachi | Guides for AI assistants (Claude Code, Codex, Cursor) writing Winter applicatio… |
| 2026-12-08 21:31:39 | [phpspec/symfony-bridge](https://www.nuget.org/packages/phpspec%2Fsymfony-bridge) | 1.0.0 |  | Fast, isolated phpspec specs for Symfony and Doctrine applications |
| 2026-12-08 21:34:46 | [besmartand-pro/mypassport.network-client](https://www.nuget.org/packages/besmartand-pro%2Fmypassport.network-client) | v0.1.1 |  | Framework-independent OAuth/OIDC and GraphQL client for mypassport.network |
| 2026-12-08 21:38:32 | [wispr/core](https://www.nuget.org/packages/wispr%2Fcore) | v0.1.0-alpha |  | A PHP 8.6 framework that describes itself in one file you can read. |
| 2026-12-08 22:05:09 | [wispr/app](https://www.nuget.org/packages/wispr%2Fapp) | v0.1.0-alpha |  | A Wispr application skeleton: one feature folder, one map, no magic at boot. |
| 2026-12-08 22:16:56 | [danilovl/profiler-sql-visualizer-bundle](https://www.nuget.org/packages/danilovl%2Fprofiler-sql-visualizer-bundle) | v0.0.1 |  | Symfony profiler panel that visualizes every SQL query of a request: animated r… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
