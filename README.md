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

## Latest list — 2026-12-23 15:19 UTC

New packages created between 2026-12-23 14:22 UTC and 2026-12-23 15:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T15-19-08-535557Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 14:29:23 | [element119/module-magevulndb-checker](https://www.nuget.org/packages/element119%2Fmodule-magevulndb-checker) | 0.1.0 | element119 | Scans installed Magento 2 modules against the sansecio/magevulndb advisory data… |
| 2026-12-23 14:30:00 | [eugene-erg/framework](https://www.nuget.org/packages/eugene-erg%2Fframework) | v0.1.0 |  | PHP framework assembled from independent libraries: explicit modules, the whole… |
| 2026-12-23 14:35:35 | [eugene-erg/dialogs](https://www.nuget.org/packages/eugene-erg%2Fdialogs) | v0.1.0 |  | Scripted dialogs with people in messengers: scenarios of typed steps, replies,… |
| 2026-12-23 14:44:03 | [solution25/x-commerce-sulu-bundle](https://www.nuget.org/packages/solution25%2Fx-commerce-sulu-bundle) | v1.0.0 | solution25 GmbH | X-Commerce AI Shopping Assistant for Sulu 3: website chat widget, search integr… |
| 2026-12-23 14:51:55 | [typephp/lang](https://www.nuget.org/packages/typephp%2Flang) | v0.1.0 |  | Typed PHP (.tphp) transpiler with runtime-first reified generics and enforce ty… |
| 2026-12-23 14:58:56 | [typephp/lang-symfony-bundle](https://www.nuget.org/packages/typephp%2Flang-symfony-bundle) | v1.0.0 |  | Zero-config Symfony integration for TypePHP (.tphp) controllers, services, Doct… |
| 2026-12-23 14:59:59 | [eugene-erg/assert-console](https://www.nuget.org/packages/eugene-erg%2Fassert-console) | v0.1.0 |  | Console commands by eugene-erg/assert: the arguments of a command are a class,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
