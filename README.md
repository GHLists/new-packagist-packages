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

## Latest list — 2026-12-31 17:20 UTC

New packages created between 2026-12-31 16:21 UTC and 2026-12-31 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T17-20-05-679098Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 16:27:27 | [doppar/desk](https://www.nuget.org/packages/doppar%2Fdesk) | v4.0.0 | Mahedi Hasan | An admin panel for Doppar with a data grid you filter by typing. |
| 2026-12-31 16:57:18 | [mr-dlef/phpstan-baseline-triage](https://www.nuget.org/packages/mr-dlef%2Fphpstan-baseline-triage) | v0.1.0 | Denis Favreau | Tells you what to fix first in a PHPStan baseline: groups errors by root cause,… |
| 2026-12-31 17:04:56 | [zloizaya/yii2-aigateway](https://www.nuget.org/packages/zloizaya%2Fyii2-aigateway) | v1.0.0 | Sergey Demin | Provider-agnostic AI gateway module for Yii2: OpenAI-compatible chat, embedding… |
| 2026-12-31 17:08:40 | [adachsoft/code-operations-nodejs](https://www.nuget.org/packages/adachsoft%2Fcode-operations-nodejs) | v0.1.0 | Arkadiusz Adach | JavaScript and Node.js project validation, testing and execution for the AdachS… |
| 2026-12-31 17:12:39 | [adachsoft/code-operations-python](https://www.nuget.org/packages/adachsoft%2Fcode-operations-python) | v0.1.0 | Arkadiusz Adach | Python 3 project validation, testing and execution for the AdachSoft code opera… |
| 2026-12-31 17:17:15 | [tecnofalls/writefalls](https://www.nuget.org/packages/tecnofalls%2Fwritefalls) | v0.1.0 | Alberto Sanchez | Publish and query filesystem-based Markdown content with multilingual support a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
