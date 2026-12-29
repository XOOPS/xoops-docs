---
title: "Web API"
description: "Let apps, scripts and other websites work with your module on XOOPS 4.0"
---

A page is for people. A web API is for programs: a phone app, a button that works without loading the page again, or the website of a partner club. It gives the same data and follows the same rules, but answers in JSON.

Think of the Tool Shed as a shop with two counters. At one counter you see shelves and price tags, at the other a clerk hands parcels to the delivery service. The goods and the house rules are the same. Only the way they are handed over is different.

We use the Tool Shed from [Getting Started](../../module-guide/getting-started/) again. All examples ran on XOOPS 4.0 with XMF 2.0.0 Alpha 2.

## What the shed offers

Start with a small table, before any code. What may a program do?

| Request | Meaning | Who |
|---|---|---|
| `GET api.php` | All tools | Everybody |
| `GET api.php?id=1` | One tool | Everybody |
| `POST api.php` with `{"name": "Hedge trimmer"}` | Offer a tool | Members |
| `PUT api.php?id=1` with `{"mine": true}` | Borrow it | Members |
| `PUT api.php?id=1` with `{"mine": false}` | Give it back | The borrower |

The program does not send "set `borrower_id` to 3". It says what it wants, and the shed decides. So a program cannot get around the rules any more than a person can.

## Step 1: Answer a question

One class turns requests into answers. It asks the repository for tools and calls the methods that you already know, `lendTo()` and `giveBack()`:

```php title="src/Api/ToolApi.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed\Api;

use Xmf\Api\ApiResponse;
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\Tool;

/** The Tool Shed for programs: the same rules as on the page, but the answers are JSON. */
final readonly class ToolApi
{
    /** @param EntityRepository $tools of the class Tool */
    public function __construct(private EntityRepository $tools, private int $memberId)
    {
    }

    public function answer(HttpRequest $request): HttpResponse
    {
        $hasId = isset($request->query['id']);

        $response = match (true) {
            $request->isMethod('GET') && !$hasId  => $this->all(),
            $request->isMethod('GET')             => $this->one($request),
            $request->isMethod('POST') && !$hasId => $this->offer($request),
            $request->isMethod('PUT') && $hasId   => $this->change($request),
            default                               => new ApiResponse(false, null, 'This is not possible here.', 405),
        };

        $answer = $response->toHttpResponse();

        // Who asks for something impossible learns what is possible.
        return $answer->status === 405 ? $answer->withHeader('Allow', $hasId ? 'GET, PUT' : 'GET, POST') : $answer;
    }

    private function all(): ApiResponse
    {
        $tools = $this->tools->findAll($this->tools->query()->orderBy('name')->limit(200));

        return new ApiResponse(true, array_map($this->present(...), $tools));
    }

    private function one(HttpRequest $request): ApiResponse
    {
        $tool = $this->find($request);

        return $tool === null ? $this->unknown() : new ApiResponse(true, $this->present($tool));
    }

    /** {"name": "Hedge trimmer"} */
    private function offer(HttpRequest $request): ApiResponse
    {
        $name = $request->body['name'] ?? null;
        if (!is_string($name)) {
            return new ApiResponse(false, null, 'Please send a "name".', 422);
        }

        $tool = new Tool($name, $this->memberId);
        $this->tools->save($tool);

        return new ApiResponse(true, $this->present($tool), null, 201);
    }

    /** {"mine": true} borrows the tool, {"mine": false} gives it back. Asking twice changes nothing. */
    private function change(HttpRequest $request): ApiResponse
    {
        $mine = $request->body['mine'] ?? null;
        if (!is_bool($mine)) {
            return new ApiResponse(false, null, 'Please send "mine" as true or false.', 422);
        }

        $tool = $this->find($request);
        if ($tool === null) {
            return $this->unknown();
        }
        if ($mine !== $this->isMine($tool)) {
            $mine ? $tool->lendTo($this->memberId, time()) : $tool->giveBack($this->memberId);
            $this->tools->saveIfUnchanged($tool);
        }

        return new ApiResponse(true, $this->present($tool));
    }

    private function isMine(Tool $tool): bool
    {
        return $this->memberId > 0 && $tool->borrowerId === $this->memberId;
    }

    private function find(HttpRequest $request): ?Tool
    {
        $id = filter_var($request->query['id'], FILTER_VALIDATE_INT);

        return $id === false ? null : $this->tools->find($id);
    }

    private function unknown(): ApiResponse
    {
        return new ApiResponse(false, null, _MD_TOOLSHED_UNKNOWN, 404);
    }

    /** What others may know about a tool. */
    private function present(Tool $tool): array
    {
        return [
            'id'    => $tool->id,
            'name'  => $tool->name,
            // XOOPS gives the name ready for HTML. JSON needs the plain text.
            'owner' => html_entity_decode(\XoopsUser::getUnameFromId($tool->ownerId), ENT_QUOTES, 'UTF-8'),
            'free'  => $tool->isFree(),
            'mine'  => $this->isMine($tool),
            'dueAt' => $tool->isFree() ? null : gmdate('Y-m-d\TH:i:s\Z', $tool->dueAt),
        ];
    }
}
```

