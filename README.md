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

## Latest list — 2026-12-13 22:22 UTC

New packages created between 2026-12-13 21:20 UTC and 2026-12-13 22:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T22-22-01-345676Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 21:21:46 | [compressor-app/compressor-filament](https://www.nuget.org/packages/compressor-app%2Fcompressor-filament) | v0.1.0 | Compressor | Official Filament plugin for the Compressor API: compress uploaded files, queue… |
| 2026-12-13 21:21:49 | [compressor-app/compressor-statamic](https://www.nuget.org/packages/compressor-app%2Fcompressor-statamic) | v0.1.0 | Compressor | Official Statamic addon for the Compressor API: compress images, video, audio a… |
| 2026-12-13 21:25:03 | [hex-ecommerce/module-fix-image-resize-queue](https://www.nuget.org/packages/hex-ecommerce%2Fmodule-fix-image-resize-queue) | 1.0.0 |  | Corrige a fila de redimensionamento de imagem do admin do Magento 2, agendando… |
| 2026-12-13 21:30:26 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.13.10 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |
| 2026-12-13 21:41:54 | [adachsoft/pay-per-call-x402](https://www.nuget.org/packages/adachsoft%2Fpay-per-call-x402) | v0.1.0 | Arkadiusz Adach | x402 payment adapter for pay-per-call PHP applications |
| 2026-12-13 21:42:05 | [duncanelfrink/rdw-php](https://www.nuget.org/packages/duncanelfrink%2Frdw-php) | v1.0.0 | Duncan Elfrink | Lichtgewicht PHP-library voor de open data van de RDW: kentekens valideren, opm… |
| 2026-12-13 21:46:08 | [hex-ecommerce/module-fix-duplicate-missing-media](https://www.nuget.org/packages/hex-ecommerce%2Fmodule-fix-duplicate-missing-media) | 1.0.0 |  | Permite duplicar produto no admin do Magento 2 mesmo quando a galeria de mídia… |
| 2026-12-13 21:46:10 | [hotwyl/debug-toolkit](https://www.nuget.org/packages/hotwyl%2Fdebug-toolkit) | v1.0.5 | William Camargo | Componente PHP para depuração, logs seguros e monitoramento de aplicações, sem… |
| 2026-12-13 21:46:24 | [gemvc/mesh-sync](https://www.nuget.org/packages/gemvc%2Fmesh-sync) | 0.1.0 | Ali Khorsandfard | Decentralized, event-driven Registry synchronization for GEMVC Mesh. |
| 2026-12-13 21:46:48 | [hex-ecommerce/module-hide-password-expiry-notice](https://www.nuget.org/packages/hex-ecommerce%2Fmodule-hide-password-expiry-notice) | 1.0.0 |  | Remove o aviso fixo de expiração de senha do admin do Magento 2 sem alterar a p… |
| 2026-12-13 21:56:18 | [seedhanie28/dqgrid](https://www.nuget.org/packages/seedhanie28%2Fdqgrid) | 2026.12.12 | Dani Anggoro P | jQuery data grid with virtual scrolling, pivoting, grouping, subtotals, summari… |
| 2026-12-13 21:56:51 | [asathler/anatel-library](https://www.nuget.org/packages/asathler%2Fanatel-library) | 0.1.0 | Anderson Sathler Moreira Ribe… | Library to emulate a framework conceiving functionalities to Anatel's PHP proje… |
| 2026-12-13 21:58:59 | [hex-ecommerce/module-core-web-vitals](https://www.nuget.org/packages/hex-ecommerce%2Fmodule-core-web-vitals) | 1.1.0 |  | Coleta e exibe Core Web Vitals do Magento 2: métricas de navegador de visitante… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
