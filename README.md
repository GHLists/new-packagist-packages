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

## Latest list — 2026-11-30 03:21 UTC

New packages created between 2026-11-30 02:22 UTC and 2026-11-30 03:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T03-21-43-632854Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 02:57:57 | [drupal/familyspace](https://www.nuget.org/packages/drupal%2Ffamilyspace) | 1.0.0-alpha1 |  | A private home on the web for a family, with an avatar that knows each of you a… |
| 2026-11-30 02:58:26 | [drupal/schoolspace](https://www.nuget.org/packages/drupal%2Fschoolspace) | 1.0.0-alpha1 |  | A private home on the web for a school, with an avatar tutor that helps student… |
| 2026-11-30 02:58:54 | [drupal/unispace](https://www.nuget.org/packages/drupal%2Funispace) | 1.0.0-alpha1 |  | A home on the web for a university: departments, programmes, courses, researche… |
| 2026-11-30 03:01:16 | [drupal/testspace](https://www.nuget.org/packages/drupal%2Ftestspace) | 1.0.0-alpha1 |  | A private home on the web for a QA team, with an avatar guide that answers from… |
| 2026-11-30 03:05:45 | [drupal/comspace](https://www.nuget.org/packages/drupal%2Fcomspace) | 1.0.0-alpha1 |  | A private home on the web for a company, with an avatar assistant that knows th… |
| 2026-11-30 03:07:51 | [codepulse2020/laravel-captcha](https://www.nuget.org/packages/codepulse2020%2Flaravel-captcha) | v2.0.0 |  | A Laravel package providing unified captcha verification with support for reCAP… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
