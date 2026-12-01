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

## Latest list — 2026-12-01 12:20 UTC

New packages created between 2026-12-01 11:22 UTC and 2026-12-01 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T12-20-28-747753Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 11:25:43 | [coolsam/filament-chrome](https://www.nuget.org/packages/coolsam%2Ffilament-chrome) | v1.0.0 | Sam Maosa | Customize Filament's chrome. Themes own the look; navigation modes own the layo… |
| 2026-12-01 11:32:34 | [alibabacloud/qwenb2bmed-20261201](https://www.nuget.org/packages/alibabacloud%2Fqwenb2bmed-20261201) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud QwenB2BMed (20261201) SDK Library for PHP |
| 2026-12-01 11:41:01 | [juggernautsei/oe-module-fiserv-cc](https://www.nuget.org/packages/juggernautsei%2Foe-module-fiserv-cc) | v1.0.0 | Sherwin Gaddis | OpenEMR Fiserv/Clover credit card processing module |
| 2026-12-01 11:42:51 | [heroku/applink](https://www.nuget.org/packages/heroku%2Fapplink) | v0.1.0 |  | Heroku AppLink SDK: parse invocations from Salesforce and look up Heroku AppLin… |
| 2026-12-01 11:48:50 | [vaultody/sdk](https://www.nuget.org/packages/vaultody%2Fsdk) | v0.9.0-rc.1 |  | The official Vaultody SDK for PHP: a method for every documented API operation,… |
| 2026-12-01 11:52:23 | [alauddin020/zkteco](https://www.nuget.org/packages/alauddin020%2Fzkteco) | v2.1.0 | alauddin020 | ZKTeco attendance devices for Laravel: SDK client (old, comm-key and secure 600… |
| 2026-12-01 11:52:40 | [eugene-erg/laravel-syntax-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Flaravel-syntax-icu-i18n-translator) | 1.0.0 |  | Laravel message syntax (:name placeholders, a\|b plurals, {0} and [2,19] conditi… |
| 2026-12-01 11:52:47 | [notascore/sdk](https://www.nuget.org/packages/notascore%2Fsdk) | v0.1.0 | SPEMM Tecnologias LTDA | SDK oficial da Notas Core: API de NFS-e pelo padrão nacional. |
| 2026-12-01 12:09:48 | [inspace/nova-typo3](https://www.nuget.org/packages/inspace%2Fnova-typo3) | v0.1.0 | LUNA B.V. | NOVA publishing for TYPO3: map NOVA content to TYPO3 layouts and receive postin… |
| 2026-12-01 12:10:17 | [x-dep/ai-bundle](https://www.nuget.org/packages/x-dep%2Fai-bundle) | v2.0.0 | x-dep contributors | Russian-language AI assistant core for Symfony: model provider gateway, tools a… |
| 2026-12-01 12:10:51 | [eugene-erg/xliff-formatter-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fxliff-formatter-icu-i18n-translator) | 1.0.0 |  | XLIFF 1.2 and 2.0 translation files for eugene-erg/icu-i18n-translator: source… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
