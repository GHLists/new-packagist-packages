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

## Latest list — 2026-12-20 07:22 UTC

New packages created between 2026-12-20 06:20 UTC and 2026-12-20 07:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T07-22-04-200682Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 06:42:45 | [podvoyskiy/notifier](https://www.nuget.org/packages/podvoyskiy%2Fnotifier) | v0.1.0 | podvoyskiy | simple library for sending alerts via telegram / bark |
| 2026-12-20 07:03:12 | [monkeyscloud/monkeyslegion-webauthn](https://www.nuget.org/packages/monkeyscloud%2Fmonkeyslegion-webauthn) | 1.0.0 | MonkeysCloud | Full WebAuthn/FIDO2 authentication — registration, assertion, CBOR decoding, an… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
