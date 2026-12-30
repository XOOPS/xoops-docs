---
title: "Getting Started with Module Development"
description: "Build your first module for XOOPS 4.0 in six small steps"
---

In this guide you build a real module in six small steps. A garden club has a tool shed: members lend their tools to each other, and the owner gets a message when somebody borrows one.

![The finished module: a list of tools with buttons to borrow and to give back](./toolshed.png)

Each step leaves you with a module that works. We ran every version of it on XOOPS 4.0.

| Step | You add | You learn |
|---|---|---|
| [1](#step-1-a-module-that-opens) | An empty page | What XOOPS needs to know about a module |
| [2](#step-2-the-rules-of-the-shed) | The rules | How to write and test rules without a database |
| [3](#step-3-a-place-for-the-tools) | A table | How a class and a table find each other |
| [4](#step-4-the-page) | The list and its buttons | How to handle a form safely |
| [5](#step-5-tell-the-owner) | The message to the owner | How one part of a module tells another that something happened |
| [6](#step-6-an-administration) | An overview for the administrator | How a module gets its place in the administration |

:::note[Developer Preview]
You need XOOPS 4.0, and its Developer Preview is on its way. Step 2 works today, with PHP 8.4 and [Composer](https://getcomposer.org) alone.
:::

## Step 1: A module that opens

Create the folder `modules/toolshed`. A module introduces itself in `xoops_version.php`:

```php title="xoops_version.php"
<?php

$modversion['name']        = _MI_TOOLSHED_NAME;
$modversion['description'] = _MI_TOOLSHED_DESC;
$modversion['version']     = '1.0.0';
$modversion['author']      = 'XOOPS Project';
$modversion['license']     = 'GPL-2.0-or-later';
$modversion['dirname']     = 'toolshed';
$modversion['image']       = 'assets/images/logoModule.png';
$modversion['min_php']     = '8.4';
$modversion['min_xoops']   = '4.0.0-Alpha1';

$modversion['hasMain']   = 1;
$modversion['templates'] = [
    ['file' => 'toolshed_index.tpl', 'description' => ''],
];
```

- `dirname` is the name of the folder.
- `min_php` and `min_xoops` let XOOPS warn an administrator whose site is too old.
- Texts are constants, so that others can translate your module.

The texts are in two files. `modinfo.php` is for the module list, `main.php` for your pages:

```php title="language/english/modinfo.php"
<?php

define('_MI_TOOLSHED_NAME', 'Tool Shed');
define('_MI_TOOLSHED_DESC', 'Members of a garden club lend their tools to each other.');
```

```php title="language/english/main.php"
<?php

define('_MD_TOOLSHED_TITLE', 'Tool Shed');
define('_MD_TOOLSHED_INTRO', 'Our members lend these tools. You can keep a tool for two weeks.');
```

Now the page. It loads XOOPS, names its template, and lets the theme draw the rest:

```php title="index.php"
<?php

declare(strict_types=1);

require dirname(__DIR__, 2) . '/mainfile.php';

$xoops->header('toolshed_index.tpl');
$xoops->footer();
```

`$xoops` is the front desk of XOOPS, and every page has it. Here it opens the page and sends it. Later in this guide, it also tells you who the visitor is, and hands you the form that somebody has sent.

```smarty title="templates/toolshed_index.tpl"
<h2><{$smarty.const._MD_TOOLSHED_TITLE}></h2>
<p><{$smarty.const._MD_TOOLSHED_INTRO}></p>
```

Add a picture of 92 by 52 pixels as `assets/images/logoModule.png`. Then install the module in **System > Modules** and open it from the main menu. You see a title and a sentence.

## Step 2: The rules of the shed

Before we think about tables and pages, we think about the shed. What are its rules?

- A tool can be lent to one member at a time, for two weeks.
- Nobody borrows a tool of their own.
- Only the member who borrowed a tool gives it back.
- Every tool has a name, with up to 100 characters.

These rules go into one class, `Tool`. It knows nothing about XOOPS or a database. Think of it as the notice on the door of the shed: it is valid no matter who reads it.

```php title="src/Tool.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

/** A tool that a member lends to others. */
final class Tool
{
    private const int TWO_WEEKS    = 14 * 86400;
    private const int LONGEST_NAME = 100;

    public private(set) int $id = 0;

    public private(set) string $name;

    public private(set) int $ownerId;

    public private(set) int $borrowerId = 0;

    public private(set) int $dueAt = 0;

    public function __construct(string $name, int $ownerId)
    {
        $name = trim($name);
        if ($name === '' || mb_strlen($name) > self::LONGEST_NAME) {
            throw new LoanRefused(Refusal::BadName);
        }

        $this->name    = $name;
        $this->ownerId = $ownerId;
    }

    public function isFree(): bool
    {
        return $this->borrowerId === 0;
    }

    public function lendTo(int $memberId, int $now): void
    {
        if (!$this->isFree()) {
            throw new LoanRefused(Refusal::Lent);
        }
        if ($memberId === $this->ownerId) {
            throw new LoanRefused(Refusal::Own);
        }

        $this->borrowerId = $memberId;
        $this->dueAt      = $now + self::TWO_WEEKS;
    }

    public function giveBack(int $memberId): void
    {
        if ($memberId !== $this->borrowerId) {
            throw new LoanRefused(Refusal::NotYours);
        }

        $this->borrowerId = 0;
        $this->dueAt      = 0;
    }
}
```

Two things are worth a look:

- `public private(set)` is new in PHP 8.4. Everybody can read the name of the borrower, but only the tool itself can change it. Nobody gets around `lendTo()`.
- There is no `setBorrower()`. The methods have the names of what happens in the shed.

When a rule says no, the page wants to know why. An `enum` lists the reasons, and an exception carries one of them:

```php title="src/Refusal.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

/** Why the shed says no. */
enum Refusal: string
{
    case Lent     = 'LENT';
    case Own      = 'OWN';
    case NotYours = 'NOTYOURS';
    case BadName  = 'BADNAME';
}
```

```php title="src/LoanRefused.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

final class LoanRefused extends \DomainException
{
    public function __construct(public readonly Refusal $reason)
    {
        parent::__construct($reason->name);
    }
}
```

### Test the rules

Because `Tool` needs no website, you can test it in a moment. Tell Composer about your classes:

```json title="composer.json"
{
    "name": "xoopsmodules/toolshed",
    "description": "The module of the XOOPS 4.0 guide Getting Started",
    "type": "xoops-module",
    "license": "GPL-2.0-or-later",
    "require": {
        "php": "^8.4"
    },
    "require-dev": {
        "phpunit/phpunit": "^12.0",
        "xoops/xmf": "^2.0@alpha"
    },
    "autoload": {
        "psr-4": {
            "XoopsModules\\Toolshed\\": "src/"
        }
    }
}
```

```php title="tests/ToolTest.php"
<?php

declare(strict_types=1);

use PHPUnit\Framework\TestCase;
use XoopsModules\Toolshed\LoanRefused;
use XoopsModules\Toolshed\Tool;

final class ToolTest extends TestCase
{
    private const int LAURA  = 2;
    private const int TOMASZ = 3;
    private const int ANA    = 4;

    public function testAMemberKeepsAToolForTwoWeeks(): void
    {
        $tool = new Tool('Hedge trimmer', self::LAURA);
        $tool->lendTo(self::TOMASZ, strtotime('2027-05-01'));

        self::assertFalse($tool->isFree());
        self::assertSame('2027-05-15', date('Y-m-d', $tool->dueAt));
    }

    public function testALentToolIsNotLentAgain(): void
    {
        $tool = new Tool('Hedge trimmer', self::LAURA);
        $tool->lendTo(self::TOMASZ, time());

        $this->expectException(LoanRefused::class);
        $tool->lendTo(self::ANA, time());
    }

    public function testANameThatDoesNotFitIsRefused(): void
    {
        $this->expectException(LoanRefused::class);
        new Tool(str_repeat('x', 101), self::LAURA);
    }

    public function testOnlyTheBorrowerGivesAToolBack(): void
    {
        $tool = new Tool('Hedge trimmer', self::LAURA);
        $tool->lendTo(self::TOMASZ, time());

        $this->expectException(LoanRefused::class);
        $tool->giveBack(self::ANA);
    }
}
```

Run it in the folder of the module:

```bash
composer install
vendor/bin/phpunit tests
```

```text
OK (4 tests, 5 assertions)
```

Change `14` to `7` in `Tool.php` and run it again. The test tells you at once. This is why the rules are in a class of their own. Then change it back to `14`.

:::tip
The folders `vendor` and `tests` are for you. Leave them out when you give your module to others.
:::

## Step 3: A place for the tools

The tools need a table. A few of them are there from the start:

```sql title="sql/mysql.sql"
CREATE TABLE toolshed_tools (
    id          INT UNSIGNED     NOT NULL AUTO_INCREMENT,
    name        VARCHAR(100)     NOT NULL,
    owner_id    INT UNSIGNED     NOT NULL,
    borrower_id INT UNSIGNED     NOT NULL DEFAULT 0,
    due_at      INT UNSIGNED     NOT NULL DEFAULT 0,
    PRIMARY KEY (id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;

INSERT INTO toolshed_tools (name, owner_id) VALUES ('Hedge trimmer', 1);
INSERT INTO toolshed_tools (name, owner_id) VALUES ('Ladder, 10 feet', 1);
INSERT INTO toolshed_tools (name, owner_id) VALUES ('Wheelbarrow', 1);
```

XOOPS puts the table prefix that your site is using in front of the table name. Tell XOOPS about the SQL file and the table name, at the end of `xoops_version.php`:

```php title="xoops_version.php"
$modversion['sqlfile']['mysql'] = 'sql/mysql.sql';
$modversion['tables']           = ['toolshed_tools'];
```

XOOPS creates the table when the module is installed, and removes the tables of this list when it is uninstalled.

How does a row become a `Tool`? With two attributes of XMF. `#[Table]` names the table, and `#[Column]` marks what is stored. `ownerId` finds its column `owner_id` by itself:

```php title="src/Tool.php"
use Xmf\Attribute\Column;
use Xmf\Attribute\Table;

/** A tool that a member lends to others. */
#[Table('toolshed_tools')]
final class Tool
{
    private const int TWO_WEEKS    = 14 * 86400;
    private const int LONGEST_NAME = 100;

    #[Column(primaryKey: true, autoIncrement: true)]
    public private(set) int $id = 0;

    #[Column]
    public private(set) string $name;

    #[Column]
    public private(set) int $ownerId;

    #[Column]
    public private(set) int $borrowerId = 0;

    #[Column]
    public private(set) int $dueAt = 0;
```

The methods stay as they are. Run the tests again: nothing has changed for the rules.

XOOPS does not know your folder `src` yet. This small file tells PHP where your classes are:

```php title="autoload.php"
<?php

declare(strict_types=1);

// XoopsModules\Toolshed\Tool is in src/Tool.php.
spl_autoload_register(static function (string $class): void {
    $prefix = 'XoopsModules\\Toolshed\\';
    $file   = __DIR__ . '/src/' . str_replace('\\', '/', substr($class, strlen($prefix))) . '.php';
    if (str_starts_with($class, $prefix) && is_file($file)) {
        require $file;
    }
});
```

Uninstall the module and install it again, so that XOOPS creates the table.

## Step 4: The page

Now everything comes together. `EntityRepository` of XMF reads and saves tools, so the page has no SQL:

```php title="index.php"
<?php

declare(strict_types=1);

use Xmf\Repository\EntityRepository;
use Xmf\Repository\OptimisticLockException;
use Xmf\Request;
use XoopsModules\Toolshed\LoanRefused;
use XoopsModules\Toolshed\Tool;

require dirname(__DIR__, 2) . '/mainfile.php';
require __DIR__ . '/autoload.php';

$tools   = new EntityRepository($xoops->db(), Tool::class);
$visitor = $xoops->user();

// Somebody pressed a button.
if ($xoops->received(message: _MD_TOOLSHED_TRY_AGAIN)) {
    if (!$visitor->isMember()) {
        $xoops->redirect(XOOPS_URL . '/user.php', _MD_TOOLSHED_SIGN_IN);
    }

    $action = Request::getCmd('action', '', 'POST');
    try {
        $tool = $action === 'offer'
            ? new Tool(Request::getString('name', '', 'POST'), $visitor->id())
            : $tools->find(Request::getInt('id', 0, 'POST'));
        if ($tool === null) {
            $xoops->redirect('index.php', _MD_TOOLSHED_UNKNOWN);
        }
        match ($action) {
            'borrow'   => $tool->lendTo($visitor->id(), time()),
            'giveback' => $tool->giveBack($visitor->id()),
            default    => null,
        };
        $tools->saveIfUnchanged($tool);
        $message = _MD_TOOLSHED_SAVED;
    } catch (LoanRefused $refused) {
        $message = constant('_MD_TOOLSHED_REFUSED_' . $refused->reason->value);
    } catch (OptimisticLockException) {
        $message = _MD_TOOLSHED_CHANGED; // Two members pressed the button in the same second.
    }
    $xoops->redirect('index.php', $message);
}

// Everybody sees the list.
$page = $xoops->header('toolshed_index.tpl');
$page->assign([
    'tools' => $tools->findAll($tools->query()->orderBy('name')->limit(200)),
    'me'    => $visitor->id(),
]);
$xoops->footer();
```

The first half handles a button, the second half shows the list. Look at how a button is handled:

1. **Does the form come from this site?** `$xoops->received()` is `false` when nobody has pressed a button. When somebody has, it compares the hidden token of the form. If the token is wrong or too old, the visitor goes back to the list and reads your message. Without this check, another website could press the button in the name of your member.
2. **Is it a member?** `$xoops->user()` is the visitor. Guests are sent to the sign-in page.
3. **Do the rules agree?** The page does not check them. It asks the tool, and the tool says no with a reason.
4. **Was somebody faster?** `saveIfUnchanged()` saves only when the tool is still as it was when we read it. So two members never get the same tool.
5. **Go back to the list** with `$xoops->redirect()`. So nobody borrows a second time by reloading the page.

The page gives the tools to the template as they are, and `me` is the number of the visitor. The template asks each tool which button it needs. Add these two questions to `Tool.php`, after `isFree()`:

```php title="src/Tool.php"
    /** For the button: guests have the number 0. */
    public function canGoTo(int $memberId): bool
    {
        return $memberId > 0 && $this->isFree() && $memberId !== $this->ownerId;
    }

    public function isWith(int $memberId): bool
    {
        return $memberId > 0 && $memberId === $this->borrowerId;
    }
```

They only choose the button. The rules are still in `lendTo()` and `giveBack()`, because anybody can send a form without a button.

:::note[You know XOOPS 2.7?]
`header.php`, `footer.php`, `$xoopsUser`, `$xoopsSecurity` and `redirect_header()` still work. Use them in a page that must run on XOOPS 2.7, too.
:::

```smarty title="templates/toolshed_index.tpl"
<h2><{$smarty.const._MD_TOOLSHED_TITLE}></h2>
<p><{$smarty.const._MD_TOOLSHED_INTRO}></p>

<table class="table">
    <thead>
    <tr>
        <th><{$smarty.const._MD_TOOLSHED_TOOL}></th>
        <th><{$smarty.const._MD_TOOLSHED_OWNER}></th>
        <th><{$smarty.const._MD_TOOLSHED_STATE}></th>
        <th></th>
    </tr>
    </thead>
    <tbody>
    <{foreach $tools as $tool}>
        <tr>
            <td><{$tool->name|escape}></td>
            <td><{$tool->ownerId|member}></td>
            <td>
                <{if $tool->isFree()}>
                    <{$smarty.const._MD_TOOLSHED_FREE}>
                <{else}>
                    <{$smarty.const._MD_TOOLSHED_LENT|sprintf:($tool->borrowerId|member):($tool->dueAt|day)}>
                <{/if}>
            </td>
            <td>
                <{if $tool->canGoTo($me) || $tool->isWith($me)}>
                    <form method="post" action="index.php">
                        <{securityToken}>
                        <input type="hidden" name="id" value="<{$tool->id}>">
                        <{if $tool->canGoTo($me)}>
                            <button class="btn btn-primary btn-sm" name="action" value="borrow"><{$smarty.const._MD_TOOLSHED_BORROW}></button>
                        <{else}>
                            <button class="btn btn-secondary btn-sm" name="action" value="giveback"><{$smarty.const._MD_TOOLSHED_GIVEBACK}></button>
                        <{/if}>
                    </form>
                <{/if}>
            </td>
        </tr>
    <{/foreach}>
    </tbody>
</table>

<{if $me}>
    <form method="post" action="index.php">
        <{securityToken}>
        <label class="form-label" for="toolshed-name"><{$smarty.const._MD_TOOLSHED_OFFER_NAME}></label>
        <div class="input-group">
            <input class="form-control" id="toolshed-name" name="name" maxlength="100" required>
            <button class="btn btn-primary" name="action" value="offer"><{$smarty.const._MD_TOOLSHED_OFFER}></button>
        </div>
    </form>
<{/if}>
```

- `|escape` is important wherever a text comes from a member. Without it, somebody could offer a tool with a name that contains a script.
- `|member` turns the number of a member into the name, and `|day` turns a time into a date the way your site writes it. Both are ready for the page, without `|escape`.
- `<{securityToken}>` writes the hidden token that the page checks.
- The classes of Bootstrap, such as `table` and `btn`, get their look from the theme.

And the texts:

```php title="language/english/main.php"
<?php

define('_MD_TOOLSHED_TITLE', 'Tool Shed');
define('_MD_TOOLSHED_INTRO', 'Our members lend these tools. You can keep a tool for two weeks.');
define('_MD_TOOLSHED_TOOL', 'Tool');
define('_MD_TOOLSHED_OWNER', 'Belongs to');
define('_MD_TOOLSHED_STATE', 'State');
define('_MD_TOOLSHED_FREE', 'In the shed');
define('_MD_TOOLSHED_LENT', 'With %s until %s');
define('_MD_TOOLSHED_BORROW', 'Borrow');
define('_MD_TOOLSHED_GIVEBACK', 'Give back');
define('_MD_TOOLSHED_OFFER', 'Offer a tool');
define('_MD_TOOLSHED_OFFER_NAME', 'What do you want to lend?');
define('_MD_TOOLSHED_SAVED', 'Done. Thank you!');
define('_MD_TOOLSHED_SIGN_IN', 'Please sign in first.');
define('_MD_TOOLSHED_TRY_AGAIN', 'This page was open for too long. Please try again.');
define('_MD_TOOLSHED_UNKNOWN', 'This tool is no longer here.');
define('_MD_TOOLSHED_CHANGED', 'Somebody else was faster. Please look at the list again.');

// Why a loan is refused: one text for each case of the enum Refusal.
define('_MD_TOOLSHED_REFUSED_LENT', 'Somebody else was faster. This tool is lent.');
define('_MD_TOOLSHED_REFUSED_OWN', 'This tool is yours already.');
define('_MD_TOOLSHED_REFUSED_NOTYOURS', 'You did not borrow this tool.');
define('_MD_TOOLSHED_REFUSED_BADNAME', 'Please give the tool a name with up to 100 characters.');
```

Copy the files and open the page. Then update the module in **System > Modules**, so that XOOPS knows the new template. Sign in as another member and borrow the ladder.

## Step 5: Tell the owner

The owner should know where the tool is. We could send the message in `index.php`, right after saving. But soon there will be a second page, or an app, and one of them will forget it.

So the tool itself says what has happened. First, what is there to say?

```php title="src/ToolBorrowed.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

/** Something that has happened: a member took a tool home. */
final readonly class ToolBorrowed
{
    public function __construct(
        public string $toolName,
        public int $ownerId,
        public int $borrowerId,
        public int $dueAt,
    ) {
    }
}
```

`Tool` learns to remember events, with an interface and a trait of XMF:

```php title="src/Tool.php"
use Xmf\Object\DomainEventAwareInterface;
use Xmf\Object\DomainEventTrait;

final class Tool implements DomainEventAwareInterface
{
    use DomainEventTrait;
```

At the end of `lendTo()`, it notes the event:

```php title="src/Tool.php"
        $this->borrowerId = $memberId;
        $this->dueAt      = $now + self::TWO_WEEKS;
        $this->recordEvent(new ToolBorrowed($this->name, $this->ownerId, $memberId, $this->dueAt));
```

Nothing is sent yet. The tool has only written a note. Another class knows what to do with it:

```php title="src/TellTheOwner.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

/** Sends a private message to the owner of a borrowed tool. */
final readonly class TellTheOwner
{
    public function __invoke(ToolBorrowed $event): void
    {
        $borrower = \XoopsUser::getUnameFromId($event->borrowerId);
        $messages = xoops_getHandler('privmessage');
        $message  = $messages->create();
        $message->setVar('from_userid', $event->borrowerId);
        $message->setVar('to_userid', $event->ownerId);
        $message->setVar('msg_time', time());
        $message->setVar('subject', sprintf(_MD_TOOLSHED_MESSAGE_SUBJECT, $event->toolName));
        $message->setVar('msg_text', sprintf(_MD_TOOLSHED_MESSAGE_TEXT, $borrower, $event->toolName, formatTimestamp($event->dueAt, 's')));
        $messages->insert($message);
    }
}
```

Its two texts go into `main.php`:

```php title="language/english/main.php"
define('_MD_TOOLSHED_MESSAGE_SUBJECT', 'Your tool is on its way: %s');
define('_MD_TOOLSHED_MESSAGE_TEXT', '%s has borrowed your tool "%s" and will bring it back by %s.');
```

In `index.php`, connect the event and the class, and give the repository an `EventBus`. After it has saved the tool, it sends the notes:

```php title="index.php"
use Xmf\Event\EventBus;
use Xmf\Event\ListenerProvider;
use XoopsModules\Toolshed\TellTheOwner;
use XoopsModules\Toolshed\ToolBorrowed;

$listeners = new ListenerProvider();
$listeners->addListener(ToolBorrowed::class, new TellTheOwner());

$tools = new EntityRepository($xoops->db(), Tool::class, new EventBus($listeners));
```

Borrow a tool again. Its owner now has a private message.

Do you want statistics, too? Write a second class and add one more line with `addListener()`. `Tool` stays as it is.

You can also test that the tool leaves its note. Add the first line to the top of the test, and the second to its first method, after the date:

```php title="tests/ToolTest.php"
use XoopsModules\Toolshed\ToolBorrowed;

        self::assertInstanceOf(ToolBorrowed::class, $tool->releaseEvents()[0]);
```

## Step 6: An administration

The club wants to know how the shed is doing: how many tools are there, and which ones should be back by now? This belongs into the administration, where every module has at least three pages:

- **Overview**, the first page
- **About**, with the version, the author and the license
- **Help**, a manual for the people who use the module

![The overview of the Tool Shed in the administration, with three numbers and a tool that should be back](./toolshed-administration.png)

Tell XOOPS about them in `xoops_version.php`:

```php title="xoops_version.php"
$modversion['module_website_url']  = 'https://xoops.org';
$modversion['module_website_name'] = 'XOOPS';

$modversion['hasAdmin']   = 1;
$modversion['adminindex'] = 'admin/index.php';
$modversion['adminmenu']  = 'admin/menu.php';
$modversion['help']       = 'page=help';
```

The menu lists the pages. XOOPS makes the tabs from it, and adds Help by itself:

```php title="admin/menu.php"
<?php

use Xmf\Module\Admin;

$adminmenu = [
    ['title' => _MI_TOOLSHED_ADMIN_HOME, 'link' => 'admin/index.php', 'icon' => Admin::menuIconPath('home.png')],
    ['title' => _MI_TOOLSHED_ADMIN_ABOUT, 'link' => 'admin/about.php', 'icon' => Admin::menuIconPath('about.png')],
];
```

Now the overview. You bring the numbers, and XOOPS draws the page:

```php title="admin/index.php"
<?php

declare(strict_types=1);

use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\Tool;

require dirname(__DIR__, 3) . '/include/cp_header.php';
require dirname(__DIR__) . '/autoload.php';

$tools = new EntityRepository($xoops->db(), Tool::class);
$all   = $tools->count();
$lent  = $tools->count($tools->query()->where('borrower_id', '>', 0));
$late  = $tools->count($tools->query()->where('borrower_id', '>', 0)->where('due_at', '<', time()));

$xoops->header();
$xoops->admin()->home(
    numbers: [
        _AM_TOOLSHED_TOOLS => $all,
        _AM_TOOLSHED_FREE  => $all - $lent,
        _AM_TOOLSHED_LENT  => $lent,
    ],
    attention: $late === 0 ? [] : [
        ['label' => _AM_TOOLSHED_LATE, 'url' => '../index.php', 'count' => $late],
    ],
);
$xoops->footer();
```

- `cp_header.php` takes the place of `mainfile.php` in the administration. It lets in only people who may administer this module.
- `numbers` are the boxes with a number.
- `attention` is for work that waits for somebody. Leave the list empty when there is none, and the box says so.

About needs even less. XOOPS knows the answers from `xoops_version.php`:

```php title="admin/about.php"
<?php

declare(strict_types=1);

require dirname(__DIR__, 3) . '/include/cp_header.php';

$xoops->header();
$xoops->admin()->about();
$xoops->footer();
```

One more small file brings the styles and the search of the administration:

```php title="admin/workspace-tools.php"
<?php

declare(strict_types=1);

// Styles, scripts and search of the administration
require dirname(__DIR__, 3) . '/include/cp_header.php';

$xoops->admin()->endpoint();
```

The texts of the overview are in a new file, and the names of the tabs go into `modinfo.php`:

```php title="language/english/admin.php"
<?php

define('_AM_TOOLSHED_TOOLS', 'Tools');
define('_AM_TOOLSHED_FREE', 'In the shed');
define('_AM_TOOLSHED_LENT', 'Lent');
define('_AM_TOOLSHED_LATE', 'Tools that should be back by now ({count})');
```

```php title="language/english/modinfo.php"
define('_MI_TOOLSHED_ADMIN_HOME', 'Overview');
define('_MI_TOOLSHED_ADMIN_ABOUT', 'About');
```

### The help page

The last page is plain HTML. Write it for people who have never seen your module, and use these four parts:

```smarty title="language/english/help/help.tpl"
<h2 id="overview">Overview</h2>
<p>The members of your site lend their tools to each other. Every member can offer a tool and borrow the tools of others for two weeks. The owner gets a private message when somebody borrows a tool.</p>

<h2 id="installation">Installation</h2>
<p>The module needs XOOPS 4.0 and PHP 8.4.</p>
<ol>
    <li>Copy the folder <code>toolshed</code> into the folder <code>modules</code> of your site.</li>
    <li>Open <strong>System &gt; Modules</strong> and install Tool Shed.</li>
    <li>In <strong>System &gt; Groups</strong>, choose which groups may see the module.</li>
</ol>

<h2 id="usage">Usage</h2>
<h3>For administrators</h3>
<p>The overview shows how many tools there are, how many are lent, and which ones should be back by now.</p>
<h3>For members</h3>
<ul>
    <li><strong>Offer a tool:</strong> write its name into the field below the list.</li>
    <li><strong>Borrow:</strong> press the button beside a tool that is in the shed.</li>
    <li><strong>Give back:</strong> press the button beside the tool that you have borrowed.</li>
</ul>
<p>Guests see the list, but no buttons.</p>

<h2 id="troubleshooting">Troubleshooting</h2>
<h3>A member cannot borrow a tool</h3>
<p>The button is missing when the tool is lent already, when it belongs to the member, or when the visitor has not signed in. Sign in, or wait until the tool is back.</p>
<h3>A tool is not back in time</h3>
<p>The module does not remind the borrower. The list shows who has the tool, so write a private message to this member.</p>
```

Update the module in **System > Modules**. The Tool Shed is now in the list of modules at the side of the administration. Lend a tool, and watch the numbers change.

:::tip[When your module grows]
These tabs have the same names and the same order in all modules: Overview, Categories, Items, Permissions, Blocks, About, Help. Add the ones you need to `admin/menu.php`. Instead of "Items", use the word for your things, such as "Tools".
:::

## What you have built

| Part | Knows | Does not know |
|---|---|---|
| `Tool` | the rules | XOOPS, tables, pages |
| `EntityRepository` | how to store a tool | the rules |
| `TellTheOwner` | how to send a message | who borrowed it, and on which page |
| `index.php` | who is signed in, and which button was pressed | the rules, SQL |
| `admin/index.php` | what the administrator wants to see | how the administration looks |

That is the idea behind the [architecture of XOOPS 4.0](../../architecture/), in one small module.

## Where to go next

- **Members who leave** can no longer give a tool back. [Events](../../implementation/event-system/) shows how the shed notices it.
- **Broken tools.** Add a page "Tools" to the administration, where the club can remove them.
- **A block** with the tools that are free today.
- **More than 200 tools?** The page shows the first 200. Add links to the next pages, with `offset()` of the query. Sort by `id` as well, after the name, so that two tools with the same name keep their places.
- **More than one page with tools?** Move the lines that make `$tools` into one place. [Service Container](../../implementation/dependency-injection/) shows how.
- **A phone app or a button without a new page?** [Web API](../../implementation/rest-api/) opens a second counter for programs, with the same rules.
- **Money**, such as a deposit for the ladder: see `Money` in [XBO](https://github.com/XOOPS/xbo).
