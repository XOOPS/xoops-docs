---
title: "XOOPS 4.0 Architecture"
---

XOOPS 4.0 keeps the core that modules know and adds four libraries around it. Each library has one job, and a module uses only what it needs.

| Library | Its job | Namespace |
|---|---|---|
| [**XCF**](https://github.com/XOOPS/xcf), XOOPS Core Foundation | The base: database, web requests, services, access rules | `Xoops\Core` |
| [**XMF**](https://github.com/XOOPS/xmf/tree/2.0.x), XOOPS Module Framework | Everything a module needs: tables, forms, widgets, events, web services, permissions | `Xmf` |
| [**XTF**](https://github.com/XOOPS/xtf), XOOPS Theme Framework | The look: design tokens, layouts, dashboards, settings with a preview | `Xtf` |
| [**XBO**](https://github.com/XOOPS/xbo), XOOPS Business Objects | Business: money, invoices, number series, approvals, payroll | `Xoops\Xbo` |

:::note
All four are alpha versions for developers. Names can still change.
:::

## The big picture

```mermaid
flowchart TB
    subgraph M["Modules"]
        direction LR
        old["Existing module"]
        new["New module"]
    end
    xtf["<b>XTF</b><br/>colors · layouts · dashboards"]
    xbo["<b>XBO</b><br/>money · invoices · approvals"]
    xmf["<b>XMF</b><br/>tables · forms · widgets · events · web services · permissions"]
    xcf["<b>XCF</b><br/>database · web requests · services · access rules"]
    core["<b>XOOPS core</b><br/>users · groups · blocks · templates · handlers"]
    old --> core
    new --> xtf
    new --> xbo
    new --> xmf
    new --> xcf
    xtf -- "draws the widgets of" --> xmf
    xbo -- "uses repositories,<br/>queries and events of" --> xmf
    xmf -. "from Beta 1" .-> xcf
    xmf --> core
    xcf -- "can share the<br/>database connection of" --> core
    class xcf XCF
    class xmf XMF
    class xtf XTF
    class xbo XBO
    class core CORE
    class old,new MOD
    classDef XCF fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#431407
    classDef XMF fill:#e1eeff,stroke:#1d63d8,stroke-width:2px,color:#0b2a5b
    classDef XTF fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#3b0764
    classDef XBO fill:#def4f0,stroke:#0f766e,stroke-width:2px,color:#042f2e
    classDef CORE fill:#1f3b57,stroke:#1f3b57,stroke-width:2px,color:#ffffff
    classDef MOD fill:#eef1f4,stroke:#7b8a99,stroke-width:1.5px,color:#1b2a3a
    classDef PAGE fill:#ffffff,stroke:#1b2a3a,stroke-width:2px,color:#1b2a3a
    classDef STOP fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#450a0a
```

Two rules keep this simple:

- **The arrows point in one direction.** XCF knows nothing about modules, and XMF knows nothing about invoices. Each library can be understood and tested without the ones above it.
- **Nothing is required.** An existing module goes straight to the core, as it always has.

Today, XMF and XBO still have a service container or a database interface of their own. Until Beta 1, both will come from XCF.

See [Architecture Diagrams](./diagrams/) for the libraries at work: an invoice, a web API, a widget, events, and the bridge for existing modules.

## Which library for what?

| You want to | Use |
|---|---|
| Run SQL with typed parameters, or a transaction | `Xoops\Core\Database` |
| Answer web requests with PSR-15 middleware | `Xoops\Core\Http` |
| Decide who may do what | `Xoops\Core\Access`, and `Xmf\Permissions` for the permission pages |
| Show a table, form or widget and leave the look to the theme | `Xmf\Presentation` |
| Tell other parts that something happened | `Xmf\Event` |
| Offer a web API | `Xmf\Api` |
| Design a theme with settings | `Xtf\Theme`, `Xtf\Asset`, `Xtf\Customizer` |
| Calculate with money, make invoices or payslips | `Xoops\Xbo\Domain` |

### Example: a price that adds up

```php
use Xoops\Xbo\Domain\ValueObject\Currency;
use Xoops\Xbo\Domain\ValueObject\Money;

$shares = Money::of(100, Currency::USD())->split(3); // 33.34, 33.33, 33.33
```

### Example: all or nothing

```php
use Xoops\Core\Database\Parameter;

$db->transactional(static function ($db): void {
    $db->execute(
        'INSERT INTO story (title) VALUES (:title)',
        ['title' => Parameter::string('Hello')],
    );
});
```

## Inside a module

How you organize your own module is up to you. For larger modules we recommend layers with clear directions:

| Layer | Purpose | Knows about |
|-------|---------|--------------|
| **Presentation** | Pages, templates, web API, command line | Application |
| **Application** | Use cases: "publish an article" | Domain |
| **Domain** | Business rules, entities | Nothing else (pure PHP) |
| **Infrastructure** | Database, mail, other services | Implements what the domain asks for |

A small module doesn't need all of them. Start simple, and add a layer when it helps you.

### Identifiers

An entity can use an ordinary number or a [ULID](../implementation/ulid-storage/). Numbers are short and fit existing tables. ULIDs can be created before saving, and they don't show how many records you have. XBO uses numbers, Conduit uses ULIDs for its requests and messages.

## Existing modules

Existing modules keep working. The core of 4.0 is built directly on XOOPS 2.8: `XoopsObject`, the handlers, `$xoopsDB`, blocks, preloads and language files are where you left them.

To modernize a module step by step, put `HandlerToRepositoryBridge` of XMF in front of a new repository. Your old code keeps calling the handler, and your new code uses the repository:

```mermaid
flowchart TB
    subgraph today["Your code of today, unchanged"]
        direction LR
        b["Blocks"]
        s["Search"]
        a["Administration"]
    end
    api["getObjects() · get() · insert() · delete()"]
    bridge["<b>XMF</b> HandlerToRepositoryBridge<br/>looks like a XOOPS handler"]
    repo["Your new repository"]
    db[("The same table")]
    fresh["Your new code"]
    b --> api
    s --> api
    a --> api
    api --> bridge --> repo --> db
    fresh --> repo
    class bridge XMF
    class b,s,a,api,repo,fresh MOD
    class db CORE
    classDef XCF fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#431407
    classDef XMF fill:#e1eeff,stroke:#1d63d8,stroke-width:2px,color:#0b2a5b
    classDef XTF fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#3b0764
    classDef XBO fill:#def4f0,stroke:#0f766e,stroke-width:2px,color:#042f2e
    classDef CORE fill:#1f3b57,stroke:#1f3b57,stroke-width:2px,color:#ffffff
    classDef MOD fill:#eef1f4,stroke:#7b8a99,stroke-width:1.5px,color:#1b2a3a
    classDef PAGE fill:#ffffff,stroke:#1b2a3a,stroke-width:2px,color:#1b2a3a
    classDef STOP fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#450a0a
```

```php
use Xmf\Bridge\HandlerToRepositoryBridge;

$handler = new HandlerToRepositoryBridge($repository, $schema);

foreach ($handler->getObjects(new Criteria('guest', 'Ana')) as $booking) {
    echo $booking->getVar('guest');
}
```

The bridge covers the usual calls:

- a single `Criteria`, or a `CriteriaCompo` with one level, with sorting and limits
- the operators `=`, `!=`, `<>`, `<`, `<=`, `>`, `>=`, `LIKE` and `IN`
- tables with a number as the key

The bridge is only for tables with a number as the key. For a ULID, it finds nothing: use the repository there.

For criteria that it does not support, such as a `CriteriaCompo` inside another one, `GROUP BY` or an SQL function, it stops with a message that names the problem. Move such a call to the repository first.

XOOPS 4.0 needs PHP 8.4. Check your module with it, see the [PHP 8 Compatibility Guide](../migration/php-8/).

## Standards

- **PSR-3**: Logging
- **PSR-4**: Autoloading
- **PSR-7** and **PSR-17**: HTTP messages and their factories
- **PSR-11**: Service container
- **PSR-14**: Events
- **PSR-15**: HTTP middleware
- **PSR-16**: Cache

## Related documentation

- [Architecture Diagrams](./diagrams/)
- [Commands and Queries (CQRS)](../implementation/cqrs/)
- [XMF Components Guide](../implementation/xmf-components/)
- [Payroll with XBO](https://github.com/XOOPS/xbo/blob/master/docs/PAYROLL_TUTORIAL.md)
