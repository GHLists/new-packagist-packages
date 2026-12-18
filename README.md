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

## Latest list — 2026-12-18 08:22 UTC

New packages created between 2026-12-18 07:21 UTC and 2026-12-18 08:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T08-22-06-682902Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 07:23:25 | [mage2expert/hyva-compat-hide-price](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-hide-price) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Hide Price (mage2expert/module-… |
| 2026-12-18 07:31:48 | [mage2expert/hyva-compat-googleonetap](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-googleonetap) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Google One Tap Sign In (mage2ex… |
| 2026-12-18 07:32:58 | [remi-san/minipavi-service-skeleton](https://www.nuget.org/packages/remi-san%2Fminipavi-service-skeleton) | v0.4.0 |  | Skeleton of a Minitel service built on the MiniPavi service framework |
| 2026-12-18 07:48:09 | [adachsoft/secret-cipher-contracts](https://www.nuget.org/packages/adachsoft%2Fsecret-cipher-contracts) | v0.1.0 | Arkadiusz Adach | Contracts for authenticated secret encryption (AEAD): cipher interface, key rot… |
| 2026-12-18 07:48:45 | [vezapi/dialogue-planner](https://www.nuget.org/packages/vezapi%2Fdialogue-planner) | v0.1.0 |  | Plan multi-speaker ElevenLabs V4 requests offline, keep scenes intact and estim… |
| 2026-12-18 07:49:44 | [adachsoft/secret-cipher-sodium](https://www.nuget.org/packages/adachsoft%2Fsecret-cipher-sodium) | v0.1.0 | Arkadiusz Adach | XChaCha20-Poly1305-IETF (libsodium) implementation of adachsoft/secret-cipher-c… |
| 2026-12-18 07:52:16 | [adachsoft/credential-proxy](https://www.nuget.org/packages/adachsoft%2Fcredential-proxy) | v0.1.0 | Arkadiusz Adach | Framework-agnostic PSR-18/PSR-15 proxy that forwards a request to a registered… |
| 2026-12-18 07:56:05 | [mikejw/elib-mdmodule](https://www.nuget.org/packages/mikejw%2Felib-mdmodule) | v1.0.0 | Michael J. Whiting | Allocate a module for markdown file browsing |
| 2026-12-18 07:59:31 | [adachsoft/codegen-php-repository-encryption](https://www.nuget.org/packages/adachsoft%2Fcodegen-php-repository-encryption) | v0.1.0 | Arkadiusz Adach | Generates repository decorators that encrypt write-only fields of domain-model… |
| 2026-12-18 08:16:20 | [ssojet/ssojet-php](https://www.nuget.org/packages/ssojet%2Fssojet-php) | v0.1.0 | SSOJet | Official SSOJet SDK for PHP: OIDC login, Management API client, webhook verific… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
