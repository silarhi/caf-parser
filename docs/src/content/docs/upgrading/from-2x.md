---
title: Upgrading from 2.x to 3.0
description: What breaks moving from 2.x to 3.0, and the changes of the 3.x minors that need an action from you.
sidebar:
    label: From 2.x to 3.0
---

3.0 raises the PHP requirement and makes the classes `final`. The 3.x releases then changed the type of the line
dates (3.1) and turned invalid dates (3.1.1) and malformed amounts (3.2, 3.3) into a `ParseException` instead of a
wrong value: read their sections below before upgrading past them. Upgrade to the latest 3.x in one step:

```bash
composer require silarhi/caf-parser:^3.3
```

## 3.0: PHP 8.2 and final classes

3.0 requires PHP 8.2 or later, where 2.x ran on PHP 8.0.

`PaymentSlipParser`, `PaymentSlip`, `PaymentSlipLine` and `ParseException` are `final`: a class extending one of them
fails to load. Wrap it instead.

Before:

```php
// src/Caf/PaymentSlipReader.php
namespace App\Caf;

use Silarhi\Caf\Model\PaymentSlip;
use Silarhi\Caf\Parser\PaymentSlipParser;

class PaymentSlipReader extends PaymentSlipParser
{
    public function read(string $path): PaymentSlip
    {
        return $this->parse(file_get_contents($path));
    }
}
```

After:

```php
// src/Caf/PaymentSlipReader.php
namespace App\Caf;

use Silarhi\Caf\Model\PaymentSlip;
use Silarhi\Caf\Parser\PaymentSlipParser;

final readonly class PaymentSlipReader
{
    public function __construct(
        private PaymentSlipParser $parser = new PaymentSlipParser(),
    ) {
    }

    public function read(string $path): PaymentSlip
    {
        return $this->parser->parse(file_get_contents($path));
    }
}
```

## 3.1: immutable line dates

`getStartDate()` and `getEndDate()` return `DateTimeImmutable` instances instead of `DateTime`; the getters still
declare `DateTimeInterface`. `modify()` and `setDate()` no longer change the date in place: use the instance they
return.

```php
// import-payment-slip.php
use Silarhi\Caf\Parser\PaymentSlipParser;

$paymentSlip = (new PaymentSlipParser())->parse(file_get_contents('LA44ZZ.txt'));

foreach ($paymentSlip->getLines() as $line) {
    // Before: changed the start date of the line, now changes nothing
    $line->getStartDate()->modify('last day of this month');

    // After
    $lastDay = $line->getStartDate()->modify('last day of this month');
}
```

3.1 also reads the header of the slip: the [metadata getters](/reference/models/#paymentslip) of `PaymentSlip` are new,
and `null` when the header does not hold the information.

## 3.1.1: invalid dates

An invalid month in a row (`13 2021`) or an invalid processing or payment date (`31 02 2021`) throws a
`ParseException`, where 3.1 rolled it over to the next month or year. The start and end months of the lines are always
the 1st of the month at midnight: they depended on the day the parser ran, and short months overflowed from the 29th to
the 31st.

## 3.2: malformed amounts

A malformed amount throws a `ParseException` instead of being truncated silently: `1,298.50` gave `1.2985` and
`1.298.50` gave `1.298`. A row amount that is empty, has letters, two decimal separators or a thousands separator not
grouping 3 digits throws `CAF Row n°<row> : "<amount>" amount value could not be parsed`; a malformed total throws
`"<amount>" amount value could not be parsed`.

A blank total (`TOTAL :          :`) gives a `null` `getTotalAmount()` instead of `0.0`, like a missing one:

```php
// import-payment-slip.php
use Silarhi\Caf\Parser\PaymentSlipParser;

$paymentSlip = (new PaymentSlipParser())->parse(file_get_contents('LA44ZZ.txt'));

// Before: 0.0 for a blank total
$total = $paymentSlip->getTotalAmount();

// After: null for a blank or missing total
$total = $paymentSlip->getTotalAmount() ?? 0.0;
```

3.2 also reads amounts formatted the English way: `1,298.50` gives `1298.5`, as `1.298,50` does.

## 3.3: two decimals

Amounts take exactly 2 decimals, as in LA44ZZ files, and at most 12 digits before them. `1,298` and `1.298`, which 3.2
read as `1.298`, are ambiguous and throw `"<amount>" amount value could not be parsed`, as do 1 or 3 decimals (`12,5`,
`1298,505`) and 13 digits or more. Amounts without decimals (`272`) and with repeated thousands separators
(`12.345.678`) are still read.

A metadata pattern that PHP fails to match, e.g. on `pcre.backtrack_limit`, throws
`Input CAF LA44 metadata could not be parsed: <error>` instead of leaving its field `null`.

Before upgrading to 3.2 or 3.3, parse a sample of the slips you receive, and make sure your code handles the exception:
see [error handling](/guides/error-handling/).
