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

## Latest list — 2027-01-01 12:19 UTC

New packages created between 2027-01-01 11:20 UTC and 2027-01-01 12:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T12-19-09-705672Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 11:32:10 | [jumphp-extensions/midi](https://www.nuget.org/packages/jumphp-extensions%2Fmidi) | v1.0.0 |  | Pure PHP MIDI player for JumPHP games: parse standard MIDI files, synthesize Ge… |
| 2027-01-01 12:06:31 | [adachsoft/public-api-scanner](https://www.nuget.org/packages/adachsoft%2Fpublic-api-scanner) | v0.1.0 | Arkadiusz Adach | Lists the public API of a PHP package: signatures and PHPDoc of public types, w… |
| 2027-01-01 12:15:39 | [bfsgradar/neos-barrierefreiheitserklaerung](https://www.nuget.org/packages/bfsgradar%2Fneos-barrierefreiheitserklaerung) | v1.0.0 | BFSG-Radar | Barrierefreiheitserklärung nach § 14 BFSG für Neos: Inhaltselement mit den Anga… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
