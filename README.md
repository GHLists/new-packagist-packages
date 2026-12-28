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

## Latest list — 2026-12-28 08:19 UTC

New packages created between 2026-12-28 07:22 UTC and 2026-12-28 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T08-19-38-815819Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 07:27:22 | [ianflanagan1/phpstan-no-functions-over-a-complexity-limit](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-functions-over-a-complexity-limit) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a function whose cognitive complexity is over a limit |
| 2026-12-28 07:27:22 | [ianflanagan1/phpstan-no-tuples](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-tuples) | v0.1.0 | Ian Flanagan | PHPStan rule reporting an array whose values are told apart only by their posit… |
| 2026-12-28 07:27:57 | [codeception/pest-bridge](https://www.nuget.org/packages/codeception%2Fpest-bridge) | 1.0.0-RC1 |  | Runs tests of Pest in Codeception, and brings its features to other tests |
| 2026-12-28 07:29:56 | [ianflanagan1/phpstan-no-boolean-parameters-or-properties](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-boolean-parameters-or-properties) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a boolean parameter or property, whose true and false sa… |
| 2026-12-28 07:30:56 | [kohasolutions/koha-api-client](https://www.nuget.org/packages/kohasolutions%2Fkoha-api-client) | v1.0.0 | Koha Solutions | PHP client for the REST API of the Koha library system: sign-in, paging, clear… |
| 2026-12-28 07:32:21 | [ianflanagan1/phpstan-no-array-casts-of-objects](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-array-casts-of-objects) | v0.1.0 | Ian Flanagan | PHPStan rule reporting an array cast of an object, which gives out its private… |
| 2026-12-28 07:32:21 | [ianflanagan1/phpstan-no-assert-calls](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-assert-calls) | v0.1.0 | Ian Flanagan | PHPStan rule reporting every assert() call, which claims a condition PHPStan ha… |
| 2026-12-28 07:32:21 | [ianflanagan1/phpstan-no-callable-type](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-callable-type) | v0.1.0 | Ian Flanagan | PHPStan rule reporting callable in native and PHPDoc types, which accept a func… |
| 2026-12-28 07:32:21 | [ianflanagan1/phpstan-no-calls-through-a-name-held-in-a-variable](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-calls-through-a-name-held-in-a-variable) | v0.1.0 | Ian Flanagan | PHPStan rule reporting calls through a function, method or class name held in a… |
| 2026-12-28 07:32:21 | [ianflanagan1/phpstan-no-computed-includes](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-computed-includes) | v0.1.0 | Ian Flanagan | PHPStan rule reporting an include or require of a path worked out at run time |
| 2026-12-28 07:32:25 | [ianflanagan1/phpstan-no-dependency-cycles-between-classes](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-dependency-cycles-between-classes) | v0.1.0 | Ian Flanagan | PHPStan rule reporting classes that depend on each other in a cycle |
| 2026-12-28 07:32:25 | [ianflanagan1/phpstan-no-dropped-return-values](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-dropped-return-values) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a call whose return value nothing uses |
| 2026-12-28 07:32:25 | [ianflanagan1/phpstan-no-empty-branches](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-empty-branches) | v0.1.0 | Ian Flanagan | PHPStan rule reporting an if, elseif, else or catch that does nothing |
| 2026-12-28 07:32:28 | [ianflanagan1/phpstan-no-extends-except-php-exceptions-and-listed-parents](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-extends-except-php-exceptions-and-listed-parents) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a class that extends a class other than a listed parent… |
| 2026-12-28 07:32:28 | [ianflanagan1/phpstan-no-false-in-union-types](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-false-in-union-types) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a return type that is a union with false, which stands f… |
| 2026-12-28 07:32:28 | [ianflanagan1/phpstan-no-getters](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-getters) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a method that only returns a property |
| 2026-12-28 07:32:28 | [ianflanagan1/phpstan-no-implicitly-called-methods](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-implicitly-called-methods) | v0.1.0 | Ian Flanagan | Three PHPStan rules reporting methods PHP runs with no call that names them: ma… |
| 2026-12-28 07:32:31 | [ianflanagan1/phpstan-no-isset-coalesce-or-empty-on-partly-declared-properties](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-isset-coalesce-or-empty-on-partly-declared-properties) | v0.1.0 | Ian Flanagan | PHPStan rule reporting ??, isset() and empty() on a property that only some of… |
| 2026-12-28 07:32:31 | [ianflanagan1/phpstan-no-malformed-value-classes](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-malformed-value-classes) | v0.1.0 | Ian Flanagan | PHPStan rules reporting a class marked as a value that could be built unchecked… |
| 2026-12-28 07:32:31 | [ianflanagan1/phpstan-no-match-defaults-or-switches-on-closed-families](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-match-defaults-or-switches-on-closed-families) | v0.1.0 | Ian Flanagan | Two PHPStan rules reporting a default arm in a match on an enum or sealed type,… |
| 2026-12-28 07:32:31 | [ianflanagan1/phpstan-no-misnamed-foreach-values-over-plural-variables-and-properties](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-misnamed-foreach-values-over-plural-variables-and-properties) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a foreach value not named for the singular of the plural… |
| 2026-12-28 07:32:31 | [ianflanagan1/phpstan-no-parameter-changes](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-parameter-changes) | v0.1.0 | Ian Flanagan | PHPStan rules reporting a parameter that a function reassigns, takes by referen… |
| 2026-12-28 07:32:34 | [ianflanagan1/phpstan-no-parameter-defaults-except-inherited](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-parameter-defaults-except-inherited) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a parameter with a default value, unless a signature it… |
| 2026-12-28 07:32:34 | [ianflanagan1/phpstan-no-phpdoc-param-types-beyond-native-in-listed-paths](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-phpdoc-param-types-beyond-native-in-listed-paths) | v0.1.0 | Ian Flanagan | PHPStan rule reporting PHPDoc parameter types beyond the native type on the pub… |
| 2026-12-28 07:32:34 | [ianflanagan1/phpstan-no-sealed-variants-in-other-namespaces](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-sealed-variants-in-other-namespaces) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a variant of a sealed type that is declared in another n… |
| 2026-12-28 07:32:35 | [ianflanagan1/phpstan-no-static-methods-taking-their-own-class](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-static-methods-taking-their-own-class) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a static method that takes a value of its own class, whi… |
| 2026-12-28 07:32:36 | [ianflanagan1/phpstan-no-static-state-outside-listed-paths](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-static-state-outside-listed-paths) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a static property or static variable outside the paths l… |
| 2026-12-28 07:32:37 | [ianflanagan1/phpstan-no-traits](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-traits) | v0.1.0 | Ian Flanagan | PHPStan rules reporting the use and the declaration of a trait, which brings in… |
| 2026-12-28 07:32:37 | [ianflanagan1/phpstan-no-variable-variables](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-variable-variables) | v0.1.0 | Ian Flanagan | PHPStan rule reporting variable variables and variable property names |
| 2026-12-28 07:32:37 | [ianflanagan1/phpstan-only-checked-phpdoc-tags](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-only-checked-phpdoc-tags) | v0.1.0 | Ian Flanagan | PHPStan rule reporting every PHPDoc tag that PHPStan takes as true without chec… |
| 2026-12-28 07:32:38 | [ianflanagan1/phpstan-only-promoted-parameters-in-constructors](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-only-promoted-parameters-in-constructors) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a constructor that does anything but promote its paramet… |
| 2026-12-28 07:32:40 | [ianflanagan1/php-facts-interface-kinds](https://www.nuget.org/packages/ianflanagan1%2Fphp-facts-interface-kinds) | v0.1.0 | Ian Flanagan | Tells PHPStan rules which kind of interface one is: sealed, a marker or open |
| 2026-12-28 07:45:15 | [sebastian/phpstan-rules](https://www.nuget.org/packages/sebastian%2Fphpstan-rules) | 1.0.0 | Sebastian Bergmann | Collection of rules for PHPStan |
| 2026-12-28 07:47:00 | [waland/waland](https://www.nuget.org/packages/waland%2Fwaland) | v0.2.0 | Waland | Official PHP SDK for the Waland WhatsApp API |
| 2026-12-28 07:48:43 | [ianflanagan1/phpstan-no-concrete-type-tests-on-open-interfaces](https://www.nuget.org/packages/ianflanagan1%2Fphpstan-no-concrete-type-tests-on-open-interfaces) | v0.1.0 | Ian Flanagan | PHPStan rule reporting a test of which class implements an open interface |
| 2026-12-28 07:51:26 | [usualtool/ut-rag](https://www.nuget.org/packages/usualtool%2Fut-rag) | v1.0 | Huang Hui | UTFramework Extension: RAG knowledge base. |
| 2026-12-28 08:01:02 | [adachsoft/ai-team-tool](https://www.nuget.org/packages/adachsoft%2Fai-team-tool) | v0.2.0 | Arkadiusz Adach | AI tool for AI Team agents and conversations, generated from the AI Agent API O… |
| 2026-12-28 08:09:10 | [blackaha/magento1-module-dynamic-pricing](https://www.nuget.org/packages/blackaha%2Fmagento1-module-dynamic-pricing) | 1.0.1 | BlackAha | Keeps your Magento 1 / OpenMage product prices in line with the prices you set… |
| 2026-12-28 08:09:53 | [devqon/admin-ui](https://www.nuget.org/packages/devqon%2Fadmin-ui) | 1.7.16 |  | DevQon administration interface |
| 2026-12-28 08:09:53 | [devqon/core](https://www.nuget.org/packages/devqon%2Fcore) | 11.5.14.1 | DevQon | DevQon core: framework for content, product and asset management |
| 2026-12-28 08:09:53 | [devqon/devqon](https://www.nuget.org/packages/devqon%2Fdevqon) | 11.5.14.1 |  | DevQon data management platform |
| 2026-12-28 08:09:53 | [devqon/editor](https://www.nuget.org/packages/devqon%2Feditor) | 1.0.3 |  | DevQon text editor |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
