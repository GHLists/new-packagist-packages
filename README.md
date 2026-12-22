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

## Latest list — 2026-12-22 09:19 UTC

New packages created between 2026-12-22 08:23 UTC and 2026-12-22 09:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T09-19-26-498334Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 08:28:41 | [pengdeyou/phpboot-i18n](https://www.nuget.org/packages/pengdeyou%2Fphpboot-i18n) | v0.1.0 |  | PHP 家族的 国际化统一抽象：locale 解析/回退链/渲染/请求级绑定（对齐家族 I18N-BEHAVIOR 规范 U01~U20） |
| 2026-12-22 08:29:51 | [pengdeyou/phpboot-oss](https://www.nuget.org/packages/pengdeyou%2Fphpboot-oss) | v0.1.0 | Dayu | phpboot-oss —— 对象存储统一抽象：命名规则、错误映射、分片模型（零依赖，对齐家族 OSS-BEHAVIOR 规范 O01~O20） |
| 2026-12-22 08:30:08 | [pengdeyou/phpboot-sms](https://www.nuget.org/packages/pengdeyou%2Fphpboot-sms) | v0.1.0 | Dayu | phpboot-sms —— 短信统一抽象：验证码语义、状态映射、校验（零依赖，对齐家族 SMS-BEHAVIOR 规范 S01~S20） |
| 2026-12-22 08:30:25 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.107.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-22 08:30:26 | [pengdeyou/phpboot-auth](https://www.nuget.org/packages/pengdeyou%2Fphpboot-auth) | v0.1.0 | Dayu | phpboot-auth —— 认证授权统一抽象：令牌前缀、HS256 签名、权限判定、客户端认证（零依赖，对齐家族 AUTH-BEHAVIOR 规范 A01… |
| 2026-12-22 08:30:46 | [pengdeyou/phpboot-tenant](https://www.nuget.org/packages/pengdeyou%2Fphpboot-tenant) | v0.1.0 | Dayu | phpboot-tenant —— 多租户与数据权限统一抽象：租户解析、隔离注入、五档数据范围、动态数据源路由（零依赖，对齐家族 TENANT-BEHAVIO… |
| 2026-12-22 08:31:01 | [pengdeyou/phpboot-cache](https://www.nuget.org/packages/pengdeyou%2Fphpboot-cache) | v0.1.0 | Dayu | phpboot-cache —— 缓存统一抽象：缓存名规范、租户前缀、键组装、TTL、get-or-load、统计（零依赖，对齐家族 CACHE-BEHAVI… |
| 2026-12-22 08:31:27 | [pengdeyou/phpboot-mq](https://www.nuget.org/packages/pengdeyou%2Fphpboot-mq) | v0.1.0 | Dayu | phpboot-mq —— 消息队列统一抽象：消息模型、三档投递等级、可靠消息落库、状态机与重试（零依赖，对齐家族 MQ-BEHAVIOR 规范 Q01~Q2… |
| 2026-12-22 08:31:52 | [pengdeyou/phpboot-log](https://www.nuget.org/packages/pengdeyou%2Fphpboot-log) | v0.1.0 | Dayu | phpboot-log —— 日志审计统一抽象：三类日志模型、字段规范、脱敏、查询与分页（零依赖，对齐家族 LOG-BEHAVIOR 规范 F01~F20） |
| 2026-12-22 08:32:10 | [pengdeyou/phpboot-context](https://www.nuget.org/packages/pengdeyou%2Fphpboot-context) | v0.1.0 |  | PHP 家族的 请求上下文统一抽象：键值容器、快照跨线程传递、渲染与脱敏（对齐家族 CONTEXT-BEHAVIOR 规范 E01~E20） |
| 2026-12-22 08:32:31 | [pengdeyou/phpboot-http](https://www.nuget.org/packages/pengdeyou%2Fphpboot-http) | v0.1.0 |  | PHP 家族的 HTTP 客户端统一抽象：方法/URL/头校验、查询编解码、重试判定、状态映射（对齐家族 HTTP-CLIENT-BEHAVIOR 规范 P0… |
| 2026-12-22 08:32:57 | [pengdeyou/phpboot-scheduler](https://www.nuget.org/packages/pengdeyou%2Fphpboot-scheduler) | v0.1.0 |  | PHP 家族的 定时任务调度统一抽象：cron 解析/下一次触发、misfire 与并发策略、分片与幂等、异常隔离（对齐家族 SCHEDULER-BEHAVI… |
| 2026-12-22 08:33:12 | [pengdeyou/phpboot-mail](https://www.nuget.org/packages/pengdeyou%2Fphpboot-mail) | v0.1.0 |  | PHP 家族的 邮件发送统一抽象：校验/模板/转义/幂等/频率限制/批量汇总（对齐家族 MAIL-BEHAVIOR 规范 I01~I20） |
| 2026-12-22 08:33:34 | [pengdeyou/phpboot-social](https://www.nuget.org/packages/pengdeyou%2Fphpboot-social) | v0.1.0 |  | PHP 家族的 第三方登录统一抽象：授权 URL、state 一次性校验、token 表单与解析、PKCE、用户信息映射（对齐家族 SOCIAL-BEHAVI… |
| 2026-12-22 08:33:59 | [pengdeyou/phpboot-impex](https://www.nuget.org/packages/pengdeyou%2Fphpboot-impex) | v0.1.0 |  | PHP 家族的 导入导出统一抽象：表头映射、类型转换、必填校验、错误行收集、CSV 导出与脱敏（对齐家族 IMPEX-BEHAVIOR 规范 K01~K20） |
| 2026-12-22 08:42:18 | [cellstream/cellstream](https://www.nuget.org/packages/cellstream%2Fcellstream) | v0.1.0 |  | Streaming read and write of csv, xls, xlsx and ods: a PHP extension written in… |
| 2026-12-22 08:51:31 | [refberg/sylius-przelewy24-plugin](https://www.nuget.org/packages/refberg%2Fsylius-przelewy24-plugin) | v1.0.0 | Refberg | Przelewy24 REST API payment gateway for Sylius 2, built on Payment Requests (no… |
| 2026-12-22 08:52:51 | [eugeneerg/telegram-bot-api-client-laravel](https://www.nuget.org/packages/eugeneerg%2Ftelegram-bot-api-client-laravel) | 0.1.0 | EugeneErg | Laravel integration for eugeneerg/telegram-bot-api-client: services, a webhook… |
| 2026-12-22 09:05:03 | [qasimha/magento2](https://www.nuget.org/packages/qasimha%2Fmagento2) | 0.1.0 |  | Qasimha pay-in-instalments payment method for Magento Open Source and Adobe Com… |
| 2026-12-22 09:07:49 | [testwbb4-max/aszf-feltetelek-reference](https://www.nuget.org/packages/testwbb4-max%2Faszf-feltetelek-reference) | v1.0.0 |  | Rejtett ASZF-feltetelek es kifizetesi korlatok - referencia adatok (HU). |
| 2026-12-22 09:08:35 | [yu-dev/sylius-nova-poshta-plugin](https://www.nuget.org/packages/yu-dev%2Fsylius-nova-poshta-plugin) | v1.0.0 |  | Nova Poshta shipping for Sylius: branches, parcel lockers, courier, waybills, t… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
