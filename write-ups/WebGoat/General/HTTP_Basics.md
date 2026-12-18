# OWASP WebGoat: HTTP Basics

**Platform:** OWASP WebGoat | **Difficulty:** Easy | **Category:** Web Application Security / HTTP Fundamentals

## Overview

The **HTTP Basics** module introduces how browsers and servers exchange data over HTTP. Across its tasks, the goal is to observe standard `POST` form submissions, exploit client-side hidden field trust, craft custom HTTP `PUT` requests outside the browser using a stolen/extracted `JSESSIONID` cookie, and harden the underlying Java Spring Boot endpoints against client-side tampering and token replay.

## Tools used

- Browser Developer Tools (to inspect network traffic and extract the `JSESSIONID` session cookie)
- Burp Suite Community Edition (to inspect outgoing form parameters)
- `curl` (to send custom HTTP `PUT` and `POST` requests from the command line)
- Git & Maven (`./mvnw`) (to patch, build, and verify source code fixes on a GitHub fork)

## Walkthrough

### 1. Basic Request & Response Flow (`/HttpBasics/attack1`)

Submitting a name in the input box triggers a standard `POST` request to `/WebGoat/HttpBasics/attack1` with the `person` parameter, and the server returns the reversed string.

### 2. Client-Side Hidden Field Tampering (`/HttpBasics/attack2`)

The second task asks for the HTTP method used (`POST`) alongside a `magic_answer`. Inspecting the outgoing `POST /WebGoat/HttpBasics/attack2` request revealed three parameters:

```text
answer=POST&magic_answer=1&magic_num=42
```

Because `HttpBasicsForm.java` trusted the client-submitted `magic_num` field and simply checked `magic_answer.equals(magic_num)`, matching the two values solved the challenge.

### 3. Crafting External Requests (`/HttpBasics/external`)

The third task required sending a custom request outside the browser UI to `/WebGoat/HttpBasics/external` with specific headers, a JSON payload, and an active `JSESSIONID` session cookie extracted from Browser DevTools:

```bash
curl -X PUT "http://localhost:8080/WebGoat/HttpBasics/external" \
  -H "User-Agent: Attacker" \
  -H "Content-Type: application/json" \
  -H "Cookie: JSESSIONID=<YOUR_JSESSIONID>" \
  -d '{"external": true}'
```

The endpoint returned a JSON response containing `secret_code`, which was then submitted to `/WebGoat/HttpBasics/externalcheck` to complete the lesson.

## Key takeaways

- **Never trust client-controlled inputs:** Hidden form fields (`magic_num`) and `User-Agent` headers can be trivially inspected and forged using browser DevTools, proxies, or `curl`.
- **Weak randomness and reusable tokens enable prediction and replay:** Using `java.util.Random` instead of `SecureRandom`, or leaving session tokens valid after verification, exposes endpoints to prediction and replay attacks.

## How to defend against this (Source Code Remediation)

To remediate these flaws in the WebGoat fork (`TechRebel123/Tech-WebGoat` on branch `fix/http-basics-proxies`), two server-side patches were applied and verified:

1. **Server-Side Challenge State (`HttpBasicsForm.java`):** Replaced client-trusted `magic_num` comparisons with a server-generated `SecureRandom` challenge stored in `LessonSession` and cleared immediately upon verification.
2. **Cryptographic Tokens & Replay Prevention (`HttpBasicsExternal.java`):** Replaced `java.util.Random` with 16-byte `SecureRandom` hex tokens, removed reliance on the spoofable `User-Agent: Attacker` header, enforced constant-time comparison (`MessageDigest.isEqual`), and invalidated the stored secret after a single check.

## Resources I used

- OWASP WebGoat Official Repository (`WebGoat/WebGoat`)
- `curl` manual and Spring Framework `LessonSession` documentation
