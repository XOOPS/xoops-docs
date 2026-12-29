---
title: "Numbers or ULIDs?"
description: "When a plain number is right for a record, when a ULID helps, and how to store it"
---

Two shops give you a receipt. The first one says "No. 12". The second one says "01KNJ41F008CV5HM6M7FKQXHNV". With the first one, you know that you are the twelfth customer today, and you can guess what number 11 looks like. The second one tells you nothing about the shop, and two branches can print receipts all day without ever using the same one twice.

Both are good receipts. It depends on who will see them.

- **A number** comes from the database: 1, 2, 3. It is short and fast. Take it unless you have a reason not to.
- **A ULID** comes from your code: 26 letters and digits. The first ten are the time, the rest is random. So ULIDs sort by time, and you have one before anything is saved.

## When a ULID is worth it

| You want | Number | ULID |
|---|---|---|
| A record of your own table, used inside your site | ✔ | |
| A link that does not show how many orders you have | | ✔ |
| To merge the data of two sites | | ✔ |
| To know the identifier before you save, for example for an event | | ✔ |
| Something that a person reads out on the phone | ✔ | |

:::caution[A ULID is not a secret]
It is hard to guess, but it shows when the record was created, and links are passed on. Always check whether the visitor may see the record. For a password link, take random bytes instead.
:::

## Making one

```php
use Xmf\Ulid;

$ulid = '01KNJ41F008CV5HM6M7FKQXHNV';

echo Ulid::isValid($ulid) ? 'valid' : 'not valid', "\n";
echo Ulid::getDateTime($ulid)->format('Y-m-d H:i'), "\n";
echo strlen(Ulid::generate()), ' characters';
```

```text
valid
2026-04-06 19:24
26 characters
```

`Ulid::generate()` makes a new one. If you create many in one go and their order matters, take `Ulid::generateMonotonic()`: each one is larger than the one before, even in the same millisecond.

Is it a parameter of a class? Then `Xmf\ValueObject\Identifier\UlidId` is safer than a string, because it refuses anything that is not a ULID:

```php
use Xmf\ValueObject\Identifier\UlidId;

try {
    new UlidId('12; DROP TABLE');
} catch (InvalidArgumentException $error) {
    echo $error->getMessage();
}
```

```text
Invalid ULID: 12; DROP TABLE
```

## Storing it: a number inside, a ULID outside

You do not have to choose one for everything. This is the pattern that we recommend, and Conduit uses it, too:

```sql
CREATE TABLE toolshed_loans (
    id        INT UNSIGNED NOT NULL AUTO_INCREMENT,
    public_id CHAR(26) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    tool_id   INT UNSIGNED NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY public_id (public_id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;
```

- `id` is for the database: other tables point to it, and the `EntityRepository` of XMF fills it in.
- `public_id` is for the world: links, the web API, other websites. Your class fills it in when the record is created: `public_id` gets `Ulid::generate()`.

`CHARACTER SET ascii` matters. A ULID has only plain letters and digits, and each of them fits into one byte.

`ascii_bin` tells capital and small letters apart. XMF makes ULIDs in capitals, so put one that comes from a link through `strtoupper()` before you search for it. `UlidId` does this for you.

## What does it cost?

We saved 200,000 records, 1,000 at a time, in MySQL 8.4 on a normal PC. Each has a title and an index on its owner:

| Primary key | Time | Size on disk |
|---|---|---|
| Number | 3.2 s | 32 MB |
| Number, plus a ULID in its own column | 3.2 s | 44 MB |
| ULID as text, `CHAR(26)` | 3.7 s | 44 MB |
| ULID as `BINARY(16)` | 3.4 s | 40 MB |
| Random UUID as text, `CHAR(36)` | 4.1 s | 64 MB |

Your server will have other numbers. Three things are true everywhere:

- **For most modules, the difference does not matter.** Choose what is easy to work with.
- **Every index holds a copy of the primary key.** A long key makes all of them larger. This is one more reason for a number inside.
- **ULIDs beat random UUIDs**, because new ones go to the end of the table. A random one goes somewhere in the middle, and the database has to make room.

`BINARY(16)` saves a little more, and you pay for it: you cannot read it in phpMyAdmin, and `Ulid::toBinary()` and `Ulid::fromBinary()` need the PHP extension BCMath. We would not start with it.

## An existing table gets a ULID

Your table has numbers, and you want links that do not show them. Keep the numbers, and add the second column:

Do this while the site is turned off, for example in the update of your module:

1. Install the new version of your code, which fills in `public_id` for every new record.
2. Add the column, still allowed to be empty: `public_id CHAR(26) CHARACTER SET ascii COLLATE ascii_bin NULL`.
3. Give each old record a ULID.
4. Make the column `NOT NULL`, and add the `UNIQUE KEY`.
5. Use it in new links. Keep the old links working, because others have saved them.

The time in the ULID of an old record is the time of step 3, not the day it was written. If you show dates, keep taking them from your own column.
