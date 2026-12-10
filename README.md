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

## Latest list — 2026-12-10 18:21 UTC

New packages created between 2026-12-10 17:20 UTC and 2026-12-10 18:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T18-21-01-007523Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 17:22:51 | [guillebalmacedaonline/tiendanube-php-sdk](https://www.nuget.org/packages/guillebalmacedaonline%2Ftiendanube-php-sdk) | v1.1.1 |  | A PHP SDK for the Tienda Nube/Nuvem Shop API. |
| 2026-12-10 17:38:08 | [mapithq/laravel](https://www.nuget.org/packages/mapithq%2Flaravel) | v0.1.0 | Abdullah Dheir | Zero-config living map of your Laravel app |
| 2026-12-10 17:40:39 | [techenby/nativephp-ring](https://www.nuget.org/packages/techenby%2Fnativephp-ring) | v0.1.0 | Andy Swick | Alarms and timers that ring like the Clock app, for NativePHP Mobile. AlarmKit… |
| 2026-12-10 17:54:14 | [tkotosz/types](https://www.nuget.org/packages/tkotosz%2Ftypes) | 1.0.0 |  | Types of values as objects PHPStan reads: Type::listOf(User::class) is a Type<l… |
| 2026-12-10 17:56:47 | [solvebeam/twinfield-browse-definitions](https://www.nuget.org/packages/solvebeam%2Ftwinfield-browse-definitions) | v1.0.0 | Remco Tolsma | The Twinfield browse definitions and browse fields (XML) |
| 2026-12-10 18:04:38 | [theshakhawat/dgepay-laravel](https://www.nuget.org/packages/theshakhawat%2Fdgepay-laravel) | v1.0.0 | Shakhawat | Simple DGePay payment gateway for Laravel. |
| 2026-12-10 18:06:47 | [tkotosz/no-throw](https://www.nuget.org/packages/tkotosz%2Fno-throw) | 1.0.0 |  | #[NoThrow]: an attribute declaring that code throws nothing, checked by PHPStan… |
| 2026-12-10 18:10:16 | [adachsoft/secrets-keeper](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper) | v0.1.0 | Arkadiusz Adach | Framework-independent core for secure, audited secret management and credential… |
| 2026-12-10 18:11:27 | [souravmsh/laravel-alter](https://www.nuget.org/packages/souravmsh%2Flaravel-alter) | v1.0.0 |  | Run one-off database changes once each, tracked per statement. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
