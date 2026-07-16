# OWASP Top 10 Vulnerabilities — Research Task

**Cyber Security Internship Track — Week 1**
**Name:** Muhammad Hamza

---

## Introduction

Before starting this task I honestly only knew OWASP as "that list security people keep mentioning." Turns out it's basically the reference sheet the whole industry agrees on — a ranked list of the most common ways web apps get broken into, put together from real breach data submitted by security companies plus a survey of practitioners. It gets refreshed every few years so it stays relevant (the newest version is the 2025 release).

I picked 5 from the list to go deep on. Some I chose because I'd heard the names before and wanted to actually understand them, others because the real breach stories behind them were kind of wild once I started reading.

The five I went with:

1. Broken Access Control
2. Injection (specifically SQL Injection)
3. Cryptographic Failures
4. Security Misconfiguration
5. Authentication Failures

---

## 1. Broken Access Control

**In plain words:** every app has rules about who's allowed to see what. You can see your own bill, not your neighbor's. An admin can delete a user, a regular customer can't. "Broken access control" is just what happens when those rules aren't actually enforced properly somewhere in the code, so people end up able to reach stuff they shouldn't be able to. This is currently #1 on the OWASP list, and honestly after reading about it, it's not surprising — it's an easy mistake to make and a lot of apps get it wrong somewhere.

**How it gets exploited:** the easiest version to understand is called an IDOR (Insecure Direct Object Reference), which sounds fancy but really isn't. Say your bank statement loads at a URL like:

```
example.com/documents?id=1001
```

If the server never bothers to check "does this person actually own document 1001," then an attacker just types 1002, 1003, 1004... into the address bar and starts reading other people's documents. No hacking software, no special skills — just a browser and someone willing to try.

**Real breach:** In 2019 a security researcher stumbled onto around 885 million files sitting exposed on First American Financial Corp's website — mortgage records, bank account numbers, SSNs, wire transfer details, going back to 2003. Turns out you didn't even need to log in. If you had one link to a document, you could just change the number in the URL and pull up someone else's file. This had apparently been sitting like that since 2017 before anyone caught it.

**How to fix/prevent it:** check permissions on the server side, every single request, no exceptions — don't just hide a button in the UI and assume that's enough, because attackers don't use the UI, they just hit the URL directly. Also, don't use predictable numbered IDs for anything sensitive; use random/unguessable ones instead.

---

## 2. Injection (SQL Injection)

**In plain words:** this happens when an app takes something you typed — into a search bar, a login box, whatever — and just shoves it straight into a command sent to the database, without checking if you snuck in extra instructions along with your "input." SQL injection is the most famous flavor of this.

**How it gets exploited:** imagine a login checks credentials with something like this behind the scenes:

```sql
SELECT * FROM users WHERE username = 'INPUT' AND password = 'INPUT';
```

Now if someone types `' OR '1'='1` in the username box instead of an actual username, the query basically turns into "where username is blank OR 1 equals 1" — and since 1 always equals 1, that condition is always true, so the database can just hand back a valid account and let the attacker in without ever knowing a real password. Scarier versions of this let attackers pull an entire database or wipe tables.

**Real breach:** Equifax's 2017 breach (147 million people's data — SSNs, birthdates, addresses) gets brought up constantly in security courses, and while the actual entry point was an unpatched Apache Struts flaw rather than a textbook SQL injection form, it's the same root problem — untrusted input processed without proper validation, cascading into one of the worst breaches ever recorded. A cleaner, more "textbook" SQL injection case is the Heartland Payment Systems breach back in 2008, where attackers used SQL injection to get malware onto the network and ended up stealing over 130 million card numbers.

**How to fix/prevent it:** use parameterized queries / prepared statements instead of gluing user input directly into a SQL string. This makes the database treat whatever the user typed as pure data — never as a command — which basically kills this whole attack category.

---

## 3. Cryptographic Failures

