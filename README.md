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

## Latest list — 2026-11-28 23:19 UTC

New packages created between 2026-11-28 22:19 UTC and 2026-11-28 23:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-28T23-19-35-292247Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-28 22:26:30 | [zyberspace/yaml-surgeon](https://www.nuget.org/packages/zyberspace%2Fyaml-surgeon) | v0.1.0-alpha1 | Eric Enold | Update YAML files while preserving comments, references and formatting. |
| 2026-11-28 22:38:47 | [jaizendra-netizen/spintax-validator](https://www.nuget.org/packages/jaizendra-netizen%2Fspintax-validator) | v1.0.0 | OneGTMLab | PHP CLI and library: check spintax in cold email copy for unbalanced braces, em… |
| 2026-11-28 22:39:00 | [jaizendra-netizen/send-window-planner](https://www.nuget.org/packages/jaizendra-netizen%2Fsend-window-planner) | v1.0.0 | OneGTMLab | PHP CLI and library: plan UTC send slots so every contact gets your email at th… |
| 2026-11-28 22:41:06 | [mygento/module-image](https://www.nuget.org/packages/mygento%2Fmodule-image) | 2.4.0 | Nikita Tarasov | Magento 2 Image Resize Module for GraphQL, PWA and native frontend |
| 2026-11-28 22:51:17 | [le-pave/press-topics](https://www.nuget.org/packages/le-pave%2Fpress-topics) | v0.1.0 |  | Transparent topic classification of press articles with a weighted dictionary:… |
| 2026-11-28 23:08:35 | [4rn0/statamic-captains-log](https://www.nuget.org/packages/4rn0%2Fstatamic-captains-log) | v1.0.0 | Arno Hoogma | Clear, specific commit messages for Statamic's Git integration: built from what… |
| 2026-11-28 23:09:29 | [mage-os/module-agentic](https://www.nuget.org/packages/mage-os%2Fmodule-agentic) | 1.0.0 | Mark Rees | Agentic commerce discovery: the Universal Commerce Protocol (UCP) business prof… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
