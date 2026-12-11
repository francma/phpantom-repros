# Symfony service lookup stalls on an unrelated report query

Requires PHP 8.4+ and Composer. From this directory:

```sh
composer install --no-plugins --no-scripts --no-interaction --prefer-dist
RAYON_NUM_THREADS=2 timeout 60s phpantom_lsp analyze --project-root . --format json -vvv tests/MessageFormatterTest.php
```

`timeout` is the GNU coreutils command; otherwise interrupt after 60 seconds.
No database or running server is required for analysis.

The test fetches a registered service using
`self::getContainer()->get('test.message_formatter')`.
An unrelated `BookReport` builds a query with 15 conditional `addSelect()` calls,
**no joins**, and a final `setParameter()` call. The test never calls the report.

**Expected:** the small service lookup completes promptly.
**Actual:** analysis remains on the test file and produces no JSON result before
the 60-second timeout. This is not a claim of an infinite loop.

## Verified on current main

Reproduced on 2026-12-11 with `phpantom_lsp 1.1.0-380-g99481a414`, upstream commit
`99481a4147056b32784ba26b3468c7ae2de909eb`. Built with
`cargo build --release --locked`, Rust 1.100.1, and default features on Linux x86_64.

| Variant | PHPantom commit | Wall time | Result |
| --- | --- | ---: | --- |
| Original | `99481a414` | 60.01 s | Terminated at timeout |
| Move `setParameter()` before the conditional selects | `99481a414` | 57.22 s | Zero errors |
| Omit `src/BookReport.php` | `99481a414` | 0.17 s | Zero errors |
| Move `setParameter()` before the conditional selects | `b759b41da` | 0.22 s | Zero errors |

Each measurement used a fresh fixture copy, isolated XDG configuration/cache/data/state
directories, two Rayon threads, and affinity restricted to the same two CPUs.
All 63 installed Composer packages matched the lockfile versions and references.
These are single runs, not benchmark averages.

## Controls

- Move `src/BookReport.php` completely outside the project and repeat the command.
  The analysis completes promptly. Do not retain a PHP copy inside the project.
- Move `$query->setParameter('minimumPrice', $minimumPrice);` immediately after
  `->from(Book::class, 'book');`, before all the `if` statements. This preserves
  the query's behavior but is no longer a fast workaround on current main.

## Earlier validation

On 2026-11-20 with `phpantom_lsp 0.11.1-580-gb759b41da`, the original case also
exceeded 60 seconds. Moving parameter binding earlier or using a class-literal
service lookup completed promptly. The class-literal variant was not rerun on
the 2026-12-11 build.

The earlier validation also confirmed that the Symfony test passed and Doctrine
compiled the query to SQL without a database connection. Moving parameter binding
earlier preserved the DQL and parameter values for zero, two, and all 15 optional
columns.
