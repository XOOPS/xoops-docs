---
title: "What's New in XOOPS 4.0"
description: "What XOOPS 4.0 adds, and what stays the same"
---

XOOPS 4.0 keeps the core that your modules know and adds four libraries around it. You decide what you use.

## At a glance

| | XOOPS 2.7 | XOOPS 4.0 |
|---|---|---|
| PHP | 8.2 | 8.4 |
| Database | MySQL 5.7.8 or MariaDB 10.6 | MySQL 8.4 or MariaDB 10.11 |
| Templates | Smarty 4 | Smarty 5 |
| Existing modules | work | most work without a change, see [below](#what-stays-the-same) |
| New modules | handlers and XMF 1 | handlers, or any of the four libraries |

## Four libraries

| Library | What is new |
|---|---|
| **XCF**, XOOPS Core Foundation | SQL with typed parameters, transactions, PSR-15 middleware, a service container, access rules |
| **XMF 2.0**, XOOPS Module Framework | Tables, forms and widgets that the theme draws, events, a web API, an outbox for messages, webhooks |
| **XTF**, XOOPS Theme Framework | Design tokens, layouts with slots, dashboards, theme settings with a preview |
| **XBO**, XOOPS Business Objects | Money that does not lose a cent, invoices, number series, approvals, payroll |

The [architecture page](../architecture/) explains how they work together, and the [diagrams](../architecture/diagrams/) show it.

## Pages that are easier to read

Every page has the object `$xoops`. It opens the page, knows the visitor, receives forms and sends the page:

```php
$page = $xoops->header('toolshed_index.tpl');
$page->assign(['name' => $xoops->user()->name()]);
$xoops->footer();
```

It comes with XOOPS 2.8, too, so a page can run on both. [Getting Started](../module-guide/getting-started/) shows it in a real module.

## Standards

The libraries use the standards of the PHP world, so other packages fit in:

- **PSR-7, PSR-15 and PSR-17** for web requests and middleware
- **PSR-11** for the service container
- **PSR-14** for events
- **PSR-3, PSR-4 and PSR-16** for logs, class loading and cache

## What stays the same

These parts of the core work as before:

- `XoopsObject` and the handlers, with `Criteria` and `CriteriaCompo`
- `header.php`, `footer.php`, `$xoopsDB`, `$xoopsUser` and `$xoopsTpl`
- `$_GET` and `$_POST`, although `Xmf\Request` is the safer way
- `XoopsObjectTree`, blocks, comments, notifications and permissions
- preloads, language files and template overrides in themes
- `xoops_version.php`

We tested this with 60 published modules, without changing a line. 53 of them install on both XOOPS 2.7.7 and XOOPS 4.0. We opened their 817 pages on both, with PHP 8.4, and 816 work on 4.0 as well as before, or better.

## What can need a change

- **PHP 8.4.** An old module may need small changes. They help on XOOPS 2.7 and 2.8, too. See the [PHP 8 Compatibility Guide](../migration/php-8/).
- **Smarty 5.** PHP code in templates, `<{php}>`, no longer works. The upgrade checks your themes and modules, and repairs what it can.

## Next steps

- [Try the libraries](../quick-start/)
- [Migrating from XOOPS 2.7](../migration/from-2-7/)
