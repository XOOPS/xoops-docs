---
title: "XMF Components"
description: "What is in the toolbox of the XOOPS Module Framework, with short examples"
---

XMF, the XOOPS Module Framework, is a toolbox. You do not learn a toolbox from the first drawer to the last. You look where the screwdriver is when you need one. So this page is sorted by what you want to do.

Every example ran on XOOPS 4.0 with XMF 2.0.0 Alpha 3, and the output below it is what it printed.

:::note[Alpha]
Names can still change before XMF 2.0. Parts that are marked with "since 1.x" are also in the XMF of XOOPS 2.7 and stay as they are.
:::

## Find your tool

| You want to | Use | Read |
|---|---|---|
| Open a page, know the visitor, receive a form | `$xoops`, or `Xmf\Module\Page`, `Visitor` and `Submission` | [Getting Started](../../module-guide/getting-started/#step-4-the-page) |
| Read what a visitor has sent | `Xmf\Request` (since 1.x) | [below](#read-what-a-visitor-has-sent) |
| Load and save the objects of your module | `Xmf\Repository`, `Xmf\Query` | [Getting Started](../../module-guide/getting-started/) and [below](#ask-the-database) |
| Tell other parts that something happened | `Xmf\Event` | [Events](../event-system/) |
| Offer a web API | `Xmf\Http`, `Xmf\Api` | [Web API](../rest-api/) |
| Check values before you save them | `Xmf\Validation` | [below](#check-values) |
| Give a meaning to a value | `Xmf\ValueObject` | [below](#values-with-a-meaning) |
| Use identifiers that are not numbers | `Xmf\Ulid`, `Xmf\ValueObject\Identifier\UlidId` | [below](#identifiers) |
| Ask another website | `Xmf\Http\Client\SafeClient` | [below](#ask-another-website) |
| Give somebody a link that ends | `Xmf\Key\SignedUrl` | [below](#a-link-that-ends) |
| Remember an expensive result | `Xmf\Module\Helper\Cache` (since 1.x) | [below](#remember-an-expensive-result) |
| Do something at a certain time | `Xmf\Scheduler` | [below](#at-a-certain-time) |
| Help search engines | `Xmf\Seo\StructuredData`, `Xmf\Metagen` (since 1.x) | [below](#help-search-engines) |
| Show a table or a form, and leave the look to the theme | `Xmf\Presentation`, `Xmf\Form` | [Architecture Diagrams](../../architecture/diagrams/) |
| Decide which group may do what | `Xmf\Permissions` (page since 1.6) | |
| Reach settings, handlers and paths of your module | `Xmf\Module\Helper` (since 1.x) | |
| Change tables in an update | `Xmf\Database\Tables` (since 1.x) | |
| Keep an old handler in front of a new repository | `Xmf\Bridge` | [Architecture](../../architecture/#existing-modules) |

## Read what a visitor has sent

Never use `$_GET` or `$_POST` directly. `Request` gives you the type that you expect, or your default:

```php
use Xmf\Request;

$_GET = ['id' => '12 OR 1=1', 'name' => '<b>Ladder</b>', 'page' => 'x'];

var_dump(Request::getInt('id', 0, 'GET'));
var_dump(Request::getStrictInt('id', null, 'GET'));
var_dump(Request::getString('name', '', 'GET'));
var_dump(Request::getInt('page', 1, 'GET'));
```

```text
int(12)
NULL
string(6) "Ladder"
int(0)
```

`getInt()` takes the first number that it finds, or 0 when there is none. `getStrictInt()` accepts only a clean number, and otherwise returns your default. Use the strict one for keys.

## Ask the database

A repository finds objects, and its query builder says which ones. Values are never part of the SQL text, so nobody can change your query:

```php
use Xmf\Repository\EntityRepository;
use XoopsModules\Toolshed\Tool;

$tools = new EntityRepository($xoops->db(), Tool::class);
$query = $tools->query()
    ->where('borrower_id', '=', 0)
    ->where('name', 'LIKE', '%a%')
    ->orderBy('name')
    ->limit(2);

foreach ($tools->findAll($query) as $tool) {
    echo $tool->name, "\n";
}
```

```text
Ladder, 10 feet
Wheelbarrow
```

## Check values

Collect all problems first, then show them together. A visitor who corrects one field after the other gives up:

```php
use Xmf\Validation\Rule\InList;
use Xmf\Validation\Rule\MaxLength;
use Xmf\Validation\Rule\Required;
use Xmf\Validation\Validator;

$validator = new Validator()
    ->addRules('name', [new Required('Please give the tool a name.'), new MaxLength(100)])
    ->addRule('state', new InList(['new', 'used'], message: 'Is it new or used?'));

$result = $validator->validate(['name' => '', 'state' => 'broken']);

foreach ($result->getViolations() as $problem) {
    echo $problem->field, ': ', $problem->message, "\n";
}
```

```text
name: Please give the tool a name.
state: Is it new or used?
```

This is for forms. What must always be true, such as "a tool has a name", belongs into the class itself, as in [Getting Started](../../module-guide/getting-started/#step-2-the-rules-of-the-shed).

## Values with a meaning

A text can be anything. An `Email` is an address, or it does not exist:

```php
use Xmf\ValueObject\Content;
use Xmf\ValueObject\Email;
use Xmf\ValueObject\Slug;

echo new Email('laura@example.org')->domain(), "\n";
echo Slug::fromText('Hedge trimmer, 18 inches'), "\n";
echo Content::fromString('<p>Please clean the <b>ladder</b> before you bring it back.</p>')->excerpt(24), "\n";

try {
    new Email('laura(at)example.org');
} catch (InvalidArgumentException $error) {
    echo $error->getMessage(), "\n";
}
```

```text
example.org
hedge-trimmer-18-inches
Please clean the ladder ...
Invalid email address: laura(at)example.org
```

There are also `Url`, `Timestamp`, `DateRange`, `IpAddress`, `UserId` and others. For prices, take `Money` of [XBO](https://github.com/XOOPS/xbo): it calculates without losing a cent.

## Identifiers

Numbers from the database are short and fit existing tables. Use them unless you have a reason not to. A ULID can be made before you save, and it does not tell how many records you have:

```php
use Xmf\Ulid;
use Xmf\ValueObject\Identifier\UlidId;

$id = '01KE0A5B00ABCDEFGHJKMNPQRS';

echo strlen(Ulid::generate()), " characters\n";
echo Ulid::getDateTime($id)->format('Y-m-d'), "\n";
var_dump(Ulid::isValid('ladder'));
var_dump(UlidId::fromString($id)->equals(UlidId::fromString(strtolower($id))));
```

```text
26 characters
2026-01-02
bool(false)
bool(true)
```

It contains the moment when it was made, so ULIDs sort by age, to the millisecond. It also means that others can read this moment.

## Ask another website

A visitor gives you the address of a picture, and your server loads it. What if the address leads into your own network? `SafeClient` refuses that, and an answer that is too large or too slow:

```php
use Xmf\Http\Client\SafeClient;

$response = new SafeClient()->get('http://127.0.0.1/secret');

var_dump($response->isSuccess());
echo $response->error, "\n";
```

```text
bool(false)
private_address
```

If you know which websites you need, name them: `new SafeClient(allowedHosts: ['api.example.org'])`.

## A link that ends

A link for a download that works for one hour, without a table:

```php
use Xmf\Key\SignedUrl;

$links = new SignedUrl(bin2hex(random_bytes(32))); // a secret for this test
$now   = strtotime('2027-05-01 12:00 UTC');
$link  = $links->create('/modules/toolshed/manual.php', 3600, ['tool' => 3], $now);

var_dump($links->verify($link, $now + 60)['tool'] ?? null);
var_dump($links->verify($link, $now + 7200));
var_dump($links->verify(str_replace('manual', 'members', $link), $now + 60));
```

```text
string(1) "3"
NULL
NULL
```

Whoever has the link can use it.

The secret has to stay the same as long as your links should work, and nobody else may know it. Let XMF make and keep it for you:

```php
use Xmf\Jwt\KeyFactory;
use Xmf\Key\SignedUrl;

$links = SignedUrl::fromSigningKey(KeyFactory::build('toolshed'));
$link  = $links->create('/modules/toolshed/manual.php', 3600);

var_dump($links->verify($link) !== null);
```

```text
bool(true)
```

## Remember an expensive result

```php
use Xmf\Module\Helper\Cache;

$cache = new Cache('toolshed');
$cache->delete('free-tools'); // only for this example, so that it starts empty

$count = static function (): int {
    echo "counting ...\n";

    return 3;
};

echo $cache->cacheRead('free-tools', $count, 300), "\n";
echo $cache->cacheRead('free-tools', $count, 300), "\n";
```

```text
counting ...
3
3
```

The second time, the number comes from the cache. After 300 seconds, it is counted again.

## At a certain time

`CronMatcher` reads the usual notation of cron: minute, hour, day, month, weekday.

```php
use Xmf\Scheduler\CronMatcher;

$everyMondayAt8 = '0 8 * * 1';

var_dump(new CronMatcher()->isDue($everyMondayAt8, new DateTimeImmutable('2027-05-03 08:00')));
var_dump(new CronMatcher()->isDue($everyMondayAt8, new DateTimeImmutable('2027-05-04 08:00')));
```

```text
bool(true)
bool(false)
```

`TaskRegistry` and `TaskRunner` run your tasks when they are due. Something has to wake them up, such as a cron job of your server.

## Help search engines

Search engines understand a page better when it says what it is about:

```php
use Xmf\Seo\StructuredData\Builder\EventBuilder;

$data = new EventBuilder()
    ->name('Spring market of the garden club')
    ->startDate('2027-05-01T10:00:00+02:00')
    ->toArray();

echo json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES), "\n";
```

```text
{
    "name": "Spring market of the garden club",
    "startDate": "2027-05-01T10:00:00+02:00"
}
```

`GraphCompiler` puts several of these together, adds what they are, and makes the tag for your page.

## What is not in XMF

- **The base**: typed database queries, PSR-15 middleware and the service container are in [XCF](https://github.com/XOOPS/xcf). See [Service container](../dependency-injection/).
- **The look**: colors, layouts and theme settings are in [XTF](https://github.com/XOOPS/xtf).
- **Business**: money, invoices and approvals are in [XBO](https://github.com/XOOPS/xbo).