Four things are worth a look:

- **`present()` decides what others see.** Do not send your object as it is. A column that you add next year, such as a phone number, would be public at once.
- **Asking twice is no fault.** A phone loses its connection and sends the request again. The tool is with this member already, so the answer is the same as before. That is why the request says how it should be, `"mine": true`, and not "press the button".
- **There are no new rules here.** "Nobody borrows a tool of their own" is still only in `Tool`.
- **`saveIfUnchanged()`** saves only when the tool is still as it was when we read it. If two members press the button in the same second, one of them gets the tool, and the other one gets an answer.

`ApiResponse` gives the answers of the shed the same form: `success`, `data`, and sometimes a `message`.

## Step 2: Guards at the counter

Before a request reaches the shed, a few questions have the same answer every time. Is this a member? Is this JSON? Each question goes into a small class of its own, a *middleware*. It either answers itself, or passes the request on with `$next($request)`.

**Everybody may look, only members may change something:**

```php title="src/Api/MembersOnly.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed\Api;

use Xmf\Api\ApiResponse;
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Http\Middleware\MiddlewareInterface;

/** Everybody may look. Only members may change something. */
final readonly class MembersOnly implements MiddlewareInterface
{
    public function __construct(private int $memberId)
    {
    }

    public function process(HttpRequest $request, \Closure $next): HttpResponse
    {
        if ($this->memberId === 0 && !$request->isMethod('GET')) {
            return (new ApiResponse(false, null, _MD_TOOLSHED_SIGN_IN, 401))->toHttpResponse();
        }

        return $next($request);
    }
}
```

**A change has to be JSON:**

```php title="src/Api/JsonOnly.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed\Api;

use Xmf\Api\ApiResponse;
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Http\Middleware\MiddlewareInterface;

/** A change has to be JSON. A form on another website cannot send that. */
final readonly class JsonOnly implements MiddlewareInterface
{
    public function process(HttpRequest $request, \Closure $next): HttpResponse
    {
        if ($request->isMethod('GET')) {
            return $next($request);
        }

        $type = strtolower(trim(explode(';', $request->header('content-type', ''))[0]));
        if ($type !== 'application/json') {
            return (new ApiResponse(false, null, 'Please send application/json.', 415))->toHttpResponse();
        }
        if ($request->attribute(HttpRequest::INVALID_BODY) === true) {
            return (new ApiResponse(false, null, 'This is no valid JSON.', 400))->toHttpResponse();
        }

        return $next($request);
    }
}
```

:::caution[Do not leave this one out]
The browser of your member sends the sign-in along with every request, also when the button is on another website. That website could borrow tools in the name of your member. A form cannot send `application/json`, and a script has to ask your site for permission first. This check does here what the hidden token does for the form on your page.
:::

**When the shed says no, the program learns why:**

```php title="src/Api/RefusalToResponse.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed\Api;

use Xmf\Api\ApiResponse;
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Http\Middleware\MiddlewareInterface;
use Xmf\Repository\OptimisticLockException;
use XoopsModules\Toolshed\LoanRefused;
use XoopsModules\Toolshed\Refusal;

/** The shed says no: tell the program why. */
final readonly class RefusalToResponse implements MiddlewareInterface
{
    public function process(HttpRequest $request, \Closure $next): HttpResponse
    {
        try {
            return $next($request);
        } catch (LoanRefused $refused) {
            $reason = $refused->reason->value;
            $status = $refused->reason === Refusal::BadName ? 422 : 409;

            return $this->no($reason, constant('_MD_TOOLSHED_REFUSED_' . $reason), $status);
        } catch (OptimisticLockException) {
            return $this->no('CHANGED', _MD_TOOLSHED_CHANGED, 409);
        }
    }

    private function no(string $reason, string $message, int $status): HttpResponse
    {
        return (new ApiResponse(false, ['reason' => $reason], $message, $status))->toHttpResponse();
    }
}
```

