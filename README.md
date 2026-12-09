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

## Latest list — 2026-12-09 01:21 UTC

New packages created between 2026-12-09 00:22 UTC and 2026-12-09 01:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T01-21-53-572976Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 00:27:04 | [componenta/collection](https://www.nuget.org/packages/componenta%2Fcollection) | v1.0.0 |  | Immutable, generic and optionally runtime-checked collections for PHP. |
| 2026-12-09 00:56:36 | [componenta/lock](https://www.nuget.org/packages/componenta%2Flock) | v1.0.0 |  | Explicit lock ownership and renewable lease contracts for PHP |
| 2026-12-09 00:56:37 | [componenta/notification](https://www.nuget.org/packages/componenta%2Fnotification) | v1.0.0 |  | Transport-independent notification routing and explicit submission outcomes. |
| 2026-12-09 00:57:47 | [componenta/retry](https://www.nuget.org/packages/componenta%2Fretry) | v1.0.0 |  | Bounded synchronous retries with explicit outcome classification and monotonic… |
| 2026-12-09 01:01:57 | [componenta/mail](https://www.nuget.org/packages/componenta%2Fmail) | v1.0.0 |  | Transport-independent electronic mail messages, envelopes and submission contra… |
| 2026-12-09 01:01:57 | [componenta/state-machine](https://www.nuget.org/packages/componenta%2Fstate-machine) | v1.0.0 |  | Enum-based, stateless finite state machine with explicit guarded transitions |
| 2026-12-09 01:10:03 | [componenta/lock-redis](https://www.nuget.org/packages/componenta%2Flock-redis) | v1.0.0 |  | Atomic shared and exclusive Redis leases for Componenta Lock |
| 2026-12-09 01:15:24 | [iamdigitalservices/magento-fido-webauthn-passkey-two-factor-auth](https://www.nuget.org/packages/iamdigitalservices%2Fmagento-fido-webauthn-passkey-two-factor-auth) | 1.0.0 | Sixto Martin Garcia | Passkey as a provider of Magento Two-Factor Authentication: administrators conf… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
