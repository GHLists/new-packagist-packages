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

## Latest list — 2026-12-05 08:19 UTC

New packages created between 2026-12-05 07:20 UTC and 2026-12-05 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T08-19-51-611454Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 07:49:10 | [dopic/passport-specs](https://www.nuget.org/packages/dopic%2Fpassport-specs) | v1.0.0 | Dopic Studio | Official passport, visa, and ID photo specifications for 121 countries (dimensi… |
| 2026-12-05 07:54:27 | [adruvo/einvoice-sk](https://www.nuget.org/packages/adruvo%2Feinvoice-sk) | v0.4.0 |  | Slovak e-invoices (eFaktúra 2027) in PHP: create, validate, import and send Pep… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
