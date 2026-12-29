---
title: "Commands and Queries (CQRS)"
description: "Why changing and showing need different code, and when a command bus is worth it"
---

In a restaurant, the menu and the kitchen are two different things. The menu is made for reading: short, sorted, with pictures. The kitchen is made for cooking: rules, order, clean hands. Nobody would hand the guests a kitchen manual to choose their dinner from.

In a module, it is the same. **Changing** something needs rules. **Showing** something needs speed, and the right columns. CQRS is the long name for this short idea: *Command Query Responsibility Segregation*, or "do not use the same code for both".

You can use as much of it as you need:

| | You do | Good for |
|---|---|---|
| [1](#1-a-list-that-only-reads) | Give a list its own query | Any module with a long list |
| [2](#2-a-change-with-a-name) | Give a change its own class | The same change from a page, the web API and a cron job |
| [3](#3-a-bus-for-all-changes) | Send all changes through a bus | A module with many changes that all need the same care |

Most modules never need more than the first row. The examples are from the Tool Shed of the [Getting Started](../../module-guide/getting-started/) guide.

## 1. A list that only reads

The start page of the Tool Shed loads each tool as a `Tool`, with all its rules, and then asks for the name of its owner and of its borrower. An overview without buttons does not need the rules. For ten tools, this is fine. For a thousand, let the database do the work:

```php title="src/ToolList.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

/** The tools with the names of the members, in one query. It cannot change anything. */
final readonly class ToolList
{
    public function __construct(private \XoopsDatabase $db)
    {
    }

    /** @return list<array{name: string, owner: ?string, borrower: ?string}> */
    public function page(int $start, int $limit = 50): array
    {
        $result = $this->db->query(sprintf(
            'SELECT t.name, o.uname AS owner, b.uname AS borrower FROM %1$s t'
            . ' LEFT JOIN %2$s o ON o.uid = t.owner_id'
            . ' LEFT JOIN %2$s b ON b.uid = t.borrower_id'
            . ' ORDER BY t.name, t.id',
            $this->db->prefix('toolshed_tools'),
            $this->db->prefix('users'),
        ), $limit, $start);
        if (!$this->db->isResultSet($result)) {
            throw new \RuntimeException($this->db->error());
        }

        $rows = [];
        while ($row = $this->db->fetchArray($result)) {
            $rows[] = $row;
        }

        return $rows;
    }
}
```

To try it, print it as plain text:

```php
use XoopsModules\Toolshed\ToolList;

foreach (new ToolList($xoops->db())->page(start: 0) as $tool) {
    echo $tool['name'], ', from ', $tool['owner'], $tool['borrower'] === null ? '' : ', lent to ' . $tool['borrower'], "\n";
}
```

```text
Hedge trimmer, from admin
Ladder, 10 feet, from admin
Wheelbarrow, from admin
```

This is a list for looking, such as an overview for the administrator. The start page also has buttons, and those need to ask the rules in `Tool`, so it keeps its own list.

The class returns plain rows for the template, which escapes them as usual: `<{$tool.name|escape}>`. There is no `Tool` in it, and that is the point: nobody can lend a tool by accident here. The rules stay in `Tool`, where something changes.

## 2. A change with a name

A member borrows a tool on the page. A phone app does it through the web API. Perhaps a cron job will do it one day. All of them need the same three steps: find the tool, lend it, save it.

Give the wish a name, and write down what it needs:

```php title="src/BorrowTool.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

/** A member wants to take a tool home. */
final readonly class BorrowTool
{
    public function __construct(
        public int $toolId,
        public int $memberId,
    ) {
    }
}
```

Such a class is called a **command**. It is like the slip that a waiter brings to the kitchen: what, and for whom. A second class, the **handler**, does the work:

```php title="src/BorrowToolHandler.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

use Xmf\Repository\EntityRepository;

final readonly class BorrowToolHandler
{
    /** @param EntityRepository<Tool> $tools */
    public function __construct(private EntityRepository $tools)
    {
    }

    public function __invoke(BorrowTool $command): Tool
    {
        $tool = $this->tools->find($command->toolId) ?? throw new \OutOfBoundsException('This tool does not exist.');
        $tool->lendTo($command->memberId, time());
        $this->tools->saveIfUnchanged($tool);

        return $tool;
    }
}
```

The handler has no rule of its own. Whether a tool can be lent is still up to `Tool`.

Two things stay with whoever sends the command, the page or the web API:

- **Who is it?** `memberId` is always the member who is signed in. Never take it from the form or from the request.
- **What if it does not work?** The shed can say no (`LoanRefused`), somebody can be faster (`OptimisticLockException`), or the tool is gone. A page shows a message, an API sends a status.

You can stop here and call the handler yourself. For one or two changes, this is all you need:

```php
$borrow = new BorrowToolHandler($tools);
$borrow(new BorrowTool(toolId: 1, memberId: 3));
```

## 3. A bus for all changes

Now your module has fifteen changes. Each one should run in a transaction, and each one should leave a line in a log. You could write this fifteen times. Or you send every command through one door:

```php
use Xmf\CommandBus\MapHandlerResolver;
use Xmf\CommandBus\Middleware\LoggingMiddleware;
use Xmf\CommandBus\Middleware\TransactionMiddleware;
use Xmf\CommandBus\SimpleCommandBus;
use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\BorrowTool;
use XoopsModules\Toolshed\BorrowToolHandler;
use XoopsModules\Toolshed\Tool;

$tools = new EntityRepository($xoops->db(), Tool::class);

$bus = new SimpleCommandBus(
    new MapHandlerResolver([BorrowTool::class => new BorrowToolHandler($tools)]),
    new LoggingMiddleware(static function (string $line): void {
        echo $line, "\n";
    }),
    new TransactionMiddleware($xoops->db()),
);

$tool = $bus->dispatch(new BorrowTool(toolId: 1, memberId: 3));
echo $tool->name, ' is lent.';
```

```text
[CommandBus] Dispatching: XoopsModules\Toolshed\BorrowTool
[CommandBus] Completed: XoopsModules\Toolshed\BorrowTool (32.60ms)
Hedge trimmer is lent.
```

The example prints its log so that you can see it. In your module, leave the function away: then the lines go to the error log of PHP, and not into the answer of your web API. And give the repository the `EventBus` from [step 5](../../module-guide/getting-started/), so that the owner still gets a message.

The bus finds the handler by the class of the command. The parts between the door and the handler are middleware, as in the [Middleware](../middleware/) guide, only for commands instead of requests. XMF has three of them:

| Middleware | What it does |
|---|---|
| `LoggingMiddleware` | Reports each command, how long it took, and whether it failed |
| `TransactionMiddleware` | Everything is saved, or nothing |
| `ValidationMiddleware` | Calls `validate()` of the command, if it has one, and stops when the result says no |

The first one in the list is the outermost. Here the log also sees a transaction that failed.

When the shed says no, the exception comes out of the bus as if you had called the handler yourself. [Saying No](../domain-exceptions/) shows what to do with it.

## What XOOPS does not have, and why

- **No bus for queries.** A list is a method that you call. A bus would only hide which one.
- **No second database for reading.** Some very large websites copy their data into another one for reading. Then the copy is always a little late, and somebody has to keep it going. For a XOOPS site, a good index is the better tool.

## Do you need it?

- One page, two buttons: no. Keep the code in the page.
- A long list with names from other tables: a class that only reads.
- The same change from two places: a command and a handler.
- Many changes that all need the same care: a bus.
