---
title: Quick Start — XOOPS 4.x
description: Try the four libraries of XOOPS 4.0 today.
---

:::note[Developer Preview]
XOOPS 4.0 itself cannot be downloaded yet. The Developer Preview is on its way. The four libraries are already public, as alpha versions for developers.
:::

## Try the libraries

All you need is PHP 8.4 and [Composer](https://getcomposer.org). In an empty folder:

```bash
composer require "xoops/xmf:^2.0@alpha" "xoops/xcf:^1.0@alpha" "xoops/xtf:^1.0@alpha" "xoops/xbo:^1.0@alpha"
```

Take only those that you want to see. XTF and XBO need XMF.

## Your first lines

Save this as `try.php`:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Xoops\Xbo\Domain\ValueObject\Currency;
use Xoops\Xbo\Domain\ValueObject\Money;

foreach (Money::of(100, Currency::USD())->split(3) as $share) {
    echo $share, PHP_EOL;
}
```

Run `php try.php`:

```text
$ 33.34
$ 33.33
$ 33.33
```

Three shares, and no cent is lost.

## Next steps

- [XOOPS 4.0 Architecture](../architecture/): what each library does
- [What's New in XOOPS 4.0](../whats-new/)
- [Payroll with XBO](https://github.com/XOOPS/xbo/blob/master/docs/PAYROLL_TUTORIAL.md), a complete example
