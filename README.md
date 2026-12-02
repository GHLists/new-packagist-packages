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

## Latest list — 2026-12-02 09:20 UTC

New packages created between 2026-12-02 08:19 UTC and 2026-12-02 09:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T09-20-30-309057Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 08:46:45 | [webx-ui/module-icons](https://www.nuget.org/packages/webx-ui%2Fmodule-icons) | v0.103.0 | WebX UI | The site's own icons for the WebX UI admin panel: SVG kept in the database, cle… |
| 2026-12-02 09:10:41 | [hattabgroup/qa-impact](https://www.nuget.org/packages/hattabgroup%2Fqa-impact) | v0.1.0-beta.1 |  | Turns changes in a Git repository into evidence-backed regression checklists. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
