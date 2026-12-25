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

## Latest list — 2026-12-25 10:21 UTC

New packages created between 2026-12-25 09:18 UTC and 2026-12-25 10:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T10-21-26-868593Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 09:28:49 | [easyswoole/process](https://www.nuget.org/packages/easyswoole%2Fprocess) | 1.0.1 | YF | EasySwoole 进程运行、心跳观测与统一管理组件 |
| 2026-12-25 09:47:52 | [easypeppol/easypeppol](https://www.nuget.org/packages/easypeppol%2Feasypeppol) | v1.4.0 | Dashweb B.V. | Send invoices and credit notes through Peppol from PHP, with or without UBL, fo… |
| 2026-12-25 10:04:22 | [ecommanager/ecom-manager](https://www.nuget.org/packages/ecommanager%2Fecom-manager) | v1.1.0 |  | Ecom Manager for PHP and Laravel: send COD orders and server-side Meta / TikTok… |
| 2026-12-25 10:11:06 | [kramkit/module-checkout-insights](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-insights) | v0.1.0 |  | Optional server-side checkout layout experiments for Magento 2 |
| 2026-12-25 10:12:32 | [kramkit/module-checkout-adobe-payments](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-adobe-payments) | v0.1.0-rc.1 |  | Adobe Payment Services PayPal approval for KramKit Checkout on Magento 2 |
| 2026-12-25 10:12:49 | [kramkit/module-checkout-adyen](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-adyen) | v0.1.0-rc.1 |  | Adyen cards and bank redirects for KramKit Checkout |
| 2026-12-25 10:13:06 | [kramkit/module-checkout-braintree](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-braintree) | v0.1.0-rc.1 |  | Braintree Hosted Fields support for KramKit Checkout on Magento 2 |
| 2026-12-25 10:13:23 | [kramkit/module-checkout-mollie](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-mollie) | v0.1.0-rc.1 |  | Mollie hosted payment support for KramKit Checkout on Magento 2 |
| 2026-12-25 10:13:39 | [kramkit/module-checkout-multisafepay](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-multisafepay) | v0.1.0-rc.1 |  | MultiSafepay hosted payments for KramKit Checkout on Magento 2 |
| 2026-12-25 10:13:57 | [kramkit/module-checkout-paynl](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-paynl) | v0.1.0-rc.1 |  | PAY. hosted payment support for KramKit Checkout on Magento 2 |
| 2026-12-25 10:14:18 | [kramkit/module-checkout-payplug](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-payplug) | v0.1.0-rc.1 |  | Payplug hosted payment support for KramKit Checkout on Magento 2 |
| 2026-12-25 10:14:35 | [kramkit/module-checkout-paytrail](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-paytrail) | v0.1.0-rc.1 |  | Paytrail hosted payment support for KramKit Checkout on Magento 2 |
| 2026-12-25 10:14:54 | [kramkit/module-checkout-quickpay](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-quickpay) | v0.1.0-rc.1 |  | QuickPay hosted payment support for KramKit Checkout on Magento 2 |
| 2026-12-25 10:15:06 | [audunru/local-backdoor](https://www.nuget.org/packages/audunru%2Flocal-backdoor) | v1.0.0 | Audun Rundberg | Log in as any user in your local Laravel app, without a password |
| 2026-12-25 10:15:42 | [kramkit/module-layer-navigation](https://www.nuget.org/packages/kramkit%2Fmodule-layer-navigation) | v1.0.0-rc.1 |  | KramKit Improved Layered Navigation for Magento 2, Hyvä and Luma |
| 2026-12-25 10:15:59 | [kramkit/module-luma-csp](https://www.nuget.org/packages/kramkit%2Fmodule-luma-csp) | v1.0.0-rc.1 |  | KramKit.com strict CSP support for Magento Luma catalog listings |
| 2026-12-25 10:16:22 | [kramkit/module-seo-suite](https://www.nuget.org/packages/kramkit%2Fmodule-seo-suite) | v1.0.0-rc.1 |  | KramKit SEO Suite for Magento 2 storefronts, Hyvä and Luma |
| 2026-12-25 10:16:44 | [kramkit/module-checkout-stripe](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-stripe) | v0.1.0-rc.1 |  | Hosted Stripe Checkout support for KramKit Checkout on Magento 2 |
| 2026-12-25 10:17:01 | [kramkit/module-checkout-worldline](https://www.nuget.org/packages/kramkit%2Fmodule-checkout-worldline) | v0.1.0-rc.1 |  | Worldline Direct hosted payments for KramKit Checkout on Magento 2 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