The `reason` is for the program, and it stays the same in every language. The `message` is for people.

## Step 3: Open the counter

Now `api.php` puts everything together:

```php title="api.php"
<?php

declare(strict_types=1);

use Xmf\Event\EventBus;
use Xmf\Event\ListenerProvider;
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Middleware\ExceptionToResponse;
use Xmf\Http\Middleware\Pipeline;
use Xmf\Http\Middleware\SilenceDebugLogger;
use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\Api\JsonOnly;
use XoopsModules\Toolshed\Api\MembersOnly;
use XoopsModules\Toolshed\Api\RefusalToResponse;
use XoopsModules\Toolshed\Api\ToolApi;
use XoopsModules\Toolshed\TellTheOwner;
use XoopsModules\Toolshed\Tool;
use XoopsModules\Toolshed\ToolBorrowed;

require dirname(__DIR__, 2) . '/mainfile.php';
require __DIR__ . '/autoload.php';

$listeners = new ListenerProvider();
$listeners->addListener(ToolBorrowed::class, new TellTheOwner());

$tools    = new EntityRepository($xoopsDB, Tool::class, new EventBus($listeners));
$memberId = is_object($xoopsUser) ? (int) $xoopsUser->getVar('uid') : 0;

$pipeline = new Pipeline([
    new SilenceDebugLogger(),
    new ExceptionToResponse(static fn(string $id, Throwable $error) => error_log("Tool Shed, error $id: $error")),
    new MembersOnly($memberId),
    new JsonOnly(),
    new RefusalToResponse(),
]);

$pipeline->handle(HttpRequest::fromGlobals(), new ToolApi($tools, $memberId)->answer(...))->emit();
```

The request goes through the list from top to bottom:

1. `SilenceDebugLogger` switches the debug output off. It would stand at the end of the JSON and break it.
2. `ExceptionToResponse` catches every surprise. The program gets status 500 and a number, `{"error": "Internal server error", "correlation_id": "…"}`, and you find the details under this number in the log of PHP. Never send the text of an error to others: it can contain names of tables and folders.
3. `MembersOnly` and `JsonOnly` stand before the shed.
4. `RefusalToResponse` stands next to it, because it translates what the shed says.

The order matters. A guest gets "Please sign in first" before anything looks at the data.

## Step 4: Try it

Install the module, and ask for the tools:

```bash
curl https://your-site.example.org/modules/toolshed/api.php?id=1
```

```json
{"success":true,"data":{"id":1,"name":"Hedge trimmer","owner":"admin","free":true,"mine":false,"dueAt":null}}
```

Then try to borrow one without a sign-in:

```bash
curl -X PUT https://your-site.example.org/modules/toolshed/api.php?id=1 \
     -H "Content-Type: application/json" -d '{"mine": true}'
```

```json
{"success":false,"data":null,"message":"Please sign in first."}
```

These are all the answers of the shed:

| Status | When |
|---|---|
| 200 | Done, or here is what you asked for |
| 201 | The new tool is in the shed |
| 400 | This is no valid JSON |
| 401 | Please sign in first |
| 404 | There is no such tool |
| 405 | This is not possible here. The header `Allow` says what is |
| 409 | The rules say no, or somebody else was faster |
| 415 | This is not JSON |
| 422 | It is JSON, but a value is missing or wrong |
| 500 | A fault in the module. The log knows more |

## A button without a new page

On your own site, the browser sends the sign-in along, so a page can use the API at once. The member presses "Borrow", and only one line of the page changes:

