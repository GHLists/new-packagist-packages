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

## Latest list — 2026-12-11 20:19 UTC

New packages created between 2026-12-11 19:20 UTC and 2026-12-11 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T20-19-31-903775Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 20:01:47 | [ctors/seccomp](https://www.nuget.org/packages/ctors%2Fseccomp) | 1.0.0 | Tom Van Looy | Linux seccomp-bpf and landlock support for PHP |
| 2026-12-11 20:04:18 | [nr/imagesizerenginecolorprofile](https://www.nuget.org/packages/nr%2Fimagesizerenginecolorprofile) | 1.0.4 | Neue Rituale | ProcessWire image sizer engine that keeps embedded ICC color profiles and conve… |
| 2026-12-11 20:08:52 | [adamhaley/prism-cms-leads](https://www.nuget.org/packages/adamhaley%2Fprism-cms-leads) | v0.1.0 | Adam Haley | Prism CMS leads: a contact form, spam filtering, AI classification and a Filame… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
