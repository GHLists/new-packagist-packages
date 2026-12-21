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

## Latest list — 2026-12-21 14:19 UTC

New packages created between 2026-12-21 13:19 UTC and 2026-12-21 14:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T14-19-25-249093Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 13:21:17 | [adachsoft/draftboard-tool](https://www.nuget.org/packages/adachsoft%2Fdraftboard-tool) | v0.1.0 | Arkadiusz Adach | AI tool for saving, reading, listing and deleting adachsoft/draftboard graphs. |
| 2026-12-21 13:27:53 | [tobento/service-checkout](https://www.nuget.org/packages/tobento%2Fservice-checkout) | 2.0 | Tobias Strub | Checkout (commerce) service for PHP applications. |
| 2026-12-21 13:38:54 | [qubrics/gateway](https://www.nuget.org/packages/qubrics%2Fgateway) | v1.0.0 |  | Generated PHP client for the Qubrics Gateway API. |
| 2026-12-21 13:40:17 | [pqc-agility/pqc-agility](https://www.nuget.org/packages/pqc-agility%2Fpqc-agility) | v0.1.0-beta.2 |  | Post-quantum cryptographic agility for application data: protect fields, logs,… |
| 2026-12-21 13:49:18 | [onzekapel/ok-deployer](https://www.nuget.org/packages/onzekapel%2Fok-deployer) | v1.0.0 |  | Shared Deployer recipes and deploy-time helpers for our projects. |
| 2026-12-21 13:54:47 | [datomatic/laravel-health-mcp](https://www.nuget.org/packages/datomatic%2Flaravel-health-mcp) | v1.0.0 |  | Read-only MCP server to let AI assistants read the real-time health of a Larave… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
