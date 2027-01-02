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

## Latest list — 2027-01-02 08:21 UTC

New packages created between 2027-01-02 07:21 UTC and 2027-01-02 08:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T08-21-00-757074Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 08:09:03 | [wszdb/flarum-see-past-first-post](https://www.nuget.org/packages/wszdb%2Fflarum-see-past-first-post) | 1.0.0 | wszdb | Guests read only the first post; replies stay hidden server-side behind a permi… |
| 2027-01-02 08:19:30 | [wszdb/flarum-money-reward-chunks](https://www.nuget.org/packages/wszdb%2Fflarum-money-reward-chunks) | 1.0.0 | wszdb | Publishes the missing lazy-loaded JS chunks of huoxin/money-reward on Flarum 2. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
