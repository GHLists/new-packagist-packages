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

## Latest list — 2026-12-07 12:20 UTC

New packages created between 2026-12-07 11:18 UTC and 2026-12-07 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T12-20-52-307766Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 11:19:25 | [survos/docent-bundle](https://www.nuget.org/packages/survos%2Fdocent-bundle) | 2.47.4 |  | A docent for story-contract (story.v1) documents: tours, exhibits and photo sto… |
| 2026-12-07 11:32:15 | [mirror-and-mountain/aeris-foundations](https://www.nuget.org/packages/mirror-and-mountain%2Faeris-foundations) | v1.0.0-beta.1 |  | Extensible Laravel foundations for the Aeris site management portal. |
| 2026-12-07 11:32:29 | [51degrees/fiftyone.pipeline.translation](https://www.nuget.org/packages/51degrees%2Ffiftyone.pipeline.translation) | 4.6.2 | 51Degrees Engineering | Generic translation engine for the 51Degrees Pipeline API. Translates upstream… |
| 2026-12-07 11:39:10 | [make-web/yii2-turnstile](https://www.nuget.org/packages/make-web%2Fyii2-turnstile) | v1.0.0 | make-web | Cloudflare Turnstile CAPTCHA for Yii 2: form widget, model validator and server… |
| 2026-12-07 11:56:24 | [adachsoft/workflow-step-ai-agent](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-ai-agent) | v0.1.0 | Arkadiusz Adach | AI agent and prompt-template steps for AdachSoft Workflow |
| 2026-12-07 12:07:43 | [yu-dev/language-uk_ua](https://www.nuget.org/packages/yu-dev%2Flanguage-uk_ua) | v1.0.0 | Yuriy Akishin | Ukrainian (uk_UA) language pack for Magento 2: complete storefront translation… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
