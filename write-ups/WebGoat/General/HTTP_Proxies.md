# OWASP WebGoat: HTTP Proxies

**Platform:** OWASP WebGoat | **Difficulty:** Easy | **Category:** Web Application Security / HTTP Fundamentals

## Overview

The **HTTP Proxies** module demonstrates how an intercepting proxy sits between a browser and a web server to capture, inspect, and modify HTTP traffic in flight. The goal is to intercept a `POST` form submission, alter the HTTP method, headers, and parameters to bypass server-side assumptions, and then patch the vulnerable Java Spring Boot controller.

## Tools used

- Burp Suite Community Edition (to intercept, modify, and forward HTTP requests)
- Browser Developer Tools / FoxyProxy (to route localhost traffic through Burp Suite on port `8081`)
- `curl` (to verify endpoint hardening after patching)
- Git & Maven (`./mvnw`) (to patch, build, and verify source code fixes on a GitHub fork)

## Walkthrough

### 1. Configuring the Intercepting Proxy

Because WebGoat was already bound to port `8080`, Burp Suite's proxy listener was reconfigured to `127.0.0.1:8081` and browser traffic was routed through port `8081`.

### 2. Intercepting & Modifying the Request (`/HttpProxies/intercept-request`)

Submitting the lesson form generated a `POST` request to `/WebGoat/HttpProxies/intercept-request` with `changeMe=doesn't really matter` in the body. Using Burp Repeater, the request was modified to satisfy the server's hidden conditions:

1. Changed the request method from `POST` to `GET` and moved the parameter into the query string as `changeMe=Requests+are+tampered+easily`.
2. Added the custom header `x-request-intercepted: true`.
3. Removed the original `POST` body and `Content-Length` header.

Forwarding the modified `GET` request completed the HTTP Proxies lesson.

## Key takeaways

- **HTTP methods are not access controls:** Switching a request between `POST` and `GET` takes seconds in a proxy; servers must explicitly enforce allowed HTTP verbs.
- **Custom headers provide zero security:** Headers like `x-request-intercepted` can be injected or altered freely by any client or proxy and must never be trusted for authorization or state validation.

## How to defend against this (Source Code Remediation)

To remediate this flaw in the WebGoat fork (`TechRebel123/Tech-WebGoat` on branch `fix/http-basics-proxies`), `HttpBasicsInterceptRequest.java` was patched and verified:

1. **Strict HTTP Method Enforcement:** Replaced `@RequestMapping(method = {RequestMethod.POST, RequestMethod.GET})` with `@PostMapping`, causing `GET` tampering attempts to fail with `405 Method Not Allowed`.
2. **Removed Custom Header Trust & Added Allowlisting:** Removed checks on the spoofable `x-request-intercepted` header and validated `changeMe` against a strict server-side allowlist.

## Resources I used

- OWASP WebGoat Official Repository (`WebGoat/WebGoat`)
- PortSwigger Burp Suite Proxy & Repeater Documentation