```smarty title="templates/toolshed_index.tpl"
<button type="button" data-borrow="<{$tool.id}>"><{$smarty.const._MD_TOOLSHED_BORROW}></button>
<p role="status" id="toolshed-answer"></p>

<script type="module">
const address = '<{$xoops_url}>/modules/toolshed/api.php';
const status  = document.querySelector('#toolshed-answer');

for (const button of document.querySelectorAll('[data-borrow]')) {
    button.addEventListener('click', async () => {
        let done = false;
        let text = 'This did not work. Please try again.';
        button.disabled = true;
        try {
            const response = await fetch(`${address}?id=${button.dataset.borrow}`, {
                method: 'PUT',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({mine: true}),
                signal: AbortSignal.timeout(10_000),
            });
            const {success, data, message} = await response.json();
            done = success === true;
            text = done ? `Yours until ${new Date(data.dueAt).toLocaleDateString()}.` : message ?? text;
        } catch {
            // No connection, no answer after ten seconds, or the answer is no JSON
        }
        status.textContent = text;
        button.disabled = done;
    });
}
</script>
```

The button is off while the browser waits, so a double click asks only once. `role="status"` lets a screen reader read the answer aloud. `textContent` shows a text as text, even if somebody gives a tool a name with HTML in it.

## Other websites and apps

**Another website wants to show your tools.** Its visitors have no account at your site, so they may only look. Allow this website, and only this method:

```php title="api.php"
use Xmf\Http\Middleware\Cors;

$pipeline = new Pipeline([
    new Cors(['https://garden.example.org'], ['GET']),
    // ... the others as before
]);
```

It has to be the first of the list. Every other website is still turned away by the browser.

**A phone app wants to borrow tools.** It has no sign-in of a browser, so it needs a key of its own, a *token*: the member signs in once, and the app shows the token with every request. That is more than a few lines, because a token has to expire, and a member must be able to take it back. Do not send the password of a member with every request instead. We will add a guide for it.

## When a row is all you need

The Tool Shed has rules, so it has methods with names. Some data has none. The club keeps a list of tools to buy, and every member may add to it:

```php title="src/Wish.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed;

use Xmf\Attribute\Column;
use Xmf\Attribute\Table;

/** A tool that the club should buy. */
#[Table('toolshed_wishes')]
final class Wish
{
    #[Column(primaryKey: true, autoIncrement: true)]
    public int $id = 0;

    #[Column]
    public string $text = '';
}
```

For this, XMF brings a finished `ApiController`. You only say how the fields of a request get into your object:

```php title="src/Api/WishApi.php"
<?php

declare(strict_types=1);

namespace XoopsModules\Toolshed\Api;

use Xmf\Api\ApiController;
use Xmf\Api\ApiResponse;
use Xmf\Http\Message\HttpRequest;
use XoopsModules\Toolshed\Wish;

final class WishApi extends ApiController
{
    protected function tableName(): string
    {
        return 'toolshed_wishes';
    }

    /** A new wish from the fields of the body */
    protected function hydrate(array $data): Wish
    {
        $wish = new Wish();
        $this->fill($wish, $data);

        return $wish;
    }

    /** The fields that may be changed */
    protected function fill(object $entity, array $data): void
    {
        $entity->text = mb_substr(trim($data['text']), 0, 200);
    }

    protected function handleStore(HttpRequest $request): ApiResponse
    {
        return $this->hasText($request) ? parent::handleStore($request) : $this->noText();
    }

    protected function handleUpdate(HttpRequest $request): ApiResponse
    {
        return $this->hasText($request) ? parent::handleUpdate($request) : $this->noText();
    }

    private function hasText(HttpRequest $request): bool
    {
        $text = $request->body['text'] ?? null;

        return is_string($text) && trim($text) !== '';
    }

    private function noText(): ApiResponse
    {
        return new ApiResponse(false, null, 'Please send a "text".', 422);
    }
}
```

```php title="wishes.php"
<?php

declare(strict_types=1);

use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Http\Middleware\ExceptionToResponse;
use Xmf\Http\Middleware\Pipeline;
use Xmf\Http\Middleware\SilenceDebugLogger;
use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\Api\JsonOnly;
use XoopsModules\Toolshed\Api\MembersOnly;
use XoopsModules\Toolshed\Api\WishApi;
use XoopsModules\Toolshed\Wish;

require dirname(__DIR__, 2) . '/mainfile.php';
require __DIR__ . '/autoload.php';

$memberId = is_object($xoopsUser) ? (int) $xoopsUser->getVar('uid') : 0;
$pipeline = new Pipeline([
    new SilenceDebugLogger(),
    new ExceptionToResponse(static fn(string $id, Throwable $error) => error_log("Tool Shed, error $id: $error")),
    new MembersOnly($memberId),
    new JsonOnly(),
]);

$api     = new WishApi(new EntityRepository($xoopsDB, Wish::class), $pipeline);
$request = HttpRequest::fromGlobals();
$hasId   = isset($request->query['id']);

$response = match ($request->method) {
    'GET'    => $hasId ? $api->show($request) : $api->index($request),
    'POST'   => $api->store($request),
    'PUT'    => $api->update($request),
    'DELETE' => $api->destroy($request),
    default  => $pipeline->handle($request, static fn(): HttpResponse =>
        HttpResponse::json(['success' => false, 'data' => null], 405, ['Allow' => 'GET, POST, PUT, DELETE'])),
};
$response->emit();
```

