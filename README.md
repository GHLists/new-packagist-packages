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

## Latest list — 2026-12-16 15:20 UTC

New packages created between 2026-12-16 14:22 UTC and 2026-12-16 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T15-20-16-723566Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 14:23:25 | [xqkeji/xq-res-image-captcha](https://www.nuget.org/packages/xqkeji%2Fxq-res-image-captcha) | v1.0.2 | xqkeji.cn | 图像字符验证码的PHP的Composer包。 |
| 2026-12-16 14:38:21 | [zandy/zpte-cli](https://www.nuget.org/packages/zandy%2Fzpte-cli) | v0.1.0 |  | ZPTE 一体化 CLI：validate / precompile / audit / 穷举门禁 / lint——用户项目 CI 一条命令接入 |
| 2026-12-16 14:43:44 | [uniquexor/project-reporter](https://www.nuget.org/packages/uniquexor%2Fproject-reporter) | v0.1.0 |  | Collect Composer and npm dependency inventories from lock files |
| 2026-12-16 15:00:05 | [jtargosz/laravel-scorecard](https://www.nuget.org/packages/jtargosz%2Flaravel-scorecard) | v0.1.0 | Jarosław Targosz | Security, performance and reliability scores for your Laravel app, with a READM… |
| 2026-12-16 15:00:18 | [valmiki/messages_replies](https://www.nuget.org/packages/valmiki%2Fmessages_replies) | v1.0.0 |  | Elgg plugin: shows the replies to a message underneath incoming messages in the… |
| 2026-12-16 15:02:29 | [adachsoft/codegen-domain-model](https://www.nuget.org/packages/adachsoft%2Fcodegen-domain-model) | v0.1.0 | Arkadiusz Adach | Read, validate, and derive typed domain model definitions from JSON. |
| 2026-12-16 15:11:49 | [kariricode/openapi](https://www.nuget.org/packages/kariricode%2Fopenapi) | v1.0.0 | Walmir Silva | OpenAPI 3.1 documents for KaririCode: an immutable model, JSON Schema 2020-12 f… |
| 2026-12-16 15:16:36 | [itypo/index-pulse](https://www.nuget.org/packages/itypo%2Findex-pulse) | v0.1.0-beta.1 | Roland Spiersch | IndexNow integration for TYPO3 with automatic URL submission, persistent queue,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
