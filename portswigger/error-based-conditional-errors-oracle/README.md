# Blind SQL injection with conditional errors

**Platform:** PortSwigger Web Security Academy
**Vulnerability:** Blind SQL injection (error-based)
**Database:** Oracle
**Goal:** Extract the administrator's password using database errors as the oracle


## Approach

1. The `TrackingId` cookie value is concatenated directly into a SQL query.
   Injecting `'||...||'` breaks out of the string literal and lets a
   sub-query run alongside the original value.
2. Instead of relying on visible response differences (as in boolean-based
   blind SQLi), this technique forces the database to throw an error when a
   condition is true, using `CASE WHEN <condition> THEN TO_CHAR(1/0) ELSE
   NULL END`. `TO_CHAR(1/0)` is a divide-by-zero that Oracle can't evaluate,
   so it raises an error — which surfaces as an HTTP 500 response.
3. Looped through possible password lengths first (`LENGTH(...) = i`),
   then, once the length was known, looped through each position and each
   candidate character using `SUBSTR(...) = 'char'`, checking for a 500
   status code at each step to confirm a match.
4. The `FROM dual` clause is Oracle-specific syntax (Oracle requires a table
   name even for queries that don't need one), which is also a useful
   fingerprint for identifying the database as Oracle.

## How the script works

- `get_length()` tries lengths 1 to 100, sending one request per guess and
  checking the HTTP status code until a 500 confirms the right length.
- `get_data(length)` loops over every position in the password and every
  candidate character, stopping at the first one that returns a 500.

## Usage

```bash
pip install requests
python solve.py
```

## What I learned

- Error-based blind SQLi doesn't need any visible text difference in the
  response — the HTTP status code alone can be the oracle.
- Forcing a predictable, condition-dependent error (like divide-by-zero) is
  a reliable way to leak TRUE/FALSE out of a database, and the exact error
  syntax used (e.g. `TO_CHAR`, `FROM dual`) can also help fingerprint the
  underlying database engine.
