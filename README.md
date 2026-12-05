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

## Latest list — 2026-12-05 07:20 UTC

New packages created between 2026-12-05 06:20 UTC and 2026-12-05 07:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T07-20-20-480468Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 06:37:30 | [doppar/inertia-bridge](https://www.nuget.org/packages/doppar%2Finertia-bridge) | v4.0 | Mahedi Hasan | Inertia.js server-side adapter for the Doppar framework |
| 2026-12-05 06:40:19 | [flowabbit/flowabbit-php](https://www.nuget.org/packages/flowabbit%2Fflowabbit-php) | v1.0.0 | FLOWABBIT PTE. LTD. | Flowabbit logistics open API PHP SDK |
| 2026-12-05 06:40:34 | [adachsoft/agent-run-tool](https://www.nuget.org/packages/adachsoft%2Fagent-run-tool) | v0.1.0 | Arkadiusz Adach | AI tool (adachsoft/ai-tool-call SPI) that lets a supervisor run host agents asy… |
| 2026-12-05 07:01:29 | [adt/mpdf](https://www.nuget.org/packages/adt%2Fmpdf) | v1.0.0 |  | mPDF without network access - factory with safe defaults and an HTTP client tha… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
