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

## Latest list — 2026-12-02 22:19 UTC

New packages created between 2026-12-02 21:20 UTC and 2026-12-02 22:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T22-19-13-3542Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 21:25:48 | [pushinbr/nimbus-2fa](https://www.nuget.org/packages/pushinbr%2Fnimbus-2fa) | v0.8.0 |  | TOTP, recovery codes and passkeys (WebAuthn) for Nimbus logins. |
| 2026-12-02 21:25:48 | [pushinbr/nimbus-audit](https://www.nuget.org/packages/pushinbr%2Fnimbus-audit) | v0.8.0 |  | Activity and audit log of Arcano entity changes for Nimbus. |
| 2026-12-02 21:25:48 | [pushinbr/nimbus-permission](https://www.nuget.org/packages/pushinbr%2Fnimbus-permission) | v0.8.0 |  | Roles and permissions with optional teams, Gate integration and route middlewar… |
| 2026-12-02 21:42:21 | [concept7/statamic-mailerlite-connector](https://www.nuget.org/packages/concept7%2Fstatamic-mailerlite-connector) | 0.1.0 | Jan Henk Hazelaar | A Statamic form connector that subscribes form submissions to MailerLite, with… |
| 2026-12-02 21:58:12 | [zinxan/native-web](https://www.nuget.org/packages/zinxan%2Fnative-web) | v0.1.0 |  | Error tracking for Laravel websites and web apps, reported to NativeWatch. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
