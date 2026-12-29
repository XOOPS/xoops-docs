---
title: "Saying No (Domain Exceptions)"
description: "What a class does when a rule forbids something, and how the visitor learns why"
---

A good librarian does not just shake her head. She says: "This book is lent until Friday." You know what is wrong, and you know what to do next.

Classes have to say no as well. The tool is lent. The name is too long. A **domain exception** is how they say it: an exception that stands for a rule of your module, not for a broken machine.

## Three kinds of no

| What happened | Example | What you do |
|---|---|---|
| **A rule says no** | The tool is lent to somebody else | Throw a domain exception. The visitor gets a friendly message. |
| **There is nothing** | No tool has the number 99 | Return `null`. This is an answer, not an accident. |
| **Something is broken** | The database does not answer | Let the exception go. The administrator finds it in the log. |

Most trouble with exceptions comes from mixing the first and the last one. Then a visitor reads "SQLSTATE", or a broken database looks like a tool that is lent.

## One exception, many reasons

The Tool Shed of the [Getting Started](../../module-guide/getting-started/) guide says no for four reasons. It does not need four exceptions. An enum has the reasons, and one exception carries them:

```php
// src/Refusal.php
/** Why the shed says no. */
enum Refusal: string
{
    case Lent     = 'LENT';
    case Own      = 'OWN';
    case NotYours = 'NOTYOURS';
    case BadName  = 'BADNAME';
}
```

```php
// src/LoanRefused.php
final class LoanRefused extends \DomainException
{
    public function __construct(public readonly Refusal $reason)
    {
        parent::__construct($reason->name);
    }
}
```

`\DomainException` is part of PHP. You need no base class from XOOPS.

The rule itself is one `if` in the class that knows it:

```php
// src/Tool.php
final class Tool
{
    // ...

    public function lendTo(int $memberId, int $now): void
    {
        if (!$this->isFree()) {
            throw new LoanRefused(Refusal::Lent);
        }
        // ...
    }
}
```

Whoever calls `lendTo()`, a page, the web API or a cron job, cannot get around it.

## The visitor gets a sentence

The exception has no text for people. It cannot know their language. The page translates the reason, with one text for each case of the enum:

```php
// language/english/main.php
define('_MD_TOOLSHED_REFUSED_LENT', 'Somebody else was faster. This tool is lent.');
define('_MD_TOOLSHED_REFUSED_OWN', 'This tool is yours already.');
define('_MD_TOOLSHED_REFUSED_NOTYOURS', 'You did not borrow this tool.');
define('_MD_TOOLSHED_REFUSED_BADNAME', 'Please give the tool a name with up to 100 characters.');
```

```php
use XoopsModules\Toolshed\LoanRefused;
use XoopsModules\Toolshed\Tool;

$tool = new Tool('Hedge trimmer', ownerId: 2);

foreach ([2, 3, 4] as $memberId) {
    try {
        $tool->lendTo($memberId, time());
        $message = 'Enjoy it!';
    } catch (LoanRefused $refused) {
        $message = constant('_MD_TOOLSHED_REFUSED_' . $refused->reason->value);
    }
    echo "Member $memberId: $message\n";
}
```

```text
Member 2: This tool is yours already.
Member 3: Enjoy it!
Member 4: Somebody else was faster. This tool is lent.
```

Notice what the `catch` does **not** catch: an error of the database goes on to XOOPS, which writes it to the log and shows its usual error page.

## A program gets a code

A phone app cannot do much with a sentence. It wants a status and a short code. In the web API, one small class does this for all answers:

```php
// src/Api/RefusalToResponse.php, in process()
try {
    return $next($request);
} catch (LoanRefused $refused) {
    $reason = $refused->reason->value;
    $status = $refused->reason === Refusal::BadName ? 422 : 409;

    return $this->no($reason, constant('_MD_TOOLSHED_REFUSED_' . $reason), $status);
}
```

409 means "not now, somebody was faster", 422 means "I understand you, but this name does not work". The guide [Adding a Web API](../rest-api/) has the whole class.

The rule in `Tool` knows nothing about 409. This is why the same class works on a page, in the API and in a test.

## A test for every no

```php title="tests/RefusalTest.php"
<?php

declare(strict_types=1);

use PHPUnit\Framework\TestCase;
use XoopsModules\Toolshed\LoanRefused;
use XoopsModules\Toolshed\Refusal;
use XoopsModules\Toolshed\Tool;

final class RefusalTest extends TestCase
{
    public function testNobodyBorrowsTheirOwnTool(): void
    {
        $tool = new Tool('Hedge trimmer', ownerId: 2);

        try {
            $tool->lendTo(2, time());
            self::fail('The shed should say no.');
        } catch (LoanRefused $refused) {
            self::assertSame(Refusal::Own, $refused->reason);
        }
        self::assertTrue($tool->isFree());
    }

    public function testEveryReasonHasAText(): void
    {
        require_once dirname(__DIR__) . '/language/english/main.php';

        foreach (Refusal::cases() as $reason) {
            self::assertTrue(defined('_MD_TOOLSHED_REFUSED_' . $reason->value), $reason->name);
        }
    }
}
```

```text
OK (2 tests, 6 assertions)
```

The second test is a cheap friend. Add a case to the enum and forget its text, and the test tells you before your visitors do.

## Good habits

- **Throw before you change anything.** After a no, the object is as it was.
- **Catch your own exception, not `Throwable`.** Otherwise you hide real errors behind a friendly message.
- **Say no in the class, not only in the form.** A form can be skipped.
- **No personal data in an exception.** Its text can end up in a log.
- **One exception for each topic is enough.** Add a second one when somebody has to catch it separately.
