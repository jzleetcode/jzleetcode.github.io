---
author: JZ
pubDatetime: 2026-12-10T19:29:44Z
modDatetime: 2026-12-10T19:29:44Z
title: System Design - How DNSSEC Validates DNS Answers
tags:
  - design-system
  - design-networking
  - design-security
description: "A practical walkthrough of DNSSEC signatures, the chain of trust from a resolver's trust anchor, authenticated denial of existence, and the limits of DNSSEC."
---

## Table of contents

- [The answer that looked right](#the-answer-that-looked-right)
- [Four records make the chain work](#four-records-make-the-chain-work)
- [Following a lookup from the root](#following-a-lookup-from-the-root)
- [When a name does not exist](#when-a-name-does-not-exist)
- [What the resolver tells its client](#what-the-resolver-tells-its-client)
- [What DNSSEC does not protect](#what-dnssec-does-not-protect)

## The answer that looked right

Suppose your laptop asks a recursive DNS resolver for the address of `shop.example.com`. The resolver eventually receives an answer such as `203.0.113.42`. Without DNSSEC, the resolver can check that the response matches the DNS protocol and came back in time, but a forged response might still look convincing. If the resolver accepts it, your browser connects to the wrong server.

DNSSEC adds digital signatures to DNS data. A validating resolver checks those signatures and follows a chain of keys from a trust anchor it already knows. The goal is to make sure an answer has not been changed and was published by the operator of the DNS zone that owns it.

The important distinction is that DNSSEC authenticates DNS data; it does not encrypt the lookup. The records and signatures can still be observed on the network.

## Four records make the chain work

DNSSEC uses a few record types to connect a name to cryptographic proof:

- **DNSKEY** publishes a zone's public key. The zone operator keeps the matching private key to sign data.
- **RRSIG** carries a signature over a resource record set (RRset), such as all the `A` records for one name. It also identifies the covered record type, signing key, algorithm, and signature validity period.
- **DS** is stored by a parent zone. It contains a digest of a child zone's DNSKEY, linking the parent's trust to that child key.
- **NSEC** or **NSEC3** can prove that a name or record type does not exist, so a negative answer can be authenticated too.

The signature covers an RRset rather than one answer line at a time. If an `A` RRset contains multiple IPv4 addresses, the resolver validates the set as a unit.

## Following a lookup from the root

A validating resolver starts with a **trust anchor**. Most public resolvers use a configured root-zone key as their starting point. They can now validate the root's DNSKEY records and use the root zone's signed delegation data to continue down the name tree.

For a name under `.com`, the resolver checks the signed DS record for `.com` in the root zone. It hashes the `.com` DNSKEY and compares that digest with the DS. If they match, the resolver can trust the `.com` key, use it to validate `.com`'s DNSKEY set, and continue to the next delegation. Each child zone is connected to its parent in the same way.

At `example.com`, the resolver validates the `A` RRset's RRSIG using a DNSKEY it has authenticated through that chain. If the key, digest, signature, algorithm, or validity time does not check out, the resolver cannot treat the answer as secure.

```text
 Recursive resolver                         DNS hierarchy
 (has root trust anchor)                          |
          |                                       |
          | validate root DNSKEY                  v
          |<------------------------------ Root zone
          |  signed DS for .com                    |
          |                                         |
          | validate .com DNSKEY                   v
          |<------------------------------- .com zone
          |  signed DS for example.com              |
          |                                         |
          | validate example.com DNSKEY            v
          |<------------------------- example.com zone
          |  A RRset + its RRSIG                    |
          |
          +-- return the address only after validation
```

The child publishes the public DNSKEY, while the parent publishes the DS digest that points to it. A mismatch breaks the chain. This design lets a resolver verify each delegation without having to contact one global signing authority for every domain.

Many operators separate keys used to sign the DNSKEY set from keys used to sign the zone's other RRsets. Those are often called the key-signing key (KSK) and zone-signing key (ZSK). That split is an operational choice that can make key rollover easier; DNSSEC validation itself can also work with one key.

## When a name does not exist

An unsigned `NXDOMAIN` response only says that the server claims the name is missing. A signed zone can provide proof of non-existence with NSEC or NSEC3 records and their RRSIGs. The resolver checks that proof just like it checks an ordinary answer.

NSEC records describe the next existing name in the zone's canonical ordering and which record types exist at a name. NSEC3 uses hashes of names instead, which makes it harder to enumerate every ordinary name in a zone. Both let a validator confirm a negative answer rather than blindly trusting it.

## What the resolver tells its client

A recursive resolver can classify results as **secure**, **insecure**, or **bogus**:

- A secure answer has a valid chain of signatures back to a trust anchor.
- An insecure answer comes from a delegation without DNSSEC protection. The resolver can return it, but cannot claim it was cryptographically authenticated.
- A bogus answer should fail validation. A validating resolver normally returns an error such as `SERVFAIL` instead of passing along data it could not authenticate.

DNS responses have an `AD` (Authenticated Data) flag that a validating resolver can set when it has validated the answer. A client should only rely on that flag when it trusts the resolver and the path to it. A stub resolver can request DNSSEC records with the `DO` bit, but asking for those records is not the same as validating them locally.

This creates an operational trade-off: broken signatures or an incorrect DS record can make a properly validating resolver reject a domain's answers. During a key rollover, the parent DS and child DNSKEY must overlap and be published in the right order. A mismatch can turn into user-visible lookup failures.

## What DNSSEC does not protect

DNSSEC provides data-origin authentication and integrity for signed DNS data. It does not:

- Hide the domain name being looked up. DNS over HTTPS (DoH) or DNS over TLS (DoT) can encrypt the connection to a resolver; DNSSEC and encrypted DNS solve different problems and can be used together.
- Guarantee that the published address is safe. If a zone operator signs an incorrect or malicious record, the signature proves that the signed data came from that zone, not that the data is harmless.
- Stop denial-of-service attacks against a resolver, authoritative server, or network.
- Replace HTTPS certificate validation. DNSSEC helps authenticate a DNS answer; TLS still authenticates the web server connection.

Think of DNSSEC as a tamper-evident seal on the directory entry. It helps the resolver detect a forged or changed entry, while encryption and application security handle other parts of the connection.

## References

1. [RFC 4033: DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)
2. [RFC 4034: Resource Records for DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034)
3. [RFC 4035: Protocol Modifications for DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4035)
4. [RFC 5155: DNS Security Hashed Authenticated Denial of Existence](https://www.rfc-editor.org/rfc/rfc5155)
5. [ICANN: What is DNSSEC and why is it important?](https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-05-en)
