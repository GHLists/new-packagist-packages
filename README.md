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

## Latest list — 2026-12-10 08:19 UTC

New packages created between 2026-12-10 07:20 UTC and 2026-12-10 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T08-19-49-152723Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 07:24:36 | [hres/background-removal](https://www.nuget.org/packages/hres%2Fbackground-removal) | v1.0.1 | HRES | HRES API client for PHP: background removal, white-background product photos an… |
| 2026-12-10 07:35:33 | [agiledrop/moodle-local_coursecatalog](https://www.nuget.org/packages/agiledrop%2Fmoodle-local_coursecatalog) | v1.3.0 | Agiledrop ltd. | Create Moodle course catalog pages that display courses from selected categorie… |
| 2026-12-10 07:38:51 | [pegasus-media-it/tutor-learn-succeed](https://www.nuget.org/packages/pegasus-media-it%2Ftutor-learn-succeed) | v1.0.0 | Pegasus Media IT | Tutor-learn-succeed: step-by-step tutorials with text, images, video or audio a… |
| 2026-12-10 07:43:44 | [infrangible/m2-import-catalog-rule](https://www.nuget.org/packages/infrangible%2Fm2-import-catalog-rule) | 1.0.0 | Andreas Knollmann | Technical groundwork for imports of catalog price rules: creates and updates ru… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
