---
title: Migrating from XOOPS 2.5 to 4.x
description: The way from XOOPS 2.5 to 4.0 in three short trips, each with a good place to rest.
---

:::note[Developer Preview]
XOOPS 4.0 cannot be downloaded yet, and the Developer Preview will not be for live sites. The first two trips on this page are for today, and they are worth it on their own.
:::

Between XOOPS 2.5 and 4.0 there are many years. PHP has changed, the template engine has changed, the database has changed. You could jump over all of it in one night. But if something does not work the next morning, you do not know which change it was.

So take three short trips instead. After each one, your site works, and you can stay there as long as you like.

| Trip | From | To | You find out |
|---|---|---|---|
| [1](#trip-1-the-latest-25-on-a-new-php) | Your XOOPS 2.5 | The latest XOOPS 2.5.11 on PHP 8.2 or newer | Which modules are too old for PHP 8 |
| [2](#trip-2-xoops-27) | XOOPS 2.5.11 | The latest XOOPS 2.7 | Which themes need a repair |
| [3](#trip-3-xoops-40) | XOOPS 2.7 | XOOPS 4.0 | Not much, if the first two went well |

XOOPS 2.5 gets security fixes until May 15, 2027. That is enough time to do this without a hurry, but do not wait for the last week.

## Before every trip

- [ ] **Write down your modules with their versions, your PHP version, and every file of XOOPS that you have changed yourself.** An update replaces such files. A theme with a name of its own is safe.
- [ ] **Try it on a copy** of your site first. This also shows you that you can restore a backup.
- [ ] **Turn the site off** for visitors: System > Preferences > General Settings.
- [ ] **Then make a fresh backup** of all files **and** of the database. Stop cron jobs first, and ask other administrators to wait: they can still sign in while the site is off, and what they write now would be missing in the backup.

When the trip is done and everything works, turn the site on again.

## Trip 1: The latest 2.5, on a new PHP

1. Copy the files of the latest XOOPS 2.5.11 over your site, but not the folder `install`, and copy the folder `upgrade` to it. If you have moved `xoops_lib` and `xoops_data` to another place, copy the new ones there. This version runs on PHP 7.4 to 8.5, so it is the bridge between the old and the new world.
2. Look up your PHP version in the menu of your hosting company. If it is older than 7.4, switch to 7.4 **now**, before you open the site again. A very old XOOPS does not run on PHP 7.4, and the new one does not run on less.
3. Open `/upgrade/preflight.php` in the browser. It checks the templates of your themes and modules, because their engine is new, too. Repair what it reports. Then search your own templates for `<{php}>` as well: this tag no longer works, and the check of 2.5.11 does not report it. If you use a template set of your own (System > Templates), look there, too, because the check reads only files. After that, open `/upgrade/` and follow the wizard.
4. Update your modules.
5. Switch to PHP 8.2 or newer, best to 8.4. Most hosting companies have a menu for this, and you can switch back.
6. Click through your site, and look at the error log.
7. Delete the folder `upgrade`, and turn your site on again.

If a module stops, look for a new version in the organization [XoopsModules](https://github.com/XoopsModules). If there is none, see the [PHP 8 Compatibility Guide](../php-8/), or ask in the [forum](https://xoops.org/modules/newbb/). A module that nobody needs any more can go now. It will never be easier.

**A good place to rest.** But remember the date above.

## Trip 2: XOOPS 2.7

XOOPS 2.7 needs PHP 8.2 or newer, which you have now, and MySQL 5.7.8 or MariaDB 10.6.

1. Copy the new files over your site, but not the folder `install`. Your `mainfile.php` stays.
2. Copy the folder `upgrade` to your site and open `/upgrade` in the browser.
3. The wizard checks the templates of your themes and modules. It can repair many old tags itself, and it names the files that need your hand.
4. Follow the wizard, then update the system module and your other modules.
5. Delete the folder `upgrade`, and an old folder `install` if there is one.
6. Turn your site on again.

The guide for XOOPS 2.7 has the details: [Upgrading XOOPS](/xoops-docs/2.7/installation/upgrade/).

**The best place to rest.** XOOPS 2.7 is the current version for live sites. Stay here until XOOPS 4.0 is final, and longer if you like.

## Trip 3: XOOPS 4.0

By now you have done the hard part. What is left is a newer PHP, a newer database, and the same wizard again: [Migrating from XOOPS 2.7](../from-2-7/).

## Can I skip a trip?

The wizard of XOOPS 4.0 knows all steps from the old versions. So one jump may work. We do not recommend it for a site that you care about: three changes at once are much harder to understand than one.

You do not have to stop at every small version, though. From 2.5.11, go straight to the **latest** 2.7. From there, go straight to 4.0.

## My own modules and themes

- **A module that you wrote** usually needs small repairs for PHP 8, and then runs on 2.7 and 4.0. You do not have to rewrite it. [Upgrading Existing Modules](../modules/) goes through it step by step, with one version for XOOPS 2.7 and 4.0.
- **A theme** needs a look at its templates. The wizard names each file and says what to do.
- **Changes in files of the core** are lost with every update. Write them down before trip 1. Many can move to a small module with a [preload](../../implementation/event-system/), and some are not needed any more.
