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

## Latest list — 2026-12-05 05:20 UTC

New packages created between 2026-12-05 04:20 UTC and 2026-12-05 05:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T05-20-06-759701Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 04:33:26 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-05 04:37:06 | [foamycastle/readenv](https://www.nuget.org/packages/foamycastle%2Freadenv) | v0.1.0 | Aaron Sollman | A small, dependency-free library for reading .env files into a case-insensitive… |
| 2026-12-05 04:37:39 | [oxint/oxint](https://www.nuget.org/packages/oxint%2Foxint) | v1.1.0 |  | OXINT API v1 PHP client · t.me/thatonearyan |
| 2026-12-05 04:42:08 | [gnomedster/svgpathtools-php](https://www.nuget.org/packages/gnomedster%2Fsvgpathtools-php) | v1.0.0 | gnomedster | Native PHP port of svgpathtools: SVG path parsing, geometry and conversion. |
| 2026-12-05 04:52:15 | [klsoft/yii3-cms](https://www.nuget.org/packages/klsoft%2Fyii3-cms) | 1.0.0 |  | A content management system based on the Yii3 framework that uses the Doctrine… |
| 2026-12-05 05:13:08 | [php-io-extensions/glslang](https://www.nuget.org/packages/php-io-extensions%2Fglslang) | v0.11.0 | Project Saturn Studios, LLC | 1:1 PHP bindings of glslang's C API: GLSL and HLSL compiled to SPIR-V |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
