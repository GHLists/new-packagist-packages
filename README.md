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

## Latest list — 2026-12-21 23:22 UTC

New packages created between 2026-12-21 22:19 UTC and 2026-12-21 23:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T23-22-21-306587Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 22:28:36 | [milpa/form-sessions](https://www.nuget.org/packages/milpa%2Fform-sessions) | v0.1.0 | Rodrigo Vicente - TeamX Agency | Opt-in PSR-15 multi-step forms with scoped server-side drafts, full revalidatio… |
| 2026-12-21 23:03:26 | [darktoolz/yii2-over-tester](https://www.nuget.org/packages/darktoolz%2Fyii2-over-tester) | 1.0.0 | darktoolz | yii2 over tester interface with yaml support |
| 2026-12-21 23:04:26 | [blackcube/webauthn](https://www.nuget.org/packages/blackcube%2Fwebauthn) | 1.0.0 | Philippe Gaultier | Passkeys for Yii3: WebAuthn ceremony options and verification |
| 2026-12-21 23:08:55 | [samjuk/m2-security-suite](https://www.nuget.org/packages/samjuk%2Fm2-security-suite) | v0.0.1 | Sam James | Security monitoring, change auditing and request controls for Magento 2 |
| 2026-12-21 23:10:18 | [fisharebest/encoding](https://www.nuget.org/packages/fisharebest%2Fencoding) | 1.0.0 | Greg Roach | Convert between UTF-8 and legacy character encodings, including GEDCOM ANSEL |
| 2026-12-21 23:13:39 | [wearepixel/laravel-conversions](https://www.nuget.org/packages/wearepixel%2Flaravel-conversions) | v0.1.0 | Pixel | Send server-side conversions from Laravel to Meta, TikTok, Google Ads, LinkedIn… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
