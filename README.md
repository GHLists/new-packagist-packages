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

## Latest list — 2026-12-11 18:22 UTC

New packages created between 2026-12-11 17:19 UTC and 2026-12-11 18:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T18-22-37-612756Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 17:38:09 | [sonuyadav/laravel-ai-agent](https://www.nuget.org/packages/sonuyadav%2Flaravel-ai-agent) | v0.1.0 | Sonu Yadav | Controlled AI agents for Laravel: tool calling with Claude or OpenAI, human app… |
| 2026-12-11 17:47:26 | [gemvc/mesh-contracts](https://www.nuget.org/packages/gemvc%2Fmesh-contracts) | 0.1.0 | Ali Khorsandfard | Framework-agnostic contracts for the GEMVC Mesh. Nodes, membership, manifests,… |
| 2026-12-11 17:59:18 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.13.7 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |
| 2026-12-11 17:59:41 | [dhyabi2/shopware-ucp-nano](https://www.nuget.org/packages/dhyabi2%2Fshopware-ucp-nano) | 0.1.0 | dhyabi2 | Registers the io.github.dhyabi2.nano UCP payment handler (pay by one confirmed… |
| 2026-12-11 18:02:33 | [tualo/system-settings](https://www.nuget.org/packages/tualo%2Fsystem-settings) | 1.0.3 |  | Central settings with optional approval quorums for Tualo Office |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
