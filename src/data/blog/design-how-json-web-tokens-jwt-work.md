---
author: JZ
pubDatetime: 2026-12-08T18:00:00Z
modDatetime: 2026-12-08T18:00:00Z
title: System Design - How JSON Web Tokens (JWT) Work
tags:
  - design-system
  - design-security
description: "How JSON Web Tokens work: header, payload, and signature, HS256 vs RS256, JWKS key rotation, validation steps, expiry and refresh tokens, and common mistakes."
---

## Table of contents

## Context

Imagine you just joined a team that runs twenty microservices. A user logs in once at the auth service. A minute later, that user's phone calls the orders service, which calls the payments service. How does payments know who the user is?

The old answer was a **session ID**: a random string stored in a cookie. Every service had to look it up in a shared session store (Redis, a database). That works, but now every request across every service depends on one lookup service.

A **JSON Web Token** (JWT, said "jot", [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)) flips the idea. Instead of a pointer to the data, the token _carries_ the data, and it is **signed** so that nobody can change it. Any service that has the right key can check the token on its own, with no network call.

```
  Session ID model                       JWT model

  client --sid=8f3a--> service           client --eyJ...--> service
                         |                                    |
                         v                                    v
                    session store                      verify signature
                    (lookup every call)                locally with key
```

## Three Parts and Two Dots

A JWT is three Base64URL strings joined with dots:

```
  eyJhbGciOiJSUzI1NiIsImtpZCI6ImsxIn0 . eyJzdWIiOiJ1MTIzIiwiZXhwIjoxNzY1MjE... . Qm9i...sig
  \_______________ header ___________/   \______________ payload ___________/   \_ signature _/
```

1. **Header** — which algorithm signed it, and which key:

   ```json
   { "alg": "RS256", "typ": "JWT", "kid": "k1" }
   ```

2. **Payload** — the **claims**, i.e., facts about the user:

   ```json
   {
     "iss": "https://auth.example.com",
     "sub": "u123",
     "aud": "orders-api",
     "iat": 1765210000,
     "exp": 1765210900,
     "scope": "orders:read"
   }
   ```

   `iss` (issuer), `sub` (subject), `aud` (audience), `iat` (issued at), `exp` (expires), and `nbf` (not before) are registered names from the RFC. Everything else is up to you.

3. **Signature** — computed over the first two parts:

   ```
   signature = Sign(key, base64url(header) + "." + base64url(payload))
   ```

