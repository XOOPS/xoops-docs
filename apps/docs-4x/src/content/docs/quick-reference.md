---
title: "Quick Reference"
description: "The lines that you look up again and again, on one page"
---

One page to keep open beside your editor. Each part links to the guide that explains it. The examples come from the Tool Shed of [Getting Started](../module-guide/getting-started/) and ran on XOOPS 4.0 with XMF 2.0.0 Alpha 3.

## Files of a module

```text
modules/toolshed/
├── admin/
│   ├── about.php                     version, author, license
│   ├── index.php                     the overview
│   ├── menu.php                      the tabs
│   └── workspace-tools.php           styles and search of the administration
├── assets/images/logoModule.png      92 by 52 pixels
├── language/english/
│   ├── help/help.tpl                 the manual
│   ├── admin.php                     texts for the administration
│   ├── main.php                      texts for your pages
│   └── modinfo.php                   texts for the module list
├── preloads/core.php                 reacts to the core
├── sql/mysql.sql                     tables, for the installation
├── src/                              your classes
│   ├── Api/ToolApi.php
│   └── Tool.php
├── templates/toolshed_index.tpl
├── api.php                           the web API, if you offer one
├── autoload.php                      finds the classes in src
├── index.php                         the page
└── xoops_version.php                 name, version, templates, tables
```

Only `xoops_version.php` and the language file `modinfo.php` are required. Add the others when you need them.

## Start of a page

```php
use Xmf\Request;

require dirname(__DIR__, 2) . '/mainfile.php';
require __DIR__ . '/autoload.php';

$page = $xoops->header('toolshed_index.tpl');
$page->assign(['number' => Request::getInt('page', 1, 'GET')]);
$xoops->footer();
```

| You need | Write |
|---|---|
| Is it a member? | `$xoops->user()->isMember()` |
| The number of the member, 0 for a guest | `$xoops->user()->id()` |
| The name of the visitor, as plain text | `$xoops->user()->name()` |
| May the visitor do this? | `$xoops->user()->may('toolshed_offer')` |
| Does the visitor look after this module? | `$xoops->user()->isAdmin()` |
| The old object of the member, or `null` | `$xoops->user()->account()` |
| The name of a member, ready for HTML | `XoopsUser::getUnameFromId($id)`, in a template `<{$id\|member}>` |
| The database | `$xoops->db()` |
| A date for the visitor | `formatTimestamp($time, 's')`, in a template `<{$time\|day}>` |
| A message, then another page | `$xoops->redirect('index.php', $message)` |

In a function or a class, where `$xoops` is not at hand, `\Xoops::getInstance()` gives you the same object.

