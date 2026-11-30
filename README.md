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

## Latest list — 2026-11-30 18:22 UTC

New packages created between 2026-11-30 17:20 UTC and 2026-11-30 18:22 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T18-22-52-12263Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 17:33:03 | [alibabacloud/qwencreate-20261120](https://www.nuget.org/packages/alibabacloud%2Fqwencreate-20261120) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud QwenCreate (20261120) SDK Library for PHP |
| 2026-11-30 17:35:44 | [alibabacloud/waf-openapi-20170930](https://www.nuget.org/packages/alibabacloud%2Fwaf-openapi-20170930) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud waf-openapi (20170930) SDK Library for PHP |
| 2026-11-30 17:43:58 | [runapi-ai/nemotron](https://www.nuget.org/packages/runapi-ai%2Fnemotron) | v0.1.1 | RunAPI | RunAPI Nemotron Composer package for PHP applications |
| 2026-11-30 17:46:22 | [yii2-extensions/ldap](https://www.nuget.org/packages/yii2-extensions%2Fldap) | 0.1.0 |  | Integrate Yii2 with LDAP for login, native models, user synchronization, and gr… |
| 2026-11-30 17:53:21 | [eugene-erg/llm-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fllm-icu-i18n-translator) | 1.0.0 |  | LLM translation provider for eugene-erg/icu-i18n-translator: one translation co… |
| 2026-11-30 18:07:21 | [eugene-erg/claude-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fclaude-icu-i18n-translator) | 1.0.0 |  | Claude translation provider for eugene-erg/icu-i18n-translator: the Anthropic A… |
| 2026-11-30 18:10:11 | [awcodes/critters](https://www.nuget.org/packages/awcodes%2Fcritters) | v1.0.0 | Adam Weston | Small animated companions for Filament panels. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
