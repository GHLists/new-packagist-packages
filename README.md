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

## Latest list — 2026-12-09 17:21 UTC

New packages created between 2026-12-09 16:20 UTC and 2026-12-09 17:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T17-21-02-902677Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 16:47:26 | [codeq/video-preview-property-editor](https://www.nuget.org/packages/codeq%2Fvideo-preview-property-editor) | 0.1.0 | Roland Schütz | Neos inspector editor that takes the preview image of a video from a frame of t… |
| 2026-12-09 16:51:29 | [buriti8/support](https://www.nuget.org/packages/buriti8%2Fsupport) | 12.0.0 | ARCANEDEV | Fork from arcanedev/support. ARCANEDEV Support Helpers |
| 2026-12-09 17:00:43 | [goodgoshstudio/return-adjusted-cpa](https://www.nuget.org/packages/goodgoshstudio%2Freturn-adjusted-cpa) | v0.1.0 |  | Model first-order acquisition cost ceilings for ecommerce campaigns after retur… |
| 2026-12-09 17:05:34 | [susantokun/lir-kit](https://www.nuget.org/packages/susantokun%2Flir-kit) | v1.0.0 |  | Email-code (OTP) sign-in, sender email settings and templates, sidebar menu edi… |
| 2026-12-09 17:05:34 | [susantokun/lir-starter](https://www.nuget.org/packages/susantokun%2Flir-starter) | v1.0.0 |  | Starter kit Laravel yang dipasang oleh lir-kit: Inertia, React, shadcn (Base UI… |
| 2026-12-09 17:08:04 | [alibabacloud/drds-20160506](https://www.nuget.org/packages/alibabacloud%2Fdrds-20160506) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud Distributed Relational Database Service (20160506) SDK Library fo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
