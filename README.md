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

## Latest list — 2026-12-10 17:20 UTC

New packages created between 2026-12-10 16:19 UTC and 2026-12-10 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T17-20-56-619457Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 16:21:44 | [litepageblocks/page-builder](https://www.nuget.org/packages/litepageblocks%2Fpage-builder) | v0.7.0-alpha.5 |  | Server-side helper for Lite Page Blocks pages: fills data-bound lists and data… |
| 2026-12-10 16:26:25 | [adachsoft/event-ledger-json](https://www.nuget.org/packages/adachsoft%2Fevent-ledger-json) | v0.1.0 | Arkadiusz Adach | Append-only JSON Lines event ledger adapter with file locking and hash-chain su… |
| 2026-12-10 16:28:37 | [adachsoft/secrets-keeper-store-site-settings](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-store-site-settings) | v0.1.0 | Arkadiusz Adach | Encrypted secret storage backed by site-settings with JSON-file ciphertext pers… |
| 2026-12-10 16:29:50 | [kinetis/amphp-adapter](https://www.nuget.org/packages/kinetis%2Famphp-adapter) | v1.0.0 | Alon Noy | amphp HTTP server runtime for Kinetis: one PHP process serves many requests con… |
| 2026-12-10 16:32:15 | [adachsoft/secrets-keeper-sink-uhc](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-sink-uhc) | v0.1.0 | Arkadiusz Adach | A Secrets Keeper sink for storing secrets as environment variables on UHC-manag… |
| 2026-12-10 16:34:22 | [adachsoft/secrets-keeper-executor-http](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-executor-http) | v0.1.0 | Arkadiusz Adach | PSR-18 HTTP operation executor for AdachSoft Secrets Keeper. |
| 2026-12-10 16:40:35 | [adachsoft/secrets-keeper-approval-webauthn](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-approval-webauthn) | v0.1.0 | Arkadiusz Adach | WebAuthn passkey approval verifier for Secrets Keeper access requests. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
