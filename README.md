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

## Latest list — 2026-12-05 15:20 UTC

New packages created between 2026-12-05 14:22 UTC and 2026-12-05 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T15-20-15-643085Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 14:31:49 | [qwikipay/qwikipay-php](https://www.nuget.org/packages/qwikipay%2Fqwikipay-php) | v1.0.0 |  | QwikiPay payments for PHP servers |
| 2026-12-05 14:34:33 | [fantasticmachine/craft-twig-snippets](https://www.nuget.org/packages/fantasticmachine%2Fcraft-twig-snippets) | 1.0.0 |  | Copy ready-made Twig snippets for sections, entry types and fields from the Cra… |
| 2026-12-05 14:38:05 | [superslice-co/superslice-php](https://www.nuget.org/packages/superslice-co%2Fsuperslice-php) | v0.1.0 |  | Official PHP library for the Superslice API: slice 3D models on real slicer eng… |
| 2026-12-05 15:11:46 | [compertme/password-policy](https://www.nuget.org/packages/compertme%2Fpassword-policy) | v1.0.0 | Hesham Ghoniem; CompertMe | Framework-agnostic password policy for PHP, based on NIST SP 800-63B. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
