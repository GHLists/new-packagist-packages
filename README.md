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

## Latest list — 2026-12-08 17:19 UTC

New packages created between 2026-12-08 16:22 UTC and 2026-12-08 17:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T17-19-21-117428Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 16:27:10 | [codeconjure/simplepay](https://www.nuget.org/packages/codeconjure%2Fsimplepay) | 0.1.0 |  | OTP SimplePay v2 protocol client — framework and Payum independent |
| 2026-12-08 16:29:31 | [vinoc/omni](https://www.nuget.org/packages/vinoc%2Fomni) | v1.3.0 |  | Official PHP SDK for the Vinoc Omni messaging API (SMS, numbers, lookups, webho… |
| 2026-12-08 16:31:10 | [codeconjure/simplepay-payum](https://www.nuget.org/packages/codeconjure%2Fsimplepay-payum) | 0.1.0 |  | Payum gateway for OTP SimplePay v2 — Sylius independent |
| 2026-12-08 16:36:12 | [codeconjure/simplepay-sylius-plugin](https://www.nuget.org/packages/codeconjure%2Fsimplepay-sylius-plugin) | 0.1.0 |  | Sylius plugin for OTP SimplePay v2 payments |
| 2026-12-08 16:38:26 | [nicodeboer/laravel-keycloak-mcp](https://www.nuget.org/packages/nicodeboer%2Flaravel-keycloak-mcp) | V0.1.0 | Nico de Boer | Secure Laravel MCP servers with Keycloak: OAuth 2.1 protected resource metadata… |
| 2026-12-08 16:41:48 | [componenta/number](https://www.nuget.org/packages/componenta%2Fnumber) | v1.0.0 |  | Strict numeric parsing, comparison and checked arithmetic for PHP. |
| 2026-12-08 16:47:29 | [magemailer/module-smtp](https://www.nuget.org/packages/magemailer%2Fmodule-smtp) | 1.0.0 | MageMailer | MageMailer — Smart SMTP & Email Logger for Magento 2. Configure any SMTP provid… |
| 2026-12-08 16:57:58 | [rubenjisan/jisanareas](https://www.nuget.org/packages/rubenjisan%2Fjisanareas) | v0.1.0 |  | Librería de áreas 3D con prioridades y permisos para PocketMine-MP 5.x (virion… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
