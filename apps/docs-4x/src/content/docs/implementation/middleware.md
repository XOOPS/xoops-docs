---
title: "Middleware"
description: "Small guards that every request passes on its way to your module"
---

Many questions have the same answer for every request. Is this visitor signed in? Is the shed open at this hour? What happens when something breaks? You could ask them at the top of every page. Middleware asks them once, in one place.

Think of an airport. Before you reach the plane, you pass the ticket check, security and the passport desk. Each of them has one job. Each of them can send you back. And none of them needs to know where you are flying.

The examples continue the Tool Shed from [Getting Started](../../module-guide/getting-started/) and the [Web API](../rest-api/). We ran them on XOOPS 4.0 with XMF 2.0.0 Alpha 3 and XCF 1.0.0 Alpha 1.

:::note
The pages that a XOOPS module has today, with `$xoops->header()` and `$xoops->footer()`, do not pass through middleware by themselves. Only what you send through a pipeline does. Web APIs and small answers for scripts are a good place to start.
:::

## Write your own

At night, nobody is at the counter. Everybody may look at the list at any time, but borrowing, giving back and offering have to wait until 8 o'clock. That is a rule of the counter, not of a tool, so it becomes a middleware:

```php title="src/Api/OpeningHours.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed\Api;

use Xmf\Api\ApiResponse;
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Http\Middleware\MiddlewareInterface;

/** The list is always open. Everything else happens from 8 to 20 o'clock. */
final readonly class OpeningHours implements MiddlewareInterface
{
    /** @param \Closure(): int $hour gives the hour of the day, so a test can choose it */
    public function __construct(private \Closure $hour)
    {
    }

    public function process(HttpRequest $request, \Closure $next): HttpResponse
    {
        $hour = ($this->hour)();
        if (!$request->isMethod('GET') && ($hour < 8 || $hour >= 20)) {
            return (new ApiResponse(false, null, 'The shed is open from 8 to 20.', 403))->toHttpResponse();
        }

        return $next($request);
    }
}
```

There are only two ways out of `process()`:

- **Answer yourself.** Return a response, and nobody behind you ever sees the request.
- **Pass it on** with `$next($request)`, and return what comes back.

Try it at ten in the evening:

```php
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Http\Middleware\Pipeline;
use XoopsModules\Toolshed\Api\OpeningHours;

$pipeline = new Pipeline([new OpeningHours(static fn(): int => 22)]);
$shed     = static fn(HttpRequest $request): HttpResponse => HttpResponse::text('Welcome to the shed');

echo $pipeline->handle(new HttpRequest('GET', '/api.php'), $shed)->status, "\n";
echo $pipeline->handle(new HttpRequest('PUT', '/api.php'), $shed)->status, "\n";
```

```text
200
403
```

In `api.php` it gets the real clock: `new OpeningHours(static fn(): int => (int) date('G'))`.

## On the way in, and on the way out

A request goes in through the list from top to bottom. The answer comes back from bottom to top. So a middleware can do something before and after the others:

```php
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Http\Middleware\MiddlewareInterface;
use Xmf\Http\Middleware\Pipeline;

final readonly class Announce implements MiddlewareInterface
{
    public function __construct(private string $name)
    {
    }

    public function process(HttpRequest $request, \Closure $next): HttpResponse
    {
        echo $this->name, ": good morning\n";
        $response = $next($request);
        echo $this->name, ": goodbye\n";

        return $response;
    }
}

$pipeline = new Pipeline([new Announce('Ticket check'), new Announce('Security')]);
$pipeline->handle(new HttpRequest('GET', '/'), static function (): HttpResponse {
    echo "The plane\n";

    return HttpResponse::noContent();
});
```

```text
Ticket check: good morning
Security: good morning
The plane
Security: goodbye
Ticket check: goodbye
```

That is why the order matters:

| Place | What belongs there | Why |
|---|---|---|
| First | `SilenceDebugLogger`, `ExceptionToResponse` | They have to see everything that happens behind them |
| Then | Who is it? May they? | Nothing should look at the data of a stranger |
| Then | Is the request well made? | Cheap checks before expensive work |
| Last | What belongs to your module | It knows most about the request |

## Leave a note for the next one

A request cannot be changed, but you can pass on a copy with a note. The ones behind you read it with `attribute()`:

```php
use Xmf\Http\Message\HttpRequest;

$request = new HttpRequest('GET', '/api.php')->with('memberId', 3);

echo $request->attribute('memberId'), "\n";
echo $request->attribute('language', 'english'), "\n";
```

```text
3
english
```

An answer cannot be changed either. `withHeader()` and `withStatus()` return a copy, too.

## What XMF brings

All of them are in `Xmf\Http\Middleware`:

