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

## Latest list — 2027-01-02 11:20 UTC

New packages created between 2027-01-02 10:19 UTC and 2027-01-02 11:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T11-20-34-420936Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 10:35:20 | [simplarix/laravel-cli-ai](https://www.nuget.org/packages/simplarix%2Flaravel-cli-ai) | 1.0.0 | Simplarix | Use Claude Code, OpenAI Codex and Google Antigravity from Laravel with your own… |
| 2027-01-02 10:51:20 | [layer7-monster/laravel](https://www.nuget.org/packages/layer7-monster%2Flaravel) | 1.0.1 | layer7.monster | See which bots load your Laravel application, and refuse, slow or ask to leave… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
