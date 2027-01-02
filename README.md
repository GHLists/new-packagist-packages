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

## Latest list — 2027-01-02 14:19 UTC

New packages created between 2027-01-02 13:18 UTC and 2027-01-02 14:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T14-19-07-329633Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 13:50:01 | [wszdb/flarum-notification-policy](https://www.nuget.org/packages/wszdb%2Fflarum-notification-policy) | v0.1.0 | wszdb | Allow administrators to force or disable in-app and email notification channels… |
| 2027-01-02 13:59:27 | [blockberg/one-advanced](https://www.nuget.org/packages/blockberg%2Fone-advanced) | v0.2.0 | Yang | Advanced, an optional Collection of Floes for Blockberg that visitors can play… |
| 2027-01-02 14:02:39 | [c975l/story-bundle](https://www.nuget.org/packages/c975l%2Fstory-bundle) | v1.0.0 | Laurent Marquet; 975L Communi… | Symfony bundle to write, read and proofread stories on the c975L core: comics a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
