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

## Latest list — 2026-12-15 15:20 UTC

New packages created between 2026-12-15 14:21 UTC and 2026-12-15 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T15-20-05-011815Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 14:34:53 | [hksagentur/kirby-cleverreach](https://www.nuget.org/packages/hksagentur%2Fkirby-cleverreach) | 0.1.0 | Daniel Weidner | Subscribe visitors of a Kirby website to CleverReach newsletters |
| 2026-12-15 14:55:39 | [camidev/ephemeride](https://www.nuget.org/packages/camidev%2Fephemeride) | v0.5.0 | Camille F. (CamiDev) | Plugin PHP autonome d'éphéméride : saints du jour, comput pascal et couleurs li… |
| 2026-12-15 15:00:38 | [imba28/opendxp-oauth2-admin-bundle](https://www.nuget.org/packages/imba28%2Fopendxp-oauth2-admin-bundle) | 1.0.0 |  | Log in to the OpenDXP admin with any OAuth2/OpenID Connect provider of knpunive… |
| 2026-12-15 15:07:16 | [neuron-core/neuron-a2a-bridge](https://www.nuget.org/packages/neuron-core%2Fneuron-a2a-bridge) | 1.0.0 | Valerio Barbera | A2A bridge to let Neuron AI agents speak the A2A protocol. |
| 2026-12-15 15:07:40 | [imbo/releaser](https://www.nuget.org/packages/imbo%2Freleaser) | v1.0.0 | Christer Edvartsen; Contribut… | CLI release helper for GitHub, generating releases, tags and release notes from… |
| 2026-12-15 15:09:10 | [faka888/payment-sdk](https://www.nuget.org/packages/faka888%2Fpayment-sdk) | 0.1 | faka888 | 商家侧支付平台 RESTful API 的 PHP SDK（AccessToken、扫码支付、订单查询）。 |
| 2026-12-15 15:16:41 | [adachsoft/ai-agent-run-repository-json](https://www.nuget.org/packages/adachsoft%2Fai-agent-run-repository-json) | v0.1.0 | AdachSoft | JSON file implementations of AI agent run, run event and usage statistics repos… |
| 2026-12-15 15:17:46 | [nadimattari/mips](https://www.nuget.org/packages/nadimattari%2Fmips) | v1.0.0 | Nadim Attari | MIPS e-commerce integration |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
