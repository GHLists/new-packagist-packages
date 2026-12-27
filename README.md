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

## Latest list — 2026-12-27 12:19 UTC

New packages created between 2026-12-27 11:19 UTC and 2026-12-27 12:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T12-19-45-520876Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 11:20:08 | [thamey/cakephp-openid](https://www.nuget.org/packages/thamey%2Fcakephp-openid) | v0.1.0-beta |  | OpenID Connect authenticator plugin for CakePHP 5 authentication framework |
| 2026-12-27 11:32:22 | [ptkrisnaanggara/nirnama](https://www.nuget.org/packages/ptkrisnaanggara%2Fnirnama) | v0.1.0 |  | Detect and mask Indonesian personal identifiers (NIK, NPWP, NITKU, mobile numbe… |
| 2026-12-27 11:45:43 | [adachsoft/text-to-audio-tool](https://www.nuget.org/packages/adachsoft%2Ftext-to-audio-tool) | v0.1.0 | Arkadiusz Adach | AI agent tool (adachsoft/ai-tool-call SPI adapter) that turns text or a text fi… |
| 2026-12-27 12:01:57 | [mailzeno/mailzeno](https://www.nuget.org/packages/mailzeno%2Fmailzeno) | v0.1.0 |  | Official PHP SDK for the MailZeno email API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
