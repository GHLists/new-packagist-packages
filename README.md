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

## Latest list — 2026-12-15 14:21 UTC

New packages created between 2026-12-15 13:22 UTC and 2026-12-15 14:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T14-21-08-673285Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 13:27:09 | [umanit/tiptap-bundle](https://www.nuget.org/packages/umanit%2Ftiptap-bundle) | 1.0.0 | Vivien De Bona | Standalone TipTap rich text editor for Symfony (Twig components, Stimulus contr… |
| 2026-12-15 13:38:42 | [ds-magento/module-cron-manager](https://www.nuget.org/packages/ds-magento%2Fmodule-cron-manager) | 1.0.1 |  | Admin UI to manage, schedule, run and monitor Magento 2 cron jobs. |
| 2026-12-15 13:41:12 | [usepurple/wordpress](https://www.nuget.org/packages/usepurple%2Fwordpress) | 1.1.0 | Fuse Labs | License keys and automatic updates for premium WordPress plugins and themes, wi… |
| 2026-12-15 13:47:02 | [m3/abi](https://www.nuget.org/packages/m3%2Fabi) | v0.1.0 |  | Assemble. Bundle. Integrate. Static builds and live reload with Volt and Blade… |
| 2026-12-15 13:52:24 | [adachsoft/ai-agent-run-contract-tests](https://www.nuget.org/packages/adachsoft%2Fai-agent-run-contract-tests) | v0.1.0 | AdachSoft | Reusable PHPUnit contract test cases and support utilities for adachsoft/ai-age… |
| 2026-12-15 13:59:40 | [lukasss93/merman-php](https://www.nuget.org/packages/lukasss93%2Fmerman-php) | 0.1.1 | Luca Patera | Render Mermaid diagrams to SVG, PNG, JPEG, PDF and ASCII from PHP, natively, th… |
| 2026-12-15 14:02:24 | [almt-labs/pulsar-messenger-bundle](https://www.nuget.org/packages/almt-labs%2Fpulsar-messenger-bundle) | v1.0.0 | Daniel Backes | Symfony Messenger transport for Apache Pulsar |
| 2026-12-15 14:11:37 | [leeovery/enums](https://www.nuget.org/packages/leeovery%2Fenums) | v1.0.0 | Lee Overy | Comparison, labels, dropdowns, attributes and subsets for PHP enums. |
| 2026-12-15 14:12:21 | [eznix86/pestphp-snapshot-plugin](https://www.nuget.org/packages/eznix86%2Fpestphp-snapshot-plugin) | v0.1.0 |  | Readable snapshot review for Pest: new snapshots fail until accepted, changed t… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
