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

## Latest list — 2026-12-23 00:21 UTC

New packages created between 2026-12-22 23:20 UTC and 2026-12-23 00:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T00-21-34-862357Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 23:32:08 | [noerd/framework](https://www.nuget.org/packages/noerd%2Fframework) | v0.2.0 | Johannes Brock | YAML-driven framework for multi-tenant Laravel applications on Inertia: resourc… |
| 2026-12-22 23:32:14 | [noerd/mcp-php](https://www.nuget.org/packages/noerd%2Fmcp-php) | v0.2.0 |  | The MCP endpoint of noerd/framework applications: an assistant such as Claude w… |
| 2026-12-22 23:32:16 | [b13/anchors](https://www.nuget.org/packages/b13%2Fanchors) | 1.0.0 | b13 GmbH | Readable jump anchors for TYPO3 content elements: #pricing instead of #c123, wi… |
| 2026-12-22 23:33:02 | [siteinel/core](https://www.nuget.org/packages/siteinel%2Fcore) | v1.1.1 | James Johnson | Shared Siteinel core for plugins and packages |
| 2026-12-22 23:36:53 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.114.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-22 23:38:12 | [siteinel/laravel](https://www.nuget.org/packages/siteinel%2Flaravel) | v0.1.0-beta.4 | James Johnson | Keeps AI bots out of Laravel sites |
| 2026-12-22 23:42:13 | [siteinel/guard](https://www.nuget.org/packages/siteinel%2Fguard) | v0.1.1-beta.1 | James Johnson | Siteinel AI bot protection module for InEngine |
| 2026-12-22 23:42:14 | [siteinel/laravel-ui](https://www.nuget.org/packages/siteinel%2Flaravel-ui) | v0.1.0-beta.2 |  | Settings screen for Siteinel on Laravel |
| 2026-12-22 23:45:04 | [siteinel/guard-ui](https://www.nuget.org/packages/siteinel%2Fguard-ui) | v0.1.1-beta.1 |  | Settings screen for Siteinel as an InEngine module |
| 2026-12-22 23:51:38 | [noerd/agents-php](https://www.nuget.org/packages/noerd%2Fagents-php) | v0.2.0 |  | AI run logging, budgets, human-in-the-loop confirmations and agents with record… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
