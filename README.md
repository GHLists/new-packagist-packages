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

## Latest list — 2026-12-21 04:20 UTC

New packages created between 2026-12-21 03:20 UTC and 2026-12-21 04:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T04-20-22-692188Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 03:23:01 | [php-io-extensions/spirv-cross](https://www.nuget.org/packages/php-io-extensions%2Fspirv-cross) | 0.12.0 | Project Saturn Studios, LLC | 1:1 PHP bindings of SPIRV-Cross's C API: SPIR-V reflected and cross-compiled to… |
| 2026-12-21 03:38:54 | [cometapi-dev/neuron-ai-cometapi](https://www.nuget.org/packages/cometapi-dev%2Fneuron-ai-cometapi) | v1.0.0 | CometAPI | CometAPI provider package for Neuron AI (PHP) with Chat Completions and Respons… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