Create the table `toolshed_wishes` with the columns `id` and `text` as in Getting Started, and you can list, read, add, change and delete wishes.

To change one of the actions, override its method, as `handleStore()` and `handleUpdate()` do here to refuse an empty wish. The others are `handleIndex()`, `handleShow()` and `handleDestroy()`. They run after the middleware, so a guest never gets that far. Override `handleIndex()` as soon as the list can get long, because it returns all rows.

:::note
Here every member may delete the wish of another one. As soon as you think "but only the one who wrote it", you have a rule. Give it a class of its own, as we did for `Tool`.
:::

## Test it without a website

A middleware needs no browser and no database. Give it a request, and look at the answer:

```php title="tests/ApiTest.php"
<?php

declare(strict_types=1);

use PHPUnit\Framework\TestCase;
use Xmf\Http\Message\HttpRequest;
use Xmf\Http\Message\HttpResponse;
use Xmf\Http\Middleware\Pipeline;
use Xmf\Repository\OptimisticLockException;
use XoopsModules\Toolshed\Api\JsonOnly;
use XoopsModules\Toolshed\Api\MembersOnly;
use XoopsModules\Toolshed\Api\RefusalToResponse;
use XoopsModules\Toolshed\LoanRefused;
use XoopsModules\Toolshed\Refusal;

require_once dirname(__DIR__) . '/language/english/main.php';

final class ApiTest extends TestCase
{
    private const array JSON = ['content-type' => 'application/json; charset=utf-8'];

    public function testAGuestMayLookButNotChange(): void
    {
        self::assertSame(204, $this->send(0, new HttpRequest('GET', '/api.php')));
        self::assertSame(401, $this->send(0, new HttpRequest('PUT', '/api.php', headers: self::JSON)));
    }

    public function testAFormOfAnotherWebsiteIsRefused(): void
    {
        $form = ['content-type' => 'application/x-www-form-urlencoded'];

        self::assertSame(415, $this->send(2, new HttpRequest('POST', '/api.php', headers: $form)));
        self::assertSame(204, $this->send(2, new HttpRequest('POST', '/api.php', headers: self::JSON)));
    }

    public function testTheShedSaysWhy(): void
    {
        $lent   = static fn(): HttpResponse => throw new LoanRefused(Refusal::Lent);
        $answer = new RefusalToResponse()->process(new HttpRequest('PUT', '/api.php'), $lent);

        self::assertSame(409, $answer->status);
        self::assertSame('LENT', $answer->body['data']['reason']);
    }

    public function testSomebodyWasFaster(): void
    {
        $changed = static fn(): HttpResponse => throw new OptimisticLockException('Tool', '1');
        $answer  = new RefusalToResponse()->process(new HttpRequest('PUT', '/api.php'), $changed);

        self::assertSame(409, $answer->status);
        self::assertSame('CHANGED', $answer->body['data']['reason']);
    }

    /** 204 is the answer of the shed: the request got through. */
    private function send(int $memberId, HttpRequest $request): int
    {
        $pipeline = new Pipeline([new MembersOnly($memberId), new JsonOnly()]);

        return $pipeline->handle($request, static fn(): HttpResponse => HttpResponse::noContent())->status;
    }
}
```

```bash
vendor/bin/phpunit tests
```

```text
OK (8 tests, 14 assertions)
```

## Before you publish

- `present()` contains only what everybody may see.
- Every change needs a sign-in and `application/json`.
- The rules are in your domain classes, not in the API.
- Lists have a limit. If there can be more than 200 tools, let the program ask for the next ones, with `offset()` of the query.
- A fault is in the log, not in the answer.
- You keep the names in your JSON. A program that somebody wrote last year still uses them.
