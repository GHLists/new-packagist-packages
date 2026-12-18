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

## Latest list — 2026-12-18 17:23 UTC

New packages created between 2026-12-18 16:22 UTC and 2026-12-18 17:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T17-23-02-494377Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 16:26:49 | [peter9x/laravel-cve-listner](https://www.nuget.org/packages/peter9x%2Flaravel-cve-listner) | v0.3.1 |  | Watches CVE feeds (NVD and OSV) for new vulnerabilities in languages and packag… |
| 2026-12-18 16:35:43 | [mage2expert/hyva-compat-payment-shipping-rules](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-payment-shipping-rules) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Payment & Shipping Rules (mage2… |
| 2026-12-18 16:43:47 | [mage2expert/hyva-compat-rich-snippet](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-rich-snippet) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Rich Snippets (mage2expert/modu… |
| 2026-12-18 16:58:46 | [fflch/moodle-auth_senhaunica](https://www.nuget.org/packages/fflch%2Fmoodle-auth_senhaunica) | 1.0.0 | FFLCH STI | Autenticação do Moodle pela Senha Única USP (OAuth 1.0a) |
| 2026-12-18 17:11:46 | [kishor-rajbanshi/laravel](https://www.nuget.org/packages/kishor-rajbanshi%2Flaravel) | v1.0.0 | Kishor Rajbanshi | The skeleton application for the Laravel framework. |
| 2026-12-18 17:12:16 | [mage2expert/hyva-compat-order-editor](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-order-editor) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Order Editor (mage2expert/modul… |
| 2026-12-18 17:14:42 | [alibabacloud/qwenb2bmed-20261215](https://www.nuget.org/packages/alibabacloud%2Fqwenb2bmed-20261215) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud QwenB2BMed (20261215) SDK Library for PHP |
| 2026-12-18 17:16:03 | [cryptonly/sdk](https://www.nuget.org/packages/cryptonly%2Fsdk) | v1.0.0 |  | Official PHP SDK for the Cryptonly merchant API: invoices, deposits, withdrawal… |
| 2026-12-18 17:17:52 | [alibabacloud/qwenb2bchat-20261215](https://www.nuget.org/packages/alibabacloud%2Fqwenb2bchat-20261215) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud QwenB2BChat (20261215) SDK Library for PHP |
| 2026-12-18 17:20:20 | [orbel/framework](https://www.nuget.org/packages/orbel%2Fframework) | v0.1.0 |  | Orbel core: a lightweight, AI-friendly, API-first PHP framework. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
