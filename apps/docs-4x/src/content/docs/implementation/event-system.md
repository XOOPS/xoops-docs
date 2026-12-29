---
title: "Events"
description: "How the parts of XOOPS 4.0 tell each other that something has happened"
---

An event says: "This has happened." Whoever is interested reacts to it, and the one who says it does not need to know who listens.

Think of the notice board in a club house. Laura writes "The ladder is with me until May 15." The owner of the ladder reads it, and so does the member who counts how often people help. Laura does not have to call either of them.

All examples here belong to the Tool Shed from [Getting Started](../../module-guide/getting-started/). We ran them on XOOPS 4.0.

## Which kind of event?

| You want to | Use |
|---|---|
| React to something in the core, such as a deleted account | [A preload](#react-to-the-core) |
| Connect the parts of your own module | [Events of XMF](#events-inside-your-module) |
| Let other modules react to yours | [A bridge between both](#let-other-modules-listen) |
| Tell another website, and be sure that it arrives | [The outbox](#when-a-message-must-arrive) |

## React to the core

What happens to a borrowed ladder when its borrower leaves the club and the account is deleted? Nobody else can give it back. So the shed has to listen to the core.

This works as in XOOPS 2.7, with a preload. Put a class into the folder `preloads` of your module:

```php title="preloads/core.php"
<?php

declare(strict_types=1);

use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\Tool;

require_once dirname(__DIR__) . '/autoload.php';

/** XOOPS calls these methods when something happens in the core. */
final class ToolshedCorePreload extends XoopsPreloadItem
{
    /** An account was deleted: borrowed tools come back, and the member's own tools leave the shed. */
    public static function eventCoreBehaviorUserDelete(XoopsUser $user): void
    {
        $memberId = (int) $user->getVar('uid');
        $tools    = new EntityRepository(Xoops::getInstance()->db(), Tool::class);

        foreach ($tools->findAll($tools->query()->where('borrower_id', '=', $memberId)) as $tool) {
            $tool->giveBack($memberId);
            $tools->save($tool);
        }
        foreach ($tools->findAll($tools->query()->where('owner_id', '=', $memberId)) as $tool) {
            $tools->delete($tool);
        }
    }
}
```

The names tell XOOPS what to do:

- The class is the name of the module, the name of the file and `Preload`: `ToolshedCorePreload`.
- The method is `event` and the name of the event without its dots. `core.behavior.user.delete` becomes `eventCoreBehaviorUserDelete`.

XOOPS loads the preloads of all active modules on every page. Keep them short, and do the work only when the event comes.

:::tip
`$user` still has the values of the deleted account. `giveBack()` is the same method that the button on the page uses, so the rules of the shed are in one place.

The member's own tools leave the shed, even one that is lent at the moment. Your club may want something else, such as a message to the borrower first.
:::

### Useful events of the core

| Event | When | You get |
|---|---|---|
| `core.behavior.user.login` | A member has signed in | `XoopsUser` |
| `core.behavior.user.activate` | An account was activated | `XoopsUser` |
| `core.behavior.user.delete` | An account was deleted | `XoopsUser` |
| `core.behavior.user.logout` | A member has signed out | nothing |
| `core.include.common.end` | XOOPS is ready, before the page starts | nothing |
| `core.header.addmeta` | The theme is ready for styles and scripts | nothing |
| `core.footer.start` | The page is finished, before the theme draws it | nothing |

Search the core for `triggerEvent` to find the others.

## Events inside your module

For the parts of your own module, use the events of XMF. They have four parts, and Getting Started shows each of them:

1. **The event** is a small class with what has happened. Its name is in the past: `ToolBorrowed`, not `BorrowTool`.
2. **The one who tells it.** `Tool` notes the event with `recordEvent()`.
3. **The listener** is a class with one job: `TellTheOwner`.
4. **The connection** between them:

```php title="index.php"
$listeners = new ListenerProvider();
$listeners->addListener(ToolBorrowed::class, new TellTheOwner());

$tools = new EntityRepository($xoops->db(), Tool::class, new EventBus($listeners));
```

`EntityRepository` saves the tool first and sends its events after that.

### Two listeners, one order

You can add as many listeners as you like. A third value says who comes first: the higher number. Without it, a listener has 50.

```php
$listeners->addListener(ToolBorrowed::class, new TellTheOwner());
$listeners->addListener(ToolBorrowed::class, new WriteToTheLog(), 90); // comes first
```

If you need this often, look again. Listeners should not depend on each other.

### Send an event yourself

Not every event belongs to something that you save. `dispatch()` sends one at once:

```php
$bus = new EventBus($listeners);
$bus->dispatch(new ToolBorrowed('Ladder, 10 feet', $ownerId, $memberId, $dueAt));
```

`EventBus` and `ListenerProvider` follow the standard PSR-14, so listeners from other PHP packages work with them, too.

### When a listener fails

The tool is saved before the listeners run. If one of them throws an exception, the loan stays, but the listeners after it do not run and the member sees an error. So catch in the listener what may go wrong there, and write it to the log.

## Let other modules listen

A second module, `volunteers`, wants to give a point to everybody who lends a tool. The shed should not know that this module exists.

The preloads of the core are the place where modules meet. This listener passes the event on:

```php title="src/TellOtherModules.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

/** Lets other modules know about a borrowed tool. */
final readonly class TellOtherModules
{
    public function __invoke(ToolBorrowed $event): void
    {
        \XoopsPreload::getInstance()->triggerEvent('toolshed.tool.borrowed', $event);
    }
}
```

Add it in `index.php`, next to the first one:

```php title="index.php"
use XoopsModules\Toolshed\TellOtherModules;

$listeners->addListener(ToolBorrowed::class, new TellOtherModules());
```

Now any active module can listen, with a preload of its own. The file is called `toolshed.php` here, so the class is `VolunteersToolshedPreload`:

```php title="modules/volunteers/preloads/toolshed.php"
<?php

declare(strict_types=1);

use XoopsModules\Toolshed\ToolBorrowed;

/** Counts a point for everybody who lends a tool. */
final class VolunteersToolshedPreload extends XoopsPreloadItem
{
    public static function eventToolshedToolBorrowed(ToolBorrowed $event): void
    {
        $db = Xoops::getInstance()->db();
        $db->exec(sprintf(
            'INSERT INTO %s (member_id, points) VALUES (%u, 1) ON DUPLICATE KEY UPDATE points = points + 1',
            $db->prefix('volunteers_points'),
            $event->ownerId,
        ));
    }
}
```

When the module `volunteers` is not installed, nothing happens, and the shed works as before.

:::note
Other people now depend on your event. Treat it like a public part of your module: a new value with a default is fine, renaming or removing one breaks their modules.
:::

The points are in a table of `volunteers`. The primary key makes sure that every member has one row:

```sql title="modules/volunteers/sql/mysql.sql"
CREATE TABLE volunteers_points (
    member_id INT UNSIGNED NOT NULL,
    points    INT UNSIGNED NOT NULL,
    PRIMARY KEY (member_id)
) ENGINE = InnoDB;
```

## When a message must arrive

These events live only as long as the page. If the server stops right after saving, the listeners never run. For a private message, that is no disaster.

It is one when another system waits for the message, such as a shop that has to send a parcel. Then save the message in the same transaction as the change. A job that runs again and again sends what is still waiting, and tries once more when it fails. The receiver has to expect that a message comes twice. This is called an outbox, and [this diagram](../../architecture/diagrams/#a-web-api-with-an-outbox) shows how Conduit does it with XCF and XMF.

## Test it

An event needs no website. A listener that only takes notes is enough. This test goes into `ToolTest` from Getting Started:

```php title="tests/ToolTest.php"
use Xmf\Event\EventBus;
use Xmf\Event\ListenerProvider;
use XoopsModules\Toolshed\ToolBorrowed;

// a new method of the class ToolTest:
    public function testListenersHearAboutABorrowedTool(): void
    {
        $seen      = [];
        $listeners = new ListenerProvider();
        $listeners->addListener(ToolBorrowed::class, function (ToolBorrowed $event) use (&$seen): void {
            $seen[] = $event->toolName;
        });

        $tool = new Tool('Hedge trimmer', self::LAURA);
        $tool->lendTo(self::TOMASZ, time());
        foreach ($tool->releaseEvents() as $event) {
            (new EventBus($listeners))->dispatch($event);
        }

        self::assertSame(['Hedge trimmer'], $seen);
    }
```
