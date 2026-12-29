---
title: "Service Container"
description: "One place that knows how the parts of your module fit together"
---

A module has parts that need each other. The page needs the repository, the repository needs the database and the events, and the events need somebody who writes the message to the owner. Who puts all this together?

In a restaurant, the waiter does not walk through the kitchen to collect a plate, a steak and the sauce. He orders "number 12". The kitchen knows what belongs to it. A service container is this kitchen: you order by name, and it knows the recipe.

The examples continue the Tool Shed from [Getting Started](../../module-guide/getting-started/). We ran them on XOOPS 4.0 with XCF 1.0.0 Alpha 1 and XMF 2.0.0 Alpha 3.

## The problem

The Tool Shed has two entrances, `index.php` for people and `api.php` for programs. Both begin with the same lines:

```php
use Xmf\Event\EventBus;
use Xmf\Event\ListenerProvider;
use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\TellTheOwner;
use XoopsModules\Toolshed\Tool;
use XoopsModules\Toolshed\ToolBorrowed;

$listeners = new ListenerProvider();
$listeners->addListener(ToolBorrowed::class, new TellTheOwner());

$tools = new EntityRepository($xoops->db(), Tool::class, new EventBus($listeners));
```

Add a second listener to one of them and forget the other, and half of your members get no message. Nothing warns you.

## First answer: one method

For a small module you need no container at all. One class with the recipe is enough:

```php title="src/Shed.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

use Xmf\Event\EventBus;
use Xmf\Event\ListenerProvider;
use Xmf\Repository\EntityRepository;

/** Puts the parts of the module together. */
final class Shed
{
    public static function tools(\XoopsDatabase $db): EntityRepository
    {
        $listeners = new ListenerProvider();
        $listeners->addListener(ToolBorrowed::class, new TellTheOwner());

        return new EntityRepository($db, Tool::class, new EventBus($listeners));
    }
}
```

Both entrances now need one line:

```php
use XoopsModules\Toolshed\Shed;

$tools = Shed::tools($xoops->db());

echo $tools->count(), " tools in the shed\n";
```

```text
3 tools in the shed
```

Stay with this as long as it feels simple. Many modules never need more.

## Second answer: a container

Your module grows. There are reservations, a report, a nightly reminder. Several parts share the same events, and some are expensive to build but rarely used. Now a container helps. XOOPS 4.0 has one in XCF, the [Core Foundation](../../architecture/):

```php title="services.php"
<?php

declare(strict_types=1);

use Xmf\Event\EventBus;
use Xmf\Event\ListenerProvider;
use Xmf\Repository\EntityRepository;
use Xoops\Core\Container\Container;
use XoopsModules\Toolshed\TellTheOwner;
use XoopsModules\Toolshed\Tool;
use XoopsModules\Toolshed\ToolBorrowed;

require_once __DIR__ . '/autoload.php';

$services = Container::create();

// This one exists already.
$services->set('database', Xoops::getInstance()->db());

// These are recipes. Nothing is built before somebody asks for it.
$services->factory('events', static function (): EventBus {
    $listeners = new ListenerProvider();
    $listeners->addListener(ToolBorrowed::class, new TellTheOwner());

    return new EventBus($listeners);
});
$services->factory('tools', static fn(Container $services): EntityRepository => new EntityRepository(
    $services->get('database'),
    Tool::class,
    $services->get('events'),
));

return $services;
```

Read the recipe for `tools` aloud: "tools need the database, the class Tool, and the events." That is the whole idea. Every page orders by name:

```php
$services = require XOOPS_ROOT_PATH . '/modules/toolshed/services.php';

$tools = $services->get('tools');

echo $tools->count(), " tools in the shed\n";
echo $services->get('tools') === $tools ? 'The same repository again' : 'Another repository', "\n";
```

```text
3 tools in the shed
The same repository again
```

## How long does a service live?

Usually you want one of each kind, so the container builds it once and keeps it. You can also choose something else:

| Lifetime | The container builds it | Good for |
|---|---|---|
| `Singleton`, the default | Once | Repositories, events, settings |
| `Request` | Once for each request scope | What belongs to one visitor |
| `Prototype` | Every time | Something that is used up, such as a form |

```php
use Xoops\Core\Container\Container;
use Xoops\Core\Container\ServiceLifetime;

$number   = 0;
$services = Container::create();
$services->factory('basket', static function () use (&$number): string {
    return 'basket ' . ++$number;
}, ServiceLifetime::Request);

$laura  = $services->createRequestScope();
$tomasz = $services->createRequestScope();

echo $laura->get('basket'), ', ', $laura->get('basket'), "\n";
echo $tomasz->get('basket'), "\n";
```

```text
basket 1, basket 1
basket 2
```

An ordinary XOOPS page answers one visitor and ends, so `Singleton` is all you need there. The difference matters for a program that keeps running, such as a worker that handles one job after the other.

## When something is missing

A wrong name or two recipes that need each other stop with a clear message:

```php
use Psr\Container\ContainerExceptionInterface;
use Xoops\Core\Container\Container;

$services = Container::create();
$services->factory('ladder', static fn(Container $services) => $services->get('shed'));
$services->factory('shed', static fn(Container $services) => $services->get('ladder'));

foreach (['laddder', 'ladder'] as $name) {
    try {
        $services->get($name);
    } catch (ContainerExceptionInterface $error) {
        echo $error->getMessage(), "\n";
    }
}
```

```text
No service is registered for 'laddder'.
Circular service dependency detected while resolving 'ladder'.
```

## The one rule

**Only the entrance asks the container.** `index.php`, `api.php` or a preload orders what it needs. Your classes get their parts through the constructor and do not know that a container exists:

```php
// Good: the entrance orders, and the class says what it needs
$api = new ToolApi($services->get('tools'), $memberId);

// Not good: the class can take anything, and nobody sees what it really needs
$api = new ToolApi($services);
```

The first one also makes tests easy. A test gives the class its parts directly, without a container.

## Good to know

- **There is no magic.** The container does not guess what a class needs. You write each recipe, and your editor finds it.
- **It follows PSR-11**, the standard for containers in PHP. Where a package asks for a `ContainerInterface`, you can give it this one.
- **A name of your own is enough.** Use short names such as `tools` inside your module. Each module has its own container, so names of two modules never meet.
- **XMF has an older container**, `Xmf\Container\Container`. All modules share that one, and its `Queue` still uses it. Until Beta 1, the container of XCF will replace it. Use the one of XCF for new code.

## Where to go next

- [Events](../event-system/): what the listeners in the recipe do
- [Middleware](../middleware/): guards that get their parts the same way
