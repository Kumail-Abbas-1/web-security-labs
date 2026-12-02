# Blind SQL injection with time delays

**Platform:** PortSwigger Web Security Academy
**Vulnerability:** Blind SQL injection (time-based)
**Database:** PostgreSQL
**Goal:** Extract the administrator's password using response timing as the oracle


## Approach

1. The `TrackingId` cookie value is concatenated directly into a SQL query,
   confirmed by injecting `'||...||'` to break out of the string literal.
2. Unlike the boolean-based and error-based labs, this app gives no visible
   difference in its response — no text change, no error. So instead, the
   payload uses `CASE WHEN <condition> THEN pg_sleep(2) ELSE pg_sleep(0) END`:
   if the condition is true, the database sleeps for 2 seconds before
   responding; if false, it responds immediately.
3. Measured `response.elapsed.total_seconds()` to tell TRUE from FALSE —
   a delay over 2 seconds means the condition held.
4. Looped through possible lengths first (`LENGTH(...) = i`), then through
   each position and candidate character with `SUBSTR(...) = 'char'`,
   using the same timing check at every step.

## How the script works

- `get_length()` tries lengths 1 to 100, sending one request per guess and
  checking the elapsed response time until a delay confirms the length.
- `get_data(length)` loops over every position in the password and every
  candidate character, stopping at the first one that triggers the delay.

## Usage

```bash
pip install requests
python solve.py
```

## Note

This is the slowest of the three techniques — every single request, true
or false, still takes time (either waiting for `pg_sleep(2)` or waiting for
the server's normal response time), so dumping a full password can take a
few minutes. In a real engagement this is usually the last resort, used
only when there's no other observable difference between true and false.

## What I learned

- Time-based blind SQLi is for when there's genuinely no other signal to
  read — no reflected text, no distinct error, nothing. Timing is the
  least reliable channel (network jitter can cause false positives) but
  it works even against a completely silent application.
- `pg_sleep()` is PostgreSQL-specific syntax, so successfully using it is
  also a way to fingerprint the database engine.
