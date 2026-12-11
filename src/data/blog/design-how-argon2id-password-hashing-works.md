---
author: JZ
pubDatetime: 2026-12-11T19:30:00Z
modDatetime: 2026-12-11T19:30:00Z
title: System Design - How Argon2id Protects Stored Passwords
tags:
  - design-system
  - design-security
description: "A beginner-friendly guide to Argon2id password hashing: salts, memory and time costs, verification, and choosing parameters without writing cryptography yourself."
---

## Table of contents

## A stolen password database changes the problem

A web application should not keep a user's password so it can read it later. It should keep a value that lets it check a future login attempt without revealing the original password.

That distinction matters after a database leak. An attacker can copy the stored password records and try guesses on their own machines. Login rate limits on the real website do not slow those offline guesses. A password hashing function raises the cost of checking each guess.

A fast general-purpose hash such as SHA-256 is a poor choice for password storage. It is designed to compute quickly, which is useful for files and signatures but also lets an attacker test guesses quickly. Argon2id is designed to make each guess deliberately expensive in both memory and time.

## A salt makes each stored record different

When a user creates a password, the application gives that password a random **salt** and passes both values to Argon2id. The output depends on the password, the salt, and the chosen cost parameters.

```text
registration
  password + unique random salt + Argon2id parameters
                    |
                    v
                  Argon2id
                    |
                    v
       encoded record stored in database

login
  submitted password + saved salt + saved parameters
                    |
                    v
                  Argon2id
                    |
                    v
            compare with saved output
```

A salt is not a secret. It is stored with the result so the application can verify a login later. Its job is to make identical passwords produce different records and to prevent one precomputed guess from matching many users at once. [RFC 9106 recommends a unique 16-byte salt for each password](https://www.rfc-editor.org/rfc/rfc9106.html#section-3.1).

The saved record also needs the algorithm name, version, parameters, salt, and output. Libraries commonly encode those pieces together, for example:

```text
$argon2id$v=19$m=...,t=...,p=...$<salt>$<output>
```

The numbers are deployment choices, not a password or secret key. Keeping them beside the result lets a verifier use the same settings that created it and gives the application a path to stronger settings later.

## Memory makes every guess costly

Argon2id fills a memory area with blocks, then reads and updates those blocks over one or more passes. A password guess must pay that memory and computation cost before it produces a result. The work is divided into **lanes**, which can use multiple processing units.

This does not make a weak password impossible to guess. It makes each guess more expensive, especially when an attacker tries to run many guesses in parallel on hardware with limited memory. The goal is to make a large offline guessing job take more time and resources.

Argon2 has three main parameters:

| Parameter | Meaning                                                                                                                        |
| --------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `m`       | Memory used, measured in kibibytes.                                                                                            |
| `t`       | Number of passes over the memory. Increasing it adds work.                                                                     |
| `p`       | Degree of parallelism, expressed as lanes. It controls how work can be split; it does not multiply the total memory by itself. |

The `id` in Argon2id combines two access patterns. For the first half of its first pass it uses Argon2i's data-independent memory access, which helps reduce timing side channels. For the rest it uses Argon2d's data-dependent access, which helps defend against time-memory trade-offs. [The RFC describes this construction](https://www.rfc-editor.org/rfc/rfc9106.html#section-1).

## Verification repeats the same work

At login, the application reads the stored parameters and salt, runs Argon2id on the submitted password, then compares the new output with the saved output. The application never decrypts the record because password hashing is one-way.

```text
saved record: argon2id + version + m,t,p + salt + expected output
submitted password ------------------------------------+
                                                       |
                           Argon2id(password, salt, m,t,p)
                                                       |
                                            compare outputs
```

Use a well-maintained password-hashing library for both creation and verification. The library should parse the encoded record and perform a constant-time comparison. Do not hand-build Argon2 or replace it with a fast hash and a salt.

## Pick costs for the service that will run them

Higher costs make offline guessing more expensive, but they also make every legitimate login consume more server resources. Tune parameters against production-like hardware and expected concurrent logins. Protect the login endpoint with rate limits and resource controls so an attacker cannot use expensive verification to exhaust the service.

Guidance varies with the available memory and workload. [OWASP's Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#argon2id) gives a minimum Argon2id configuration of `m=19456` KiB, `t=2`, and `p=1`. [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html#section-4) gives two recommended profiles: a higher-memory option using 2 GiB with one pass and four lanes, and a lower-memory option using 64 MiB with three passes and four lanes. These are starting points from different guidance, not universal settings for every login service.

Store the parameters with each hash. When a user successfully logs in with an older record, the application can verify it using its saved settings and then create a stronger record with the current policy. This upgrades active accounts without needing to recover anyone's plaintext password.

## What Argon2id does not replace

Argon2id protects stored password records if an attacker obtains the database. It does not make a common or reused password strong, protect a password sent over an insecure connection, or prevent credential stuffing with passwords stolen elsewhere. Use it as one part of an authentication system, alongside transport security, sensible login controls, and a safe password reset flow.

The practical rule is simple: use Argon2id through a trusted library, save its encoded result, tune its cost for your service, and rehash after successful logins when your policy gets stronger.

## References

1. [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106.html), especially Sections 1, 3.1, and 4.
2. [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), including Argon2id parameters and work-factor upgrade guidance.
3. [The Argon2 memory-hard function](https://www.password-hashing.net/argon2-specs.pdf), the specification submitted to the Password Hashing Competition.
