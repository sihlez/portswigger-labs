# Lab 10 - SQL Injection: Blind with Conditional Errors

**Platform:** PortSwigger Web Security Academy
**Vulnerability:** Blind SQL Injection - Conditional Errors
**Goal:** Log in as administrator by extracting password via error / no-error signal

## Vulnerability
Parameter: TrackingId cookie
Results are NOT returned. App does NOT respond differently if query returns rows. ONLY signal: if SQL query causes an error, app returns a custom error message. If no error, page loads normally.

## Method
1. Confirmed injection - caused an error on purpose:
   TrackingId=xyz'  -> custom error (unbalanced quote)
   TrackingId=xyz   -> normal page (no error)

2. Built a TRUE/FALSE oracle using CASE + TO_CHAR(1/0):
   Trick: Dividing by zero causes an error in Oracle.
   If condition is TRUE, do 1/0 -> error -> custom error page.
   If condition is FALSE, do 1/1 -> no error -> normal page.

   Example - test if first character is 'a':
   xyz' || (SELECT CASE WHEN SUBSTRING(password,1,1)='a' THEN TO_CHAR(1/0) ELSE 'a' END FROM users WHERE username='administrator') || '

   Error = TRUE, No error = FALSE

3. Brute-forced password length:
   xyz' || (SELECT CASE WHEN LENGTH(password)>20 THEN TO_CHAR(1/0) ELSE 'a' END FROM users WHERE username='administrator') || '

   Adjusted until exact length found.

4. Brute-forced password character-by-character:
   For each position i, tested a-z, 0-9 with CASE / TO_CHAR(1/0) oracle.
   Used Burp Intruder to automate - error = correct character, no error = wrong character. Repeated for all positions to rebuild full password.

5. Logged in via /login as administrator with recovered password. Lab marked Solved.

## What I Learned
- Even with NO output and NO row-based difference, an error alone is enough as an oracle.
- CASE WHEN + 1/0 is the classic way to turn a condition into an error.
- Same blind logic as Lab 09, but the signal changes: error vs no-error, not Welcome back vs hidden.
- Cookies are still injection points even when the app looks normal.

## Impact
Full account takeover - attacker can extract administrator password using only error / no-error signals.

## Fix
1. Parameterized queries / prepared statements - never concatenate cookie values into SQL
2. Do not verify passwords in SQL - fetch user, compare hash in app code
3. Least privilege - web user should not read users table
4. Generic errors - do not return different behaviour on SQL error, log server-side only
5. Allow-list validation for TrackingId format