**In plain words:** this one's less about a clever attack move and more about sensitive data — passwords, card numbers, health info — just not being protected properly, whether it's sitting in a database or traveling across the internet. If it's not encrypted right (or not encrypted at all), it's basically sitting there waiting for someone to grab it.

**How it gets exploited:** if a site sends your login details over plain HTTP instead of HTTPS, anyone on the same network — public wifi at a cafe, say — can grab that traffic with free tools and just read your password. Or, on the storage side, if a company hashes passwords with something weak (or doesn't hash them at all), the second their database leaks, attackers have working logins immediately, no cracking needed.

**Real breach:** Adobe, 2013, about 153 million accounts. What made it worse than a normal leak was that Adobe had used reversible encryption instead of proper one-way password hashing, and on top of that they stored unencrypted password *hints* right next to the encrypted passwords. A lot of people had basically written their real password as their own hint, so researchers were able to crack a huge chunk of the database just by comparing hints against the encrypted data patterns.

**How to fix/prevent it:** never store passwords in plain text or reversible encryption — use a proper slow, salted hashing algorithm made for passwords, like bcrypt or Argon2. And enforce HTTPS everywhere so data can't just be read off the wire.

---

## 4. Security Misconfiguration

**In plain words:** this is when the security features exist, but someone just set things up carelessly. Default admin password never changed, cloud storage left wide open to the public, servers spitting out detailed error messages that hand attackers a map of the internal system. Not clever hacking — just stuff nobody locked down.

**How it gets exploited:** attackers regularly just scan the internet looking for cloud storage buckets (like AWS S3) that got left publicly accessible by mistake. Company sets one up for internal files, forgets to restrict who can read it, and now anyone with the URL (often guessable from the company name) can browse and download the whole thing — no login, no password, nothing.

**Real breach:** back in 2017, a firm doing data work for the RNC left an Amazon S3 bucket open to the public, exposing personal info and political profiling data on close to 198 million American voters — names, addresses, birthdates. Nobody "hacked" anything here. A researcher scanning for open buckets literally just found it sitting there.

**How to fix/prevent it:** treat "secure by default" as a checklist step in every deployment — turn off features/ports you're not using, change default logins before anything goes live, and specifically review cloud storage permissions as a required step, not something that gets remembered later (or forgotten entirely).

---

## 5. Authentication Failures

**In plain words:** this is about weaknesses in how a system checks "yeah, this really is you." Weak password rules, no limit on login attempts, sloppy session handling, no multi-factor authentication. If the front door is weak, it honestly doesn't matter how good everything behind it is.

**How it gets exploited:** a common one is credential stuffing — attackers grab giant lists of username/password combos leaked from totally unrelated past breaches (these lists get traded around online constantly) and run them against a target's login page with bots. Because so many people reuse passwords across different sites, a decent chunk of those attempts actually work. If there's no rate limiting and no MFA, the bot can just keep trying thousands of times a minute.

**Real breach:** Dunkin' Donuts got hit with a credential stuffing attack in 2019 on their DD Perks rewards accounts — attackers used stolen credentials from other breaches, broke into thousands of accounts that had stored gift card balances, and then sold that access on hacking forums. The company later had to tighten up its security practices as part of a settlement with New York's Attorney General.

**How to fix/prevent it:** turn on multi-factor authentication wherever you can, and add rate limiting or increasing delays on failed logins so bots can't just hammer the login page at full speed.

---

## Personal Reflection

The thing that actually surprised me most was the RNC/security misconfiguration case — I kind of assumed big breaches always involved some genius-level hacking, but this one happened because a storage bucket's permission setting was just left open, and 198 million people's data was reachable by anyone who knew to look. No exploit, no malware, nothing clever — just a setting nobody checked. It made the whole topic feel less intimidating honestly, since it means a huge amount of real damage can be avoided just by being careful with configuration, not by needing to out-hack a hacker.
