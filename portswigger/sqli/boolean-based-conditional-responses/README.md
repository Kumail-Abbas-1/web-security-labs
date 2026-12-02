# Blind SQL injection with conditional responses

**Platform:** PortSwigger Web Security Academy
**Vulnerability:** Blind SQL injection (boolean-based)
**Goal:** Extract the administrator's password without any direct data in the response


## Approach

1. The `TrackingId` cookie is reflected in a "Welcome back" message when it
   matches a tracking record, and its value goes straight into a SQL query
   on the server. Injecting a single quote confirmed the query breaks,
   proving the injection point.
2. Used a boolean condition (`AND LENGTH(...) = i`) and looped through
   possible lengths. When the condition is true, the page shows
   "Welcome back!"; when false, it doesn't. That single difference is
   enough to find the exact password length.
3. Once the length was known, used `SUBSTRING(...) = 'char'` one position
   at a time, trying each candidate character and checking for the same
   "Welcome back!" signal, to reconstruct the password character by
   character.

## How the script works

- `get_length()` tries lengths 1 to 100, sending one request per guess
  until the true condition is found.
- `get_data(length)` then loops over every position in the password and
  every candidate character, stopping at the first one that returns
  "Welcome back!".

## Usage

```bash
pip install requests
python solve.py
```

## What I learned

- In boolean-based blind SQLi, the response **content** itself is the
  oracle — there's no error message or timing involved, just a visible
  difference between a true and a false condition.
- Any part of a request that the app reflects back or uses in a database
  lookup (even something like a tracking cookie) is worth testing for
  injection.
