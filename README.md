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

## Latest list — 2026-12-03 21:20 UTC

New packages created between 2026-12-03 20:19 UTC and 2026-12-03 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T21-20-00-54315Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 20:24:27 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.73.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-03 20:28:58 | [llcu/wordpress-coding-standards](https://www.nuget.org/packages/llcu%2Fwordpress-coding-standards) | v1.0.0 |  | PHPCS standard for LLC University WordPress plugins and themes. |
| 2026-12-03 20:30:29 | [mohamad-zatar/saudi-nafath-integration](https://www.nuget.org/packages/mohamad-zatar%2Fsaudi-nafath-integration) | v2.0.0 | Mohamad Zatar | PHP SDK and Laravel bridge for Saudi Nafath (نفاذ) identity verification throug… |
| 2026-12-03 20:49:54 | [rubenjisan/jisanutils](https://www.nuget.org/packages/rubenjisan%2Fjisanutils) | v0.1.1 | RubenJisan | A Pocketmine-MP 5 library for common Pocketmine plugins utils |
| 2026-12-03 20:54:46 | [cieplik206/model-audit](https://www.nuget.org/packages/cieplik206%2Fmodel-audit) | v5.0.2 | Quetzy Garcia | The auditing & accountability package for Laravel's Eloquent ORM. |
| 2026-12-03 21:09:16 | [athos99/symfony-menu-bundle](https://www.nuget.org/packages/athos99%2Fsymfony-menu-bundle) | 1.0.2 | Michel Bobillier aka Athos99 | A Symfony bundle to dynamically manage menus from a controller or a twig view,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
