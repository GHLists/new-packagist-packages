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

## Latest list — 2026-12-22 16:22 UTC

New packages created between 2026-12-22 15:20 UTC and 2026-12-22 16:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T16-22-32-495073Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 15:20:29 | [skrynya/laravel-organizations](https://www.nuget.org/packages/skrynya%2Flaravel-organizations) | 2026.12.1 | Serhii Nekhaienko | Organization membership, scoped roles and permissions for Laravel. |
| 2026-12-22 15:23:17 | [schenkcode/contao-gutscheine](https://www.nuget.org/packages/schenkcode%2Fcontao-gutscheine) | 1.0.0 | VersaMedia UG (haftungsbeschr… | Gutschein-Shop von Schenkcode in Contao einbinden: kompletter Shop oder Knopf „… |
| 2026-12-22 15:25:36 | [franciscodlxdev/nativephp-meta-glasses](https://www.nuget.org/packages/franciscodlxdev%2Fnativephp-meta-glasses) | v0.1.0 | Francisco | Ray-Ban Meta glasses for NativePHP Mobile: the Meta Wearables Device Access Too… |
| 2026-12-22 15:45:25 | [pushimo/pushimo-symfony](https://www.nuget.org/packages/pushimo%2Fpushimo-symfony) | v1.0.0 |  | Official Symfony bundle for Pushimo: send push notifications to your phone from… |
| 2026-12-22 15:45:32 | [finity-labs/fin-protector](https://www.nuget.org/packages/finity-labs%2Ffin-protector) | v0.1.0 | Finity Labs | Roles and permissions for Filament, declared on the resource, with a grouped ro… |
| 2026-12-22 15:49:36 | [goletter/hyperf-secure](https://www.nuget.org/packages/goletter%2Fhyperf-secure) | v1.1.0 | goletter | Hyperf 会话级加密通道：RSA 握手、AES-256-GCM 加解密与用户绑定。 |
| 2026-12-22 15:55:56 | [taketool/members](https://www.nuget.org/packages/taketool%2Fmembers) | 1.0.0 | Martin Keller | Filterable frontend directory of members (fe_users) with list and detail views |
| 2026-12-22 16:05:25 | [epickod/epicmail](https://www.nuget.org/packages/epickod%2Fepicmail) | v0.1.0 |  | PHP client for the EpicMail Sending API |
| 2026-12-22 16:09:09 | [skrynya/laravel-onboarding](https://www.nuget.org/packages/skrynya%2Flaravel-onboarding) | 2026.12.1 | Serhii Nekhaienko | Configurable first-run Laravel onboarding with atomic completion, validated ste… |
| 2026-12-22 16:14:26 | [thelia/catalog-assistant-module](https://www.nuget.org/packages/thelia%2Fcatalog-assistant-module) | 1.0.1 |  | Builds and updates product sheets from supplier files, on top of CsvImporter. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
