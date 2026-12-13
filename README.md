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

## Latest list — 2026-12-13 20:20 UTC

New packages created between 2026-12-13 19:22 UTC and 2026-12-13 20:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T20-20-02-898735Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 19:26:15 | [copytop/neos-crypto-widgets](https://www.nuget.org/packages/copytop%2Fneos-crypto-widgets) | v0.1.0 | copy.top | Live crypto widgets for Neos CMS: the coins top traders are buying, a trader le… |
| 2026-12-13 19:42:30 | [afcanop/dompdf](https://www.nuget.org/packages/afcanop%2Fdompdf) | v3.2.1 | The Dompdf Community | Fork of dompdf, a CSS 2.1 compliant HTML to PDF converter, with CSS Flexbox and… |
| 2026-12-13 19:42:41 | [adachsoft/pay-per-call-contracts](https://www.nuget.org/packages/adachsoft%2Fpay-per-call-contracts) | v0.1.0 | Arkadiusz Adach | Protocol- and transport-independent contracts for pay-per-call (HTTP 402) payme… |
| 2026-12-13 19:44:31 | [psr-discovery/simple-cache-implementations](https://www.nuget.org/packages/psr-discovery%2Fsimple-cache-implementations) | 1.0.0 | Evan Sims | Lightweight library that discovers available PSR-16 Simple Cache implementation… |
| 2026-12-13 19:47:16 | [bhaveshkapre19/custom-php-mvc-framework](https://www.nuget.org/packages/bhaveshkapre19%2Fcustom-php-mvc-framework) | v1.0.1 |  | MTB (My Technical Blog) - Modernized PHP 8.3 Custom MVC Framework |
| 2026-12-13 19:53:19 | [damienharper/auditor-mcp](https://www.nuget.org/packages/damienharper%2Fauditor-mcp) | 1.0.0 | Damien Harper | Read-only MCP (Model Context Protocol) server for the auditor audit log: lets a… |
| 2026-12-13 20:08:24 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.91.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
