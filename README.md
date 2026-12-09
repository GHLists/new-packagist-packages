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

## Latest list — 2026-12-09 12:19 UTC

New packages created between 2026-12-09 11:19 UTC and 2026-12-09 12:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T12-19-24-846187Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 11:22:04 | [jackbayliss/browser-driver](https://www.nuget.org/packages/jackbayliss%2Fbrowser-driver) | v0.1.1 | Jack Bayliss | Run Laravel Dusk and Pest browser tests up to twice as fast: a drop-in replacem… |
| 2026-12-09 11:24:34 | [nextcloud/psalm-plugin](https://www.nuget.org/packages/nextcloud%2Fpsalm-plugin) | v1.0.1 |  | Psalm checks shared by Nextcloud server and apps |
| 2026-12-09 11:28:45 | [vivace-project/adminlte-theme-bundle](https://www.nuget.org/packages/vivace-project%2Fadminlte-theme-bundle) | v1.0.0 | Vivace contributors | AdminLTE 4 theme (Bootstrap 5, no jQuery) for the Vivace admin |
| 2026-12-09 11:35:06 | [dagger/clients-core](https://www.nuget.org/packages/dagger%2Fclients-core) | v1.0.0-beta.32 |  | Dagger PHP SDK core client |
| 2026-12-09 11:39:11 | [vivace-project/demo](https://www.nuget.org/packages/vivace-project%2Fdemo) | v1.0.0 | Vivace contributors | Demo application of Vivace: the Vivace admin with Doctrine ORM, the AdminLTE th… |
| 2026-12-09 11:45:40 | [pushinbr/pam-native-age-range](https://www.nuget.org/packages/pushinbr%2Fpam-native-age-range) | v0.1.0 |  | The app store's age range in PHP for PAM Native: Google Play Age Signals on And… |
| 2026-12-09 11:46:50 | [mammatus/structarmed](https://www.nuget.org/packages/mammatus%2Fstructarmed) | 0.1.0 |  | 🏛️ StructArmed preset, architectures, and rules for Mammatus applications |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
