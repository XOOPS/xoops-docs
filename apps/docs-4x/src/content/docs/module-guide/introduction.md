---
title: Module Development — XOOPS 4.x
description: How to build a module for XOOPS 4.x.
---

A module for XOOPS 4.0 is still a folder in `modules` with an `xoops_version.php`. What you know from XOOPS 2.7 stays right, so the [module guide for XOOPS 2.7](/xoops-docs/2.7/module-guide/introduction/) is a good start.

## What you can add

| Your module needs | Look at |
|---|---|
| Tables, forms, widgets, events or a web API | XMF 2.0 |
| SQL with typed parameters, middleware or access rules | XCF |
| Settings and layouts for a theme | XTF |
| Money, invoices, approvals or payroll | XBO |

See [Which library for what?](../../architecture/#which-library-for-what)

## Good habits

- Put your classes in the namespace `XoopsModules\YourModule`.
- Say in `xoops_version.php` what your module needs, so that XOOPS can warn the administrator:

```php
$modversion['min_php']   = '8.4';
$modversion['min_xoops'] = '4.0.0';
```

- Start simple. Add layers when your module grows. See [Inside a module](../../architecture/#inside-a-module).

## Build your first module

[Getting Started](../getting-started/) takes you from an empty page to a small module with its own rules, a table, an event and an administration, in six steps.

## Learn from finished modules

- [Payroll with XBO](https://github.com/XOOPS/xbo/blob/master/docs/PAYROLL_TUTORIAL.md)
- The demonstration modules will come with the Developer Preview, among them a blog with a web API and a page builder.
