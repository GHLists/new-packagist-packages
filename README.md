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

## Latest list — 2026-12-15 00:21 UTC

New packages created between 2026-12-14 23:20 UTC and 2026-12-15 00:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T00-21-11-157366Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 23:32:38 | [hotwyl/lazy_easy_toolkit](https://www.nuget.org/packages/hotwyl%2Flazy_easy_toolkit) | v1.0.0 | hotwyl - willfrombrasil | Toolkit PHP em pt-BR para validar, sanitizar, formatar e ofuscar e-mail, CPF e… |
| 2026-12-14 23:33:33 | [gemvc/mesh-docs](https://www.nuget.org/packages/gemvc%2Fmesh-docs) | 0.2.0 |  | Direct retrieval of a service-owned OpenAPI document. Not a documentation gener… |
| 2026-12-14 23:37:46 | [ipfly/ipfly](https://www.nuget.org/packages/ipfly%2Fipfly) | v1.0.0 |  | Official IPFly PHP SDK for IPv4 and IPv6 geolocation, caching and parallel batc… |
| 2026-12-14 23:42:52 | [ccalcagno/session](https://www.nuget.org/packages/ccalcagno%2Fsession) | v1.0.0 | Cleber Calcagno | Sessão PHP segura e orientada a objetos: login, atributos, mensagens flash, CSR… |
| 2026-12-14 23:43:50 | [edulazaro/laratebas](https://www.nuget.org/packages/edulazaro%2Flaratebas) | 0.1.1 | Edu Lazaro | Keep a Laravel site reachable from Spain during football matches: turns the Clo… |
| 2026-12-14 23:54:09 | [php-io-extensions/evdev](https://www.nuget.org/packages/php-io-extensions%2Fevdev) | 0.11.0 | Project Saturn Studios, LLC | 1:1 PHP bindings of libevdev: Linux evdev devices and uinput |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