Important: Base64URL is **encoding, not encryption**. Anyone who has the token can read the payload (paste one into a decoder and see). The signature protects against _changes_, not against _reading_. Never put passwords or secrets in the payload. If you truly need secrecy, you use JWE ([RFC 7516](https://datatracker.ietf.org/doc/html/rfc7516)), the encrypted cousin.

## Signing: Shared Secret vs Key Pair

There are two common families of algorithms ([RFC 7518](https://datatracker.ietf.org/doc/html/rfc7518)):

| Algorithm | Key type                         | Who can sign                | Who can verify             |
| --------- | -------------------------------- | --------------------------- | -------------------------- |
| HS256     | one shared secret (HMAC-SHA256)  | anyone with the secret      | anyone with the secret     |
| RS256     | RSA private / public key         | only the private key holder | anyone with the public key |
| ES256     | ECDSA P-256 private / public key | only the private key holder | anyone with the public key |

With HS256, every service that verifies tokens can also _forge_ them, because it holds the same secret. That is fine for one app talking to itself. With twenty services, you want RS256 or ES256: the auth service keeps the private key, and everyone else only gets the public key.

## The Story of One Request

```
  User        Auth Service              Orders API                 JWKS endpoint
   |  login        |                         |                            |
   |-------------->| check password          |                            |
   |               | sign JWT with private   |                            |
   |<--- JWT ------| key "k1"                |                            |
   |                                         |                            |
   |-- GET /orders  Authorization: Bearer JWT -->                         |
   |                                         | read header: kid = k1      |
   |                                         | k1 in cache? no            |
   |                                         |---- GET /.well-known/jwks.json -->
   |                                         |<--- { keys: [k1, k0] } ----|
   |                                         | verify signature           |
   |                                         | check exp, iss, aud        |
   |<----------- 200 orders -----------------|                            |
```

The **JWKS** (JSON Web Key Set, [RFC 7517](https://datatracker.ietf.org/doc/html/rfc7517)) is just a public URL listing the current public keys. The `kid` header tells the verifier which one to use. This makes **key rotation** painless:

```
  day 0:  JWKS = [k0]          sign with k0
  day 1:  JWKS = [k0, k1]      publish k1 first, still sign with k0
  day 2:  JWKS = [k0, k1]      start signing with k1
  day 3:  JWKS = [k1]          remove k0 after old tokens expire
```

Verifiers cache the JWKS and refetch when they see an unknown `kid`.

## Validation Checklist

A verifier must do _all_ of these, in roughly this order:

1. Split into three parts; Base64URL-decode header and payload.
2. **Pin the algorithm.** Only accept algorithms you expect (e.g., `RS256`). Do not trust `alg` blindly.
3. Find the key by `kid`, then verify the signature.
4. Check `exp` (expired?) and `nbf` (too early?), allowing a small clock skew like 30–60 seconds.
5. Check `iss` equals your auth server.
6. Check `aud` contains _your_ service. A token meant for `payments-api` must not work on `orders-api`.
7. Only now trust the claims (`sub`, `scope`, ...).

## Famous Mistakes

- **`alg: none`.** Early libraries accepted unsigned tokens if the header said `"alg": "none"`. Fix: an explicit allow-list of algorithms.
- **RS256 → HS256 confusion.** An attacker changes `alg` to `HS256` and signs with the server's _public_ key as the HMAC secret. A naive library uses the public key bytes as the secret and the signature checks out. Fix: bind each key to one algorithm.
- **Skipping `aud`.** Tokens leak sideways between services.
- **Long-lived tokens.** A stolen 30-day JWT works for 30 days.
- **Storing in `localStorage`.** Any XSS can read it. An `HttpOnly`, `Secure`, `SameSite` cookie is safer for browsers.

## The Revocation Problem and Refresh Tokens

The biggest strength of a JWT — no lookup — is also its weakness: you cannot easily "log out" a token. The server does not keep a list, so a valid signature stays valid until `exp`.

The common fix is two tokens:

```
  access token  : JWT, short life (5-15 min), sent on every API call
  refresh token : opaque random string, long life, stored server-side,
                  only sent to the auth service

     access expires
          |
  client --refresh token--> auth service --(check DB, not revoked?)--> new access JWT
```

To revoke a user, you delete their refresh token. Within a few minutes their access token expires and they are out. If you need instant revocation, add a small deny-list keyed by the `jti` (JWT ID) claim, accepting that you are back to a lookup for that case.

## When Not to Use JWTs

- A single monolith with a session store already: a session cookie is simpler and revocable.
- You need to put a lot of data in it: tokens ride on every request; keep them small (under ~1 KB).
- You need instant revocation everywhere: opaque tokens plus introspection ([RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662)) may fit better.

## Summary

- A JWT is `header.payload.signature`, Base64URL-encoded and **readable by anyone**.
- The signature makes it **tamper-proof**, so services can verify locally.
- Prefer asymmetric keys (RS256/ES256) with a **JWKS** and `kid` for rotation.
- Always pin `alg` and check `exp`, `iss`, and `aud`.
- Keep access tokens short-lived and use refresh tokens for long sessions.

## References

- [RFC 7519 — JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519)
- [RFC 7515 — JSON Web Signature](https://datatracker.ietf.org/doc/html/rfc7515)
- [RFC 7517 — JSON Web Key](https://datatracker.ietf.org/doc/html/rfc7517)
- [RFC 7518 — JSON Web Algorithms](https://datatracker.ietf.org/doc/html/rfc7518)
- [RFC 8725 — JWT Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [Auth0 — Critical vulnerabilities in JSON Web Token libraries](https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/)
- [jwt.io — Introduction to JSON Web Tokens](https://jwt.io/introduction)
