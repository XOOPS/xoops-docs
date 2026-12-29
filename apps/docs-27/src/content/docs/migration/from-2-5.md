---
title: Upgrading from XOOPS 2.5 to 2.7
description: What to check before you go from XOOPS 2.5 to 2.7, the steps, and what to do if something does not work.
---

:::caution[Back up first]
Try the upgrade on a copy of your site. Then turn the real site off and make a fresh backup of all files **and** of the database before you change anything.
:::

## What changes for your site

| Area | XOOPS 2.5.11 | XOOPS 2.7 |
|---|---|---|
| PHP | 7.4 to 8.5 | 8.2 or newer |
| Database | MySQL or MariaDB | MySQL 5.7.8 or newer, or MariaDB (we test with 10.6 and newer) |
| Templates | Older themes may use tags of Smarty 3 | Smarty 4, which is stricter |

Your content, your members and your settings stay.

## Before you start

Try everything on a copy first. When it works there, do the same on the real site:

1. Write down your modules with their versions, your PHP version, and every file of XOOPS that you have changed yourself, for example in a theme that came with it. An update replaces these files. A theme with a name of its own is safe.
2. Turn your site off for visitors: System > Preferences > General Settings. Stop cron jobs, ask other administrators to wait, and make your backup now.
3. Update to the latest XOOPS 2.5.11, with its own `/upgrade/preflight.php` and `/upgrade/`. If your PHP is older than 7.4, switch to 7.4 after you have copied the new files and before you open the site again. Search your own templates for `<{php}>`: this tag no longer works. Look in your own template sets, too (System > Templates).
4. Update your modules.
5. Switch to PHP 8.2 to 8.5. The latest XOOPS 2.5.11 and XOOPS 2.7 both run on it, so you find modules that are too old **before** the upgrade.
6. Click through your site and look at the error log.

## The upgrade

1. Your site is still turned off. If you have turned it on since then, turn it off again and make a fresh backup.
2. Download the latest XOOPS **2.7** from the [releases of XOOPS](https://github.com/XOOPS/xoops/releases). A beta version is not for a live site.
3. Copy the content of `htdocs` over your site, but not the folder `install`. The folders `xoops_lib` and `xoops_data` are part of it. If you have moved them, copy the new ones to their places. Your `mainfile.php` stays.
4. Copy the folder `upgrade` to your site.
5. Open `/upgrade/preflight.php` in the browser. It checks the templates of your themes and modules, and it can repair many of them. See [Preflight Check](../../installation/upgrade/preflight/).
6. Open `/upgrade/` and follow the wizard.
7. Update the system module, then your other modules: System > Modules.
8. Delete the folder `upgrade`, and an old folder `install` or `install_remove_...` if there is one.
9. Turn your site on again.

[Upgrading XOOPS](../../installation/upgrade/) explains each step with pictures.

## If something does not work

- **A page of a module stays empty or shows an error.** Look for a new version of the module, for example in the organization [XoopsModules](https://github.com/XoopsModules). Until then, deactivate the module, and the rest of the site works. Protector is the exception: it guards your site, so do not leave it off.
- **The site looks broken.** Empty the cache folders: System > Maintenance. Then try another theme to find out whether your theme is the reason.
- **Protector has locked you out, or the button Finish does not work.** The file `docs/README.txt` in the download has a section for each of them.
- **You want to go back.** Restore the files and the database from your backup, always both together, and switch back to the PHP version that you wrote down.