| Class | What it does |
|---|---|
| `SilenceDebugLogger` | Switches the debug output off, so that JSON stays JSON |
| `ExceptionToResponse` | Turns a surprise into status 500 with a number for the log |
| `Cors` | Lets the websites that you name read your answers |
| `ConditionalResponse` | Sends "nothing new" (304) when the browser has the same text already |
| `CsrfGuard` | Asks for the security token of XOOPS. Write `new CsrfGuard(new XoopsCsrfChecker())`. For JSON, `JsonOnly` from the [Web API](../rest-api/#step-2-guards-at-the-counter) guide is simpler |
| `GuestPageCache` | Keeps whole pages for guests |
| `GuestFragmentCache` | The same for parts of a page |

:::caution[Before you use a cache for guests]
A cached page goes to every guest who asks for the same address. So use it only for pages that look the same for all of them:

- **No forms and nothing personal.** A form contains a security token that belongs to one visitor. The same goes for a shopping basket or a greeting. Mark such an answer, and the cache leaves it out: `$response = $response->withHeader('Cache-Control', 'private');`. An answer with a `Set-Cookie` header is left out by itself, but the cache does not see a cookie that you send with `setcookie()`. Mark such an answer, too. You need XMF 2.0.0 Alpha 4 for this. Alpha 3 keeps marked answers as well.
- **Say who may get it.** Both cache classes work only when the attribute `is_guest` is `true`. Set it before the request goes into the pipeline: `$request = $request->with('is_guest', !$xoops->user()->isMember());`.
- **Name what makes a page different.** Every address has its own place in the cache, and so has every language that a browser asks for. If visitors can choose a theme, set the attribute `theme`. If they can choose the language on your site, add it to the name of the page: `$request = $request->with('uri', $request->uri() . '#' . $language);`.
:::

## Middleware for everybody: PSR-15

The classes above are made for modules: short, and without other packages. There is also a standard that all PHP projects share, PSR-15. If you want to use a middleware that somebody else has published, take the `Kernel` of XCF, the [Core Foundation](../../architecture/) of XOOPS 4.0:

```php
use Nyholm\Psr7\Factory\Psr17Factory;
use Nyholm\Psr7\ServerRequest;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Xoops\Core\Http\CallableRequestHandler;
use Xoops\Core\Http\Kernel;
use Xoops\Core\Http\Middleware\CorrelationIdMiddleware;
use Xoops\Core\Http\Middleware\ExceptionMiddleware;

$factory = new Psr17Factory();
$shed    = static function (ServerRequestInterface $request) use ($factory): ResponseInterface {
    if ($request->getUri()->getPath() === '/broken') {
        throw new RuntimeException('Nobody outside should read this.');
    }
    $response = $factory->createResponse(200);
    $response->getBody()->write('Welcome to the shed');

    return $response;
};

$kernel = new Kernel(
    [new CorrelationIdMiddleware(), new ExceptionMiddleware($factory, $factory)],
    new CallableRequestHandler($shed),
);

foreach (['/', '/broken'] as $path) {
    $response = $kernel->handle(new ServerRequest('GET', $path, ['X-Correlation-ID' => 'visit-2027']));
    echo $response->getStatusCode(), ' ', $response->getBody(), "\n";
}
```

```text
200 Welcome to the shed
500 {"type":"about:blank","title":"Internal Server Error","status":500,"detail":"The request could not be completed.","instance":"/broken","correlationId":"visit-2027"}
```

The idea is the same, only the names differ:

| | XMF | XCF, with PSR-15 |
|---|---|---|
| Good for | The web API of a module | Packages of others, larger applications |
| The list | `Pipeline` | `Kernel` |
| Pass it on | `$next($request)` | `$handler->handle($request)` |
| The request of this visit | `HttpRequest::fromGlobals()` | `new ServerRequestFactory()->fromGlobals()` |
| Send the answer | `$response->emit()` | `new SapiResponseEmitter()->emit($response)` |

The classes of XCF are in the namespace `Xoops\Core\Http`, and `SapiResponseEmitter` is in `Xoops\Core\Http\Emitter`.

Choose one of them for a page. If you are not sure, start with XMF.

## Test it

You need no browser and no clock. The hour comes from outside, so the test decides what time it is:

```php title="tests/OpeningHoursTest.php"
<?php

declare(strict_types=1);

use PHPUnit\Framework\Attributes\TestWith;
use PHPUnit\Framework\TestCase;
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use XoopsModules\Toolshed\Api\OpeningHours;

final class OpeningHoursTest extends TestCase
{
    #[TestWith([7, 'PUT', 403])]
    #[TestWith([8, 'PUT', 204])]
    #[TestWith([19, 'PUT', 204])]
    #[TestWith([20, 'PUT', 403])]
    #[TestWith([3, 'GET', 204])]
    public function testTheCounterIsOpenFrom8To20(int $hour, string $method, int $status): void
    {
        $guard  = new OpeningHours(static fn(): int => $hour);
        $answer = $guard->process(new HttpRequest($method, '/api.php'), static fn(): HttpResponse => HttpResponse::noContent());

        self::assertSame($status, $answer->status);
    }
}
```

```text
OK (5 tests, 5 assertions)
```

## Good habits

- One class, one question. "Signed in, and JSON, and open" are three.
- Rules about your data stay in your domain classes. "Nobody borrows a tool of their own" is true at every counter, so it belongs to `Tool`.
- What a middleware needs comes through its constructor. Then a test can give it something else.
- A middleware that says no also says why.

## Where to go next

- [Web API](../rest-api/): four of these guards at work
- [Service container](../dependency-injection/): one place that builds the parts of your module
