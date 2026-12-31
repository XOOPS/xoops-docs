---
title: "Upgrading Existing Modules"
description: "Four small steps for a module that you already have, and good places to stop"
---

You have a module. It works, people use it, and nobody wants to write it again. Good news: you do not have to. The core of XOOPS 4.0 still has `XoopsObject`, handlers, blocks and preloads, and most modules run as they are.

Think of an old house. You do not tear it down because the kitchen is dark. You repair the locks first, then one room, then the next. You live in it the whole time.

This guide takes a real module through four such steps. After each one, the module works, and you can stop there.

| Step | You get | Runs on |
|---|---|---|
| [0](#step-0-does-it-run) | Certainty that it runs | 2.7 and 4.0 |
| [1](#step-1-repair-the-locks) | Safe forms and buttons | 2.7 and 4.0 |
| [2](#step-2-give-the-rules-a-home) | The rules for new notices in one place, with tests | 2.7 and 4.0 |
| [3](#step-3-a-new-way-to-the-same-table) | Pages without handlers | 4.0 |
| [4](#step-4-the-last-room) | No old class left | 4.0 |

For many modules, step 2 is the best place to stop: one version for XOOPS 2.7 and 4.0.

We ran every step on XOOPS 4.0, with the same notices in the same table from the first step to the last. Steps 0 to 2 also ran on XOOPS 2.7.7 with PHP 8.2.

## The module: Notice Board

The members of a garden club leave short notices: "Apples to give away". A notice stays for 30 days, and its author can remove it. The module is from the days of XOOPS 2.5:

```text
modules/noticeboard/
├── assets/images/logoModule.png
├── blocks/latest.php              the three latest notices
├── class/notice.php               NoticeboardNotice and its handler
├── language/english/
│   ├── main.php
│   └── modinfo.php
├── sql/mysql.sql
├── templates/
│   ├── noticeboard_block_latest.tpl
│   └── noticeboard_index.tpl
├── index.php                      list, form and buttons
└── xoops_version.php
```

This part of `index.php` saves and removes notices:

```php title="index.php"
if ($uid && isset($_POST['text'])) {
    $notice = $handler->create();
    $notice->setVar('uid', $uid);
    $notice->setVar('text', $_POST['text']);
    $notice->setVar('posted', time());
    $handler->insert($notice);
    redirect_header('index.php', 2, _MD_NOTICEBOARD_SAVED);
}

if ($uid && isset($_GET['delete'])) {
    $notice = $handler->get($_GET['delete']);
    if ($notice->getVar('uid') == $uid) {
        $handler->delete($notice);
    }
    redirect_header('index.php', 2, _MD_NOTICEBOARD_REMOVED);
}
```

It is short, and it works. It also has three problems that you will find in many modules of that time. We come to them in a moment.

## Step 0: Does it run?

Do not change anything yet. Copy your site, upgrade the copy to XOOPS 4.0, and look:

1. **The upgrade wizard** checks the templates of all modules for Smarty 5 and repairs the usual old tags.
2. **Update the module** in System > Modules, and open each page, each block and the administration.
3. **Read the error log of PHP.** Most messages come from PHP 8, not from XOOPS. The [PHP 8 Compatibility Guide](../php-8/) explains them.
4. **Look at queries with `GROUP BY`.** XOOPS 4.0 still accepts the old ones, a later version may not. [Repair Lists That Use GROUP BY](https://xoops.github.io/xoops-docs/2.7/module-guide/database/group-by/) shows how.
5. **Put the module under version control**, if it is not yet. From now on, every step is one commit that you can take back.

Is the log empty? Then your module is ready for XOOPS 4.0. Everything that follows makes it better, not possible.

## Step 1: Repair the locks

Look at the old code again:

- **The form has no token.** A page on another website can send this form in the name of your member.
- **A link deletes.** `index.php?delete=5` changes something with a simple click. A picture with this address in a forum post is enough to do it.
- **`$_POST` goes straight into the object**, whatever it contains. And if somebody asks for a notice that does not exist, the page stops with an error.

The repair needs no new classes. `Xmf\Request` and the token are in XOOPS 2.7, too:

```php title="index.php"
if ($uid > 0 && Request::getMethod() === 'POST') {
    if (!$xoopsSecurity->check()) {
        redirect_header('index.php', 3, _MD_NOTICEBOARD_TRY_AGAIN);
    }

    if (Request::getCmd('action', '', 'POST') === 'remove') {
        $notice = $handler->get(Request::getInt('id', 0, 'POST'));
        if (is_object($notice) && (int) $notice->getVar('uid') === $uid) {
            $handler->delete($notice);
        }
        redirect_header('index.php', 2, _MD_NOTICEBOARD_REMOVED);
    }

    $notice = $handler->create();
    $notice->setVar('uid', $uid);
    $notice->setVar('text', Request::getString('text', '', 'POST'));
    $notice->setVar('posted', time());
    $handler->insert($notice);
    redirect_header('index.php', 2, _MD_NOTICEBOARD_SAVED);
}
```

At the top of the file, add `use Xmf\Request;`. In the template, the link becomes a small form, and each form gets the token:

```smarty title="templates/noticeboard_index.tpl"
    <{if $notice.mine}>
        <form method="post" action="index.php">
            <{securityToken}>
            <input type="hidden" name="action" value="remove">
            <input type="hidden" name="id" value="<{$notice.id}>">
            <button type="submit"><{$smarty.const._MD_NOTICEBOARD_REMOVE}></button>
        </form>
    <{/if}>
```

Note that `getString()` also removes HTML from the text. For a notice that is right. If your members may write HTML, use `getText()` and clean the text when you show it.

**A good place to stop** if you have many modules. Do this step for all of them before you do the next one for any.

## Step 2: Give the rules a home

How long does a notice stay on the board? `index.php` says:

```php
$criteria = new Criteria('posted', time() - 30 * 86400, '>');
```

And the block says:

```php
$criteria = new Criteria('posted', time() - 14 * 86400, '>');
```

Which one is right? Nobody remembers. This is how most old modules grow: a rule is written where it is needed, then again somewhere else, and one day the two disagree.

So ask first, without looking at the code: what are the rules of the board?

- A notice has 1 to 500 characters.
- It stays for 30 days.
- Its author can remove it.

Then write them down once, in a class that knows nothing about XOOPS or a database:

```php title="src/Notice.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Noticeboard;

/** A short text that a member leaves on the board. */
final class Notice
{
    private const DAYS_ON_THE_BOARD = 30;
    private const LONGEST_TEXT      = 500;

    public readonly string $text;

    public function __construct(
        public readonly int $authorId,
        string $text,
        public readonly int $postedAt,
    ) {
        $text = trim($text);
        if ($text === '' || mb_strlen($text) > self::LONGEST_TEXT) {
            throw new \DomainException('A notice has 1 to 500 characters.');
        }
        $this->text = $text;
    }

    /** Whatever is older has left the board. */
    public static function oldestVisible(int $now): int
    {
        return $now - self::DAYS_ON_THE_BOARD * 86400;
    }
}
```

`readonly` says that nobody changes a notice after it was written. This class runs with PHP 8.2, so it works on XOOPS 2.7 as well.

The third rule is still in `index.php`. It is there only once, and it is about a notice that is in the table already. Its turn comes in step 3.

The handler stays. The page asks the new class first, and stores what comes out:

```php title="index.php"
    try {
        $new = new Notice($uid, Request::getString('text', '', 'POST'), time());
    } catch (DomainException) {
        redirect_header('index.php', 3, _MD_NOTICEBOARD_LENGTH);
    }
    $notice = $handler->create();
    $notice->setVar('uid', $new->authorId);
    $notice->setVar('text', $new->text);
    $notice->setVar('posted', $new->postedAt);
    $handler->insert($notice);
    redirect_header('index.php', 2, _MD_NOTICEBOARD_SAVED);
```

The page and the block use the same line for the 30 days, so they cannot disagree any more:

```php
$criteria = new Criteria('posted', Notice::oldestVisible(time()), '>=');
```

XOOPS does not know your folder `src` yet. Load this small file at the top of `index.php` and of the block, and add `use XoopsModules\Noticeboard\Notice;` to both:

```php title="autoload.php"
<?php

// XoopsModules\Noticeboard\Notice is in src/Notice.php.
spl_autoload_register(static function (string $class): void {
    $prefix = 'XoopsModules\\Noticeboard\\';
    $file   = __DIR__ . '/src/' . str_replace('\\', '/', substr($class, strlen($prefix))) . '.php';
    if (str_starts_with($class, $prefix) && is_file($file)) {
        require $file;
    }
});
```

### Now you can test

Before, a test needed a database, a member and a browser. The rules need none of them, only PHPUnit 10 or newer and the small file from above:

```php title="tests/NoticeTest.php"
<?php

declare(strict_types=1);

use PHPUnit\Framework\Attributes\TestWith;
use PHPUnit\Framework\TestCase;
use XoopsModules\Noticeboard\Notice;

final class NoticeTest extends TestCase
{
    public function testSpacesAroundTheTextAreRemoved(): void
    {
        self::assertSame('Apples to give away', (new Notice(2, " Apples to give away\n", 0))->text);
    }

    #[TestWith([''])]
    #[TestWith(['   '])]
    public function testAnEmptyNoticeIsRefused(string $text): void
    {
        $this->expectException(DomainException::class);
        new Notice(2, $text, 0);
    }

    public function testANoticeStaysFor30Days(): void
    {
        self::assertSame('2027-05-01', date('Y-m-d', Notice::oldestVisible(strtotime('2027-05-31 12:00'))));
    }
}
```

```text
> phpunit --bootstrap autoload.php tests
OK (4 tests, 4 assertions)
```

**The best place to stop** as long as you want one version for XOOPS 2.7 and 4.0.

## Step 3: A new way to the same table

From here on, the module needs XOOPS 4.0 and PHP 8.4. Say so in `xoops_version.php`, so that XOOPS warns others before they install it:

```php
$modversion['version']   = '2.0.0';
$modversion['min_php']   = '8.4';
$modversion['min_xoops'] = '4.0.0-Alpha1';
```

The table stays as it is, with its old names. Tell the class which column belongs to which property:

```php title="src/Notice.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Noticeboard;

use Xmf\Attribute\Column;
use Xmf\Attribute\Table;

/** A short text that a member leaves on the board. */
#[Table('noticeboard_notices')]
final class Notice
{
    private const DAYS_ON_THE_BOARD = 30;
    private const LONGEST_TEXT      = 500;

    #[Column('notice_id', primaryKey: true, autoIncrement: true)]
    public private(set) int $id = 0;

    #[Column]
    public readonly string $text;

    public function __construct(
        #[Column('uid')]
        public readonly int $authorId,
        string $text,
        #[Column('posted')]
        public readonly int $postedAt,
    ) {
        $text = trim($text);
        if ($text === '' || mb_strlen($text) > self::LONGEST_TEXT) {
            throw new \DomainException('A notice has 1 to 500 characters.');
        }
        $this->text = $text;
    }

    public function mayBeRemovedBy(int $memberId): bool
    {
        return $memberId > 0 && $memberId === $this->authorId;
    }

    /** Whatever is older has left the board. */
    public static function oldestVisible(int $now): int
    {
        return $now - self::DAYS_ON_THE_BOARD * 86400;
    }
}
```

The third rule moved in as well: `mayBeRemovedBy()`. Now the repository of XMF replaces the handler on this page:

```php title="index.php"
<?php

declare(strict_types=1);

use Xmf\Repository\EntityRepository;
use Xmf\Request;
use XoopsModules\Noticeboard\Notice;

require dirname(__DIR__, 2) . '/mainfile.php';
require __DIR__ . '/autoload.php';

$notices = new EntityRepository($xoops->db(), Notice::class);
$visitor = $xoops->user();

if ($visitor->isMember() && $xoops->received(message: _MD_NOTICEBOARD_TRY_AGAIN)) {
    if (Request::getCmd('action', '', 'POST') === 'remove') {
        $notice = $notices->find(Request::getInt('id', 0, 'POST'));
        if ($notice?->mayBeRemovedBy($visitor->id())) {
            $notices->delete($notice);
        }
        $xoops->redirect('index.php', _MD_NOTICEBOARD_REMOVED);
    }

    try {
        $notices->save(new Notice($visitor->id(), Request::getString('text', '', 'POST'), time()));
        $message = _MD_NOTICEBOARD_SAVED;
    } catch (DomainException) {
        $message = _MD_NOTICEBOARD_LENGTH;
    }
    $xoops->redirect('index.php', $message);
}

$page = $xoops->header('noticeboard_index.tpl');

$query = $notices->query()
    ->where('posted', '>=', Notice::oldestVisible(time()))
    ->orderBy('posted', 'DESC');
$rows  = [];
foreach ($notices->findAll($query) as $notice) {
    $rows[] = [
        'id'     => $notice->id,
        'text'   => $notice->text,
        'author' => XoopsUser::getUnameFromId($notice->authorId),
        'mine'   => $notice->mayBeRemovedBy($visitor->id()),
    ];
}
$page->assign(['notices' => $rows, 'isMember' => $visitor->isMember()]);

$xoops->footer();
```

Compare it with the old page. There is no `setVar()`, no `getVar()`, and no rule. The object `$xoops` opens the page, knows the visitor and receives the form, so the page needs no other global variable.

:::caution[One thing changes in the template]
`getVar()` returned a text that was ready for HTML. A property gives you the text as it is. So the template has to do it now, and only once:

```smarty
<{$notice.text|escape|nl2br}>
```
:::

What about the block? It still uses the old handler, and that is fine. Both read the same table. **Move first what changes data**, because that is where rules matter. What only reads can wait.

## Step 4: The last room

When you have time, the block follows:

```php title="blocks/latest.php"
<?php

declare(strict_types=1);

use Xmf\Repository\EntityRepository;
use XoopsModules\Noticeboard\Notice;

require_once dirname(__DIR__) . '/autoload.php';

function b_noticeboard_latest(): array
{
    $notices = new EntityRepository(Xoops::getInstance()->db(), Notice::class);
    $query   = $notices->query()
        ->where('posted', '>=', Notice::oldestVisible(time()))
        ->orderBy('posted', 'DESC')
        ->limit(3);

    return ['notices' => array_column($notices->findAll($query), 'text')];
}
```

Its template needs `<{$text|escape}>` now, for the same reason as before.

Search the module for `getModuleHandler('notice'`. If nothing is left, delete `class/notice.php`. But look at other modules, too: some of them may use your handler, for example for a search or a list of new entries.

:::tip[Others need your old handler?]
Then keep it, and let it use your new repository behind the scenes. `HandlerToRepositoryBridge` of XMF does this, see [Architecture](../../architecture/#existing-modules).
:::

## What you do not need

- **No new table.** The old one with its numbers is fine. [XMF Components](../../implementation/xmf-components/#identifiers) says when other identifiers help.
- **No layers, no commands, no container** for a module of this size. If your module grows, [Service Container](../../implementation/dependency-injection/) shows when they start to help.
- **No rewrite.** Your members should not notice more than this: the block shows notices for 30 days now, like the page.

## The way, in short

- [ ] The module runs on a copy with XOOPS 4.0, and the error log is empty
- [ ] Every form has a token, and nothing is changed by a link
- [ ] `$_GET` and `$_POST` are gone, `Xmf\Request` is there
- [ ] Each rule is in one place, and has a test
- [ ] Pages that change data use the repository
- [ ] Pages and blocks that read follow
- [ ] The old class is gone, or others still need it

One step, one commit, one update on your test site. Then the next.
