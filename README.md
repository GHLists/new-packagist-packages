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

## Latest list — 2026-12-26 19:20 UTC

New packages created between 2026-12-26 18:20 UTC and 2026-12-26 19:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T19-20-34-531209Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 18:34:45 | [bitshost/upmvc-webhooks-pack](https://www.nuget.org/packages/bitshost%2Fupmvc-webhooks-pack) | v0.1.0 | Adrian D | Universal inbound & outbound webhooks pack for upMVC: HMAC-SHA256 signing/verif… |
| 2026-12-26 18:35:37 | [gouveatech/admin](https://www.nuget.org/packages/gouveatech%2Fadmin) | v0.1.0 | Angelo Gouvea | Server-rendered administrative panels and declarative CRUD for the GouveaTech P… |
| 2026-12-26 18:48:25 | [dskripchenko/laravel-debugbar](https://www.nuget.org/packages/dskripchenko%2Flaravel-debugbar) | v1.0.1 | Denis Skripchenko | Role-aware debug panel for Laravel: queries, request metrics, cookies, session,… |
| 2026-12-26 18:51:43 | [pdfgigi/pdfgigi](https://www.nuget.org/packages/pdfgigi%2Fpdfgigi) | v0.1.0 | Konsepto d.o.o. | Official client for the PDFGigi API: make PDFs from templates and JSON, HTML or… |
| 2026-12-26 18:57:39 | [kramkit/module-company-accounts](https://www.nuget.org/packages/kramkit%2Fmodule-company-accounts) | v1.0.0-rc.1 |  | Magento company accounts with delegated teams, cost centers, purchase approvals… |
| 2026-12-26 18:57:39 | [kramkit/module-customer-specific-pricing](https://www.nuget.org/packages/kramkit%2Fmodule-customer-specific-pricing) | v1.0.0-rc.1 |  | Customer agreements, reviewed shared price lists, buyer price books and bulk re… |
| 2026-12-26 18:57:40 | [kramkit/module-request-quote](https://www.nuget.org/packages/kramkit%2Fmodule-request-quote) | v1.0.3-rc.1 |  | Wholesale quote negotiation, margin approvals, proposal PDFs, ERP events and ch… |
| 2026-12-26 18:57:54 | [kramkit/module-configurable-product-matrix](https://www.nuget.org/packages/kramkit%2Fmodule-configurable-product-matrix) | v1.0.0-rc.1 |  | Spreadsheet-friendly bulk ordering of configurable product variants for Magento… |
| 2026-12-26 18:57:55 | [kramkit/module-customer-approval](https://www.nuget.org/packages/kramkit%2Fmodule-customer-approval) | v1.0.0-rc.1 |  | Customer Registration & Approval for Magento Open Source with business profiles… |
| 2026-12-26 18:57:55 | [kramkit/module-product-attachments](https://www.nuget.org/packages/kramkit%2Fmodule-product-attachments) | v1.0.0-rc.2 |  | Versioned product manuals, specifications and certificates for Magento Open Sou… |
| 2026-12-26 18:58:09 | [kramkit/module-hyva-compatibility-tools](https://www.nuget.org/packages/kramkit%2Fmodule-hyva-compatibility-tools) | v1.0.0-rc.1 |  | Store-specific Hyvä compatibility evidence, staging checks and release reviews… |
| 2026-12-26 18:58:09 | [kramkit/module-order-grid](https://www.nuget.org/packages/kramkit%2Fmodule-order-grid) | v1.1.0-rc.1 |  | Magento Admin order previews, partial shipments, dispatch deadlines, tracking g… |
| 2026-12-26 18:58:10 | [kramkit/module-msi-inventory-diagnostics](https://www.nuget.org/packages/kramkit%2Fmodule-msi-inventory-diagnostics) | v1.0.0-rc.1 |  | Magento MSI diagnostics for purchase quantities, reservations, fulfillment, war… |
| 2026-12-26 18:59:04 | [forumwright/calendar](https://www.nuget.org/packages/forumwright%2Fcalendar) | 0.1.0 | Forumwright | Events for your community, for everybody or for one group. Everyone sees them i… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
