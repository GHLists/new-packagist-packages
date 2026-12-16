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

## Latest list — 2026-12-16 17:19 UTC

New packages created between 2026-12-16 16:19 UTC and 2026-12-16 17:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T17-19-51-922949Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 16:31:55 | [sponsorhub/laravel-sdk](https://www.nuget.org/packages/sponsorhub%2Flaravel-sdk) | v1.0.0 |  | Official SponsorHub PHP / Laravel SDK for serving ads, tracking impressions/cli… |
| 2026-12-16 16:45:40 | [gouveatech/webhook](https://www.nuget.org/packages/gouveatech%2Fwebhook) | v0.1.1 |  | A lightweight, secure and framework-agnostic PHP webhook toolkit for signing, v… |
| 2026-12-16 16:49:03 | [kariricode/email](https://www.nuget.org/packages/kariricode%2Femail) | v1.0.0 | Walmir Silva | Email for KaririCode: an immutable, checked message model, a MIME writer that e… |
| 2026-12-16 16:52:21 | [wegmeister/altcha](https://www.nuget.org/packages/wegmeister%2Faltcha) | 0.0.1 |  | ALTCHA captcha for Neos.Form, Neos.Form.Builder and Neos.Fusion.Form |
| 2026-12-16 16:58:20 | [gouveatech/mailer](https://www.nuget.org/packages/gouveatech%2Fmailer) | v0.1.0 | Angelo Gouvêa | A secure, lightweight and framework-agnostic PHP mailer with SMTP transport, TL… |
| 2026-12-16 17:06:28 | [cloudcatch/statamic-translator](https://www.nuget.org/packages/cloudcatch%2Fstatamic-translator) | v1.0.0 | David Jensen | Automatic multilingual translation for Statamic. Translates final rendered HTML… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