[Getting Started, step 4](../module-guide/getting-started/#step-4-the-page)

## A page of the administration

```php title="admin/index.php"
<?php

require dirname(__DIR__, 3) . '/include/cp_header.php';

$xoops->header();
$xoops->admin()->home(['Tools' => 12, 'Lent' => 3]);
$xoops->footer();
```

| You need | Write |
|---|---|
| The page About | `$xoops->admin()->about()` |
| A template of your own, from `templates/admin` | `$page = $xoops->header('toolshed_tools.tpl')` |
| Work that waits for somebody | `$xoops->admin()->home($numbers, [['label' => $text, 'url' => $address, 'count' => 2]])` |

[Getting Started, step 6](../module-guide/getting-started/#step-6-an-administration)

## A form, safely

In the template, inside the form:

```smarty
<{securityToken}>
```

On the page, before you change anything:

```php
if ($xoops->received(message: _MD_TOOLSHED_TRY_AGAIN)) {
    // Somebody sent the form, and it comes from this site.
}
```

When the token is missing or too old, the visitor goes back to `index.php` and reads the message.

## An object and its table

```php
use Xmf\Attribute\Column;
use Xmf\Attribute\Table;

#[Table('toolshed_tools')]
final class Tool
{
    #[Column(primaryKey: true, autoIncrement: true)]
    public private(set) int $id = 0;

    #[Column]
    public private(set) string $name;

    #[Column]
    public private(set) int $ownerId; // the column is owner_id

    #[Column]
    public private(set) int $borrowerId = 0;

    #[Column]
    public private(set) int $dueAt = 0;

    // The constructor and the rules follow here
}
```

```sql
CREATE TABLE toolshed_tools (
    id          INT UNSIGNED NOT NULL AUTO_INCREMENT,
    name        VARCHAR(100) NOT NULL,
    owner_id    INT UNSIGNED NOT NULL,
    borrower_id INT UNSIGNED NOT NULL DEFAULT 0,
    due_at      INT UNSIGNED NOT NULL DEFAULT 0,
    PRIMARY KEY (id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;
```

[Getting Started, step 3](../module-guide/getting-started/#step-3-a-place-for-the-tools)

## Find and save

```php
use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\Tool;

$tools = new EntityRepository($xoops->db(), Tool::class);
$free  = $tools->query()->where('borrower_id', '=', 0);

echo $tools->find(1)->name, "\n";
echo $tools->count($free), ' of ', $tools->count(), " are free\n";
var_dump($tools->exists(999));
```

```text
Hedge trimmer
3 of 3 are free
bool(false)
```

| You want to | Write |
|---|---|
| Save | `$tools->save($tool)` |
| Save only when nobody was faster | `$tools->saveIfUnchanged($tool)`, throws `OptimisticLockException` |
| Delete | `$tools->delete($tool)` |
| One of several | `$tools->findOne($query)` |
| 20 at a time, the second page | `->orderBy('name')->orderBy('id')->limit(20)->offset(20)` |
| All or nothing | `$tools->transaction(fn() => ...)` |

## A rule that says no

```php
if ($memberId === $this->ownerId) {
    throw new LoanRefused(Refusal::Own); // an enum lists the reasons
}
```

The class throws, the page catches and shows the text. [Getting Started, step 2](../module-guide/getting-started/#step-2-the-rules-of-the-shed)

## Something has happened

| In | Write |
|---|---|
| The object | `$this->recordEvent(new ToolBorrowed(...))` |
| The setup | `$listeners->addListener(ToolBorrowed::class, new TellTheOwner())` |
| The repository | `new EntityRepository($xoops->db(), Tool::class, new EventBus($listeners))` |
| The core | `public static function eventCoreBehaviorUserDelete(XoopsUser $user)` in `preloads/core.php` |

[Events](../implementation/event-system/)

## Web API

```php
use Xmf\Api\ApiResponse;

$answer = (new ApiResponse(true, ['id' => 1, 'name' => 'Hedge trimmer']))->toHttpResponse();

echo $answer->status, ' ', json_encode($answer->body), "\n";
```

```text
200 {"success":true,"data":{"id":1,"name":"Hedge trimmer"}}
```

`$answer->emit()` sends it.

| Status | Meaning |
|---|---|
| 200 | Done |
| 201 | Created |
| 400 | Not readable |
| 401 | Please sign in |
| 403 | You may not do this |
| 404 | There is no such thing |
| 405 | This is not possible here |
| 409 | The rules say no, or somebody was faster |
| 415 | Please send JSON |
| 422 | Readable, but a value is wrong |
| 429 | Too many requests |
| 500 | A fault in the module |

[Web API](../implementation/rest-api/) · [Middleware](../implementation/middleware/)

## Texts

| File | Prefix | For |
|---|---|---|
| `modinfo.php` | `_MI_TOOLSHED_` | Module list, menu, settings |
| `main.php` | `_MD_TOOLSHED_` | Your pages |
| `admin.php` | `_AM_TOOLSHED_` | Administration |
| `blocks.php` | `_MB_TOOLSHED_` | Blocks |

In a template: `<{$smarty.const._MD_TOOLSHED_TITLE}>`

## Templates

| You want to | Write |
|---|---|
| Show a text | `<{$name}>` |
| Show a text of a visitor | `<{$name\|escape}>` |
| Ask | `<{if $isMember}> ... <{else}> ... <{/if}>` |
| Repeat | `<{foreach $tools as $tool}> ... <{/foreach}>` |
| Address of the site | `<{$xoops_url}>` |

## Everyday commands

| You want to | Run |
|---|---|
| Install the tools for tests | `composer install` |
| Run the tests | `vendor/bin/phpunit tests` |
| Check the syntax of a file | `php -l index.php` |

After you have changed a template, a setting or `xoops_version.php`, update the module in **System > Modules**.

## More

- [XMF Components](../implementation/xmf-components/): find a tool by what you want to do
- [Service Container](../implementation/dependency-injection/): one place that puts your module together
- [Architecture](../architecture/): the four libraries around the core
