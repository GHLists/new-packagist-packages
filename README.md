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

## Latest list — 2026-11-29 14:20 UTC

New packages created between 2026-11-29 13:22 UTC and 2026-11-29 14:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T14-20-52-061854Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 13:29:06 | [bazzastyle/bazzauserbot](https://www.nuget.org/packages/bazzastyle%2Fbazzauserbot) | 1.1.1 |  | Framework per userbot Telegram sopra MadelineProto, con API in stile BazzaBot. |
| 2026-11-29 13:37:27 | [andrexdd/discussion-export](https://www.nuget.org/packages/andrexdd%2Fdiscussion-export) | v1.0.0 | andre | Export any discussion as Markdown, HTML or PDF. One click, no dependencies. |
| 2026-11-29 13:38:28 | [lucassdoro/filament-sheetpilot](https://www.nuget.org/packages/lucassdoro%2Ffilament-sheetpilot) | v1.0.0 | Lucas Dóro | Excel and CSV import action for Filament, compatible with the eightynine/filame… |
| 2026-11-29 13:42:12 | [delgraf/module-option-image-scope](https://www.nuget.org/packages/delgraf%2Fmodule-option-image-scope) | v1.0.0 | Delgraf | Store view scoped option value images for MageWorx Advanced Product Options on… |
| 2026-11-29 13:49:59 | [lumiza/image-captcha](https://www.nuget.org/packages/lumiza%2Fimage-captcha) | 1.4.0 | LuMiza | 独立可用的图形验证码 / 点选验证码 / 逻辑验证码组件，无框架依赖；统一门面按类型分派，支持 PDO、Db、内存等多种存储驱动。 |
| 2026-11-29 14:05:06 | [pulmonata/eet](https://www.nuget.org/packages/pulmonata%2Feet) | 1.1.0 | Jiri Smach; Pulmonata | PHP 8.4+ client for Czech EET 2.0 (interface 4.1) with sale validation, SOAP/WS… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
