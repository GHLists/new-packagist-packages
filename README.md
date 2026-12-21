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

## Latest list — 2026-12-21 15:19 UTC

New packages created between 2026-12-21 14:19 UTC and 2026-12-21 15:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T15-19-41-714006Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 14:22:09 | [roeia/arab-dev-kit](https://www.nuget.org/packages/roeia%2Farab-dev-kit) | v1.0.0 | Roeia | Roeia Arab Dev Kit for PHP & Laravel — Saudi/Egyptian/Arab validators, formatte… |
| 2026-12-21 14:23:24 | [roeia/fake-arabic](https://www.nuget.org/packages/roeia%2Ffake-arabic) | v1.0.0 | Roeia | Seeded, deterministic fake Arabic commerce data for Saudi & Egyptian apps: peop… |
| 2026-12-21 14:25:27 | [roeia/invoice-kit](https://www.nuget.org/packages/roeia%2Finvoice-kit) | v1.0.0 | Roeia | Roeia Invoice Kit for PHP — unified Saudi ZATCA + Egyptian ETA e-invoicing: inv… |
| 2026-12-21 14:25:41 | [roeia/arabic-search](https://www.nuget.org/packages/roeia%2Farabic-search) | v1.0.0 | Roeia | Roeia Arabic Search Kit for PHP — Arabic-aware in-memory search that forgives h… |
| 2026-12-21 14:25:43 | [ganakix/ganakix](https://www.nuget.org/packages/ganakix%2Fganakix) | v0.1.0 | Ganakix | A thin PHP client for the Ganakix astrology API: one method per route. |
| 2026-12-21 15:01:03 | [onpay/dompdf-go](https://www.nuget.org/packages/onpay%2Fdompdf-go) | v0.1.0 |  | HTML to PDF for PHP and Laravel: the dompdf API and a drop-in replacement for b… |
| 2026-12-21 15:09:18 | [adachsoft/image-generate-tool](https://www.nuget.org/packages/adachsoft%2Fimage-generate-tool) | v0.1.0 | Arkadiusz Adach | Provider-neutral image_generate AI tool for project-sandboxed image generation. |
| 2026-12-21 15:09:18 | [skeeks/cms-ai](https://www.nuget.org/packages/skeeks%2Fcms-ai) | 1.0.0 |  | SkeekS AI chat panel for SkeekS CMS sites |
| 2026-12-21 15:09:24 | [skeeks/cms-ai-service](https://www.nuget.org/packages/skeeks%2Fcms-ai-service) | 1.0.0 |  | SkeekS AI central service |
| 2026-12-21 15:13:45 | [ombimo/laravel-paygate](https://www.nuget.org/packages/ombimo%2Flaravel-paygate) | v0.1.0 | Bimo Aji Pamungkas |  |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
