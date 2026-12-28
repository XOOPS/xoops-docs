---
title: Installation — XOOPS 4.x
description: What XOOPS 4.0 needs, and how an installation or an upgrade works.
---

:::note[Developer Preview]
XOOPS 4.0 cannot be downloaded yet. The Developer Preview is on its way. For a live site, use the current [XOOPS 2.7](/xoops-docs/2.7/).
:::

## Requirements

| Component | Minimum |
|---|---|
| PHP | 8.4 |
| Database | MySQL 8.4 or MariaDB 10.11 |

You do not need Composer on your server. The download contains all libraries.

## A new site

The installation works as you know it from XOOPS 2.7:

1. Unpack the download and copy the content of `htdocs` to your web server. The folders `xoops_lib` and `xoops_data` are inside it. For more safety, move them to a place that cannot be opened in a browser, and enter their new paths in the installer.
2. Create an empty database.
3. Open your site in the browser and follow the installer.
4. At the end, the installer renames its folder to `install_remove_` and some random characters. Delete this folder.

## An existing site

You keep your content, your members and your settings. See [Migrating from XOOPS 2.7](../migration/from-2-7/).
