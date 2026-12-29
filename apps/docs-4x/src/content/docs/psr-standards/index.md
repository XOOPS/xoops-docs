---
title: "PSR Standards"
description: "Which standards of the PHP community XOOPS 4.0 follows, and where you meet them"
---

A plug from one shop fits the socket from another, because both follow the same standard. PHP projects have such standards, too. They are called PSR, and the [PHP-FIG](https://www.php-fig.org/psr/) publishes them. If your module follows them, it can use packages that others have written, and other developers find their way in your code.

You do not have to read them all. This page says which ones XOOPS 4.0 follows, and where you meet them.

## How the code looks

| Standard | About | In XOOPS |
|---|---|---|
| [PSR-12](https://www.php-fig.org/psr/psr-12/) | Spaces, braces, line breaks | All new code of XOOPS follows it |
| [PSR-4](https://www.php-fig.org/psr/psr-4/) | Where the file of a class is | `XoopsModules\Toolshed\Tool` is in `src/Tool.php`. See [Getting Started](../module-guide/getting-started/#step-3-a-place-for-the-tools) |

Old classes of the core and of modules keep their names and places, such as `NoticeboardNotice` in `class/notice.php`. Nothing breaks if you leave them there.

## How the parts fit together

| Standard | About | Where it is | Read |
|---|---|---|---|
| [PSR-11](https://www.php-fig.org/psr/psr-11/) | Containers | `Container` in XCF | [Service Container](../implementation/dependency-injection/) |
| [PSR-14](https://www.php-fig.org/psr/psr-14/) | Events | `EventBus` and `ListenerProvider` in XMF | [Events](../implementation/event-system/) |
| [PSR-7](https://www.php-fig.org/psr/psr-7/) and [PSR-17](https://www.php-fig.org/psr/psr-17/) | Web requests and answers | XCF, with the package `nyholm/psr7` | [Middleware](../implementation/middleware/#middleware-for-everybody-psr-15) |
| [PSR-15](https://www.php-fig.org/psr/psr-15/) | Middleware | `Kernel` in XCF | [Middleware](../implementation/middleware/#middleware-for-everybody-psr-15) |
| [PSR-16](https://www.php-fig.org/psr/psr-16/) | A simple cache | `Psr16CacheAdapter` in XMF | |
| [PSR-3](https://www.php-fig.org/psr/psr-3/) | Log messages | XCF accepts any logger that follows it | |

## Where XOOPS goes its own way

The `Pipeline` and `HttpRequest` of XMF are **not** PSR-15 and PSR-7. They are made for the small web API of a module: fewer methods, and no extra package. When you want to use a middleware that somebody else has published, take the `Kernel` of XCF. [Middleware](../implementation/middleware/) compares both.

The preloads and handlers of the core are older than all of these standards. They stay, and they work side by side with the new parts.

## In your own module

Ask for the standard, not for the class. Then others can give you something else, and a test can, too:

```php
use Psr\EventDispatcher\EventDispatcherInterface;

final readonly class ToolReminder
{
    public function __construct(private EventDispatcherInterface $events)
    {
    }
}
```

Do this when more than one answer makes sense. For a class that only your module uses, ask for the class itself. That is simpler, and it is fine.
