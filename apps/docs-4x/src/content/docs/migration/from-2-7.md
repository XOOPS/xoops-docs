---
title: Migrating from XOOPS 2.7 to 4.x
description: What changes between XOOPS 2.7 and 4.0, for your site, your modules and your themes.
---

:::note[Developer Preview]
XOOPS 4.0 cannot be downloaded yet, and the Developer Preview will not be for live sites. You can prepare your site today, though.
:::

## What changes

| Area | 2.7 | 4.0 |
|---|---|---|
| PHP | 8.2 or newer | 8.4 or newer |
| Database | MySQL 5.7.8 or MariaDB 10.6 | MySQL 8.4 or MariaDB 10.11 |
| Templates | Smarty 4 | Smarty 5 |
| Module classes | `XoopsObject` and handlers | the same, plus the [four libraries](../../architecture/) |

## Prepare today

1. Update your site to the latest XOOPS 2.7.
2. Update your modules and themes.
3. Move to PHP 8.4. XOOPS 2.7 runs on it, too, so you can find problems early.
4. Ask your hosting company for MySQL 8.4 or MariaDB 10.11.

## The upgrade

The steps are the same as for an update of XOOPS 2.7:

1. Turn your site off for visitors: System > Preferences > General Settings.
2. Make a backup of all files and of the database.
3. Copy the new files over your site, but not the folder `install`. Your `mainfile.php` stays.
4. Copy the folder `upgrade` to your site and open `/upgrade` in the browser.
5. The wizard checks the templates of your themes and modules. One button repairs the usual old tags, and a copy of every changed file is kept.
6. Follow the wizard, then update the system module.
7. Delete the folder `upgrade`, and an old folder `install` if there is one.
8. Turn your site on again.

If the wizard was interrupted, open `/upgrade` again. It does only the steps that are still open. If that does not help, restore the files **and** the database from your backup, then start again.

Your content, members and settings stay, and your members do not have to sign in again.

## Modules

Most modules need no change. If one of them stops on PHP 8.4, look for a new version first, then see the [PHP 8 Compatibility Guide](../php-8/).

You do not have to rewrite a module for XOOPS 4.0. If you want to modernize it step by step, start with [Existing modules](../../architecture/#existing-modules).

## Themes

A theme for XOOPS 2.7 usually works. PHP code in a template, `<{php}>`, does not. The wizard names each file and says what to do.
