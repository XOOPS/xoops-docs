---
title: "Repair Lists That Use GROUP BY"
description: "Why a list works on MariaDB and stops on MySQL with error 1055, and how to repair the query"
---

**In short:** with `GROUP BY`, name only the columns that you group by, and values such as `COUNT(*)` or `MAX(date)`. Every other column needs one of the repairs below.

## What happens

A table of reports about broken links has three rows. Two of them are about the same link:

| reportid | lid | sender |
|---|---|---|
| 1 | 1 | 5 |
| 2 | 1 | 6 |
| 3 | 2 | 7 |

`SELECT * FROM broken GROUP BY lid` asks for one row for each link. But who reported link 1: member 5 or member 6? The query does not say. MariaDB takes one of them. MySQL refuses the query in its standard settings:

> Error 1055: Expression #1 of SELECT list is not in GROUP BY clause …

MySQL accepts another column when there can be only one value for each group. For example, you group by the primary key of a table, or by a `NOT NULL` column with a unique key, and show the title from the same row.

## What XOOPS does

From 2.8.0 Beta 2 on, XOOPS switches this check of MySQL off for its own connection, so older modules keep working. A later version may switch it on again. Please repair your module: the list is then also right, not only accepted.

On XOOPS 2.7, the check depends on the server.

## Find the queries

1. Search the PHP files of the module for `GROUP BY`.
2. Compare the columns after `SELECT` with those after `GROUP BY`. Look first at `SELECT *` together with `GROUP BY`.
3. To let MySQL do the search, switch the check on in a **test site**. Put this line at the end of `include/common.php`, then open every page of the module:

```php
$xoopsDB->exec("SET SESSION sql_mode = CONCAT(@@SESSION.sql_mode, ',ONLY_FULL_GROUP_BY')");
```

WampServer switches the check off in its `my.ini` (`sql-mode=""`). That is why the fault often shows only on the server of the website.

## Repair 1: you want one whole row of each group

For example the newest report of each link. Here, `reportid` counts up, so the highest number is the newest report:

```sql
-- before
SELECT * FROM broken GROUP BY lid ORDER BY reportid DESC

-- after
SELECT * FROM broken
WHERE reportid IN (SELECT MAX(reportid) FROM broken GROUP BY lid)
ORDER BY reportid DESC
```

Use `MIN(reportid)` for the oldest one. If the numbers of your table say nothing about the time, use the date column.

## Repair 2: you count, and also show a name

Name the column in `GROUP BY` too. MySQL can find out by itself that a topic has only one title, but only when `topic_id` is a key. With both columns, the query is right on every server, and the reader sees what is meant:

```sql
-- before
SELECT t.topic_id, t.title, COUNT(a.id) FROM art a
INNER JOIN topic t ON t.topic_id = a.topicid GROUP BY a.topicid

-- after
SELECT t.topic_id, t.title, COUNT(a.id) FROM art a
INNER JOIN topic t ON t.topic_id = a.topicid GROUP BY t.topic_id, t.title
```

This is right when each group has only one name, as here. Otherwise you get more rows than before.

## Repair 3: you only want each value once

```sql
-- before
SELECT uid FROM posts GROUP BY uid

-- the same, and easier to read
SELECT DISTINCT uid FROM posts
```

## Do not use ANY_VALUE()

Many guides recommend it. It exists in MySQL, but not in MariaDB (tested with 10.11 and 12.3), and most XOOPS sites have to run on both.

## Another fault in the same old lists

A module with `declare(strict_types=1)` stops when it formats a number from the database, because the database gives a text:

```php
number_format($rating, 2);          // stops: TypeError
number_format((float) $rating, 2);  // works
```