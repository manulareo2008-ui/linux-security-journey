# Lab Penetration Test Report

## Summary
I tested several entry points in my own practice labs and found three serious security failures.

The worst that could happen is that someone gets access to crucial information from many users, such as passwords and notes.

The first thing to fix is the failure that lets anyone enter any account without knowing the password.

## Findings

### SQL injection
Severity: Critical
The attacker does not need an account to execute the attack. If the attack works, the attacker can get the usernames and passwords of every user in the database.

Writeup: [01-sql-injection.md](01-sql-injection.md)

### Stored XSS
Severity: Critical
The attacker needs an account and a field that accepts HTML or JavaScript. If the attack works, the script runs in the browser of every user who visits the page. With that script running, the attacker can steal information stored inside the website, such as notes. I rated it Critical because it affects every user who opens the page: if 50 users visit it tomorrow, all 50 can have their information stolen.

Writeup: [02-stored-xss.md](02-stored-xss.md)

### IDOR
Severity: Critical
The attacker needs to be logged in. Because the server does not check who owns the data, the attacker can read information that belongs to other users. I rated it Critical because a script can change the ID in the URL very fast and leak a large amount of information in a short period of time.

Writeup: [03-idor.md](03-idor.md)

## Fix order
1. SQL injection: the attacker does not need to be logged in, and it affects everyone who has information in the database.
2. Stored XSS: the attacker needs to be logged in, but it affects everyone who accesses the website.
3. IDOR: the attacker also needs to be logged in. I put it third because, in my lab, it only lets the attacker read other users' notes, while Stored XSS can also change passwords, send emails and send personal information to the attacker, if the website allows it.
