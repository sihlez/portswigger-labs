# Lab 3: Username enumeration via response timing

## Vulnerability
Valid username takes longer to respond when a long password is sent, because server hashes the password only if user exists.

## Method
1. Sent long password for each username, measured response time
2. Found valid username `acceso` with consistently higher response time
3. Brute-forced password list for `acceso` using `bruteforce.py`

## Result
Username: `acceso`
Password found: `159753`
Response length: 3298
Status code: 200
Successfully logged in! Lab solved!

## Fix
Use constant-time password comparison. Return same response time for valid and invalid users. Use generic error message.