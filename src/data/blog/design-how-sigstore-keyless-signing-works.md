---
author: JZ
pubDatetime: 2026-12-06T19:30:21Z
modDatetime: 2026-12-06T19:30:21Z
title: System Design - How Sigstore Keyless Signing Works
tags:
  - design-system
  - design-security
description: "How Sigstore and Cosign bind a container image digest to an OIDC identity using an ephemeral key, Fulcio certificate, and Rekor transparency log."
---

## Table of contents

## The image is ready. Who built it?

A CI job has built and pushed a container image. The deployment system can fetch it, but a registry name such as `ghcr.io/acme/ledger:v4` does not tell us who produced the image. The tag can also be moved to point at different bytes later.

Signing answers a narrower question: **does this exact artifact digest have a signature from an identity I trust?** Sigstore is an open-source signing system built around that idea. Its Cosign client can use a short-lived identity credential instead of requiring a team to keep a long-lived private signing key.

The digest matters. A container image tag is a human-friendly pointer; a digest such as `sha256:…` identifies the image content. Cosign signs a payload containing the image digest, so verification can reject a different image even if it uses the same tag.

## The parts of a keyless signature

| Piece                  | Job                                                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Cosign                 | Creates a temporary key pair, signs the artifact payload, and coordinates the other services.                        |
| OIDC identity provider | Authenticates a person or CI workload and issues an identity token.                                                  |
| Fulcio                 | Checks that token and issues a short-lived certificate that binds the temporary public key to the verified identity. |
| Rekor                  | Records signing material in a transparency log so others can audit when a signature was made.                        |
| OCI registry           | Stores the image and the signature material associated with it.                                                      |

“Keyless” does not mean cryptography without keys. Cosign creates a public/private key pair in memory for the signing operation. The important difference is that the private key is temporary: the signer does not need to distribute and protect a permanent signing key for every developer or CI job.

## One release, from build to deployment

Suppose a GitHub Actions workflow builds `ghcr.io/acme/ledger`. After pushing the image, the job can sign its digest:

```sh
cosign sign ghcr.io/acme/ledger@sha256:<image-digest>
```

The flow is:

```text
  GitHub Actions job                 Sigstore services                 OCI registry
         |                                  |                                |
         |-- request OIDC identity token ->|                                |
         |<-- token for workflow identity -|                                |
         |                                  |                                |
         |  Cosign creates a temporary key pair                             |
         |-- token + temporary public key -> Fulcio                         |
         |<-- short-lived identity certificate                              |
         |                                  |                                |
         |  Cosign signs a payload containing the image digest               |
         |-- signature, cert, and log entry -> Rekor                        |
         |<-- transparency-log evidence ---|                                |
         |------------------------------------------------ signature data ->|
         |                                  |                                |
         |                          deploy verifier fetches image + signature|
         |                          and checks digest, identity, and evidence |
```

First, the job gets an OIDC token from its identity provider. The token says who is running the workflow, for example which repository and workflow initiated it. Cosign generates an ephemeral key pair and sends Fulcio the public key and token. Fulcio validates the token and returns a short-lived certificate for that public key.

Cosign now signs a payload that includes the image digest. The signature proves possession of the temporary private key; the certificate lets a verifier connect its public key to the workflow identity. Cosign records the signing event in Rekor and stores the signature material alongside the image in the registry.

The diagram shows the main handoffs. Exact storage formats and whether log material is bundled with the signature depend on the Cosign and Sigstore versions. The trust decision stays the same: match the signature to the digest, validate the certificate chain and identity, and check the transparency evidence required by policy.

## Verification checks more than “a signature exists”

A deployment should name the signer it trusts. For a GitHub Actions release workflow, verification can pin both its certificate identity and its OIDC issuer:

```sh
cosign verify \
  --certificate-identity='https://github.com/acme/ledger/.github/workflows/release.yml@refs/heads/main' \
  --certificate-oidc-issuer='https://token.actions.githubusercontent.com' \
  ghcr.io/acme/ledger@sha256:<image-digest>
```

Cosign checks that the signature is valid for the image digest, that the certificate chains to a trusted Sigstore root, and that the identity and issuer match the supplied values. Rekor evidence can show that the signing event was entered in the log and let observers check the log's integrity.

The deployment pipeline must actually run this check, or enforce an equivalent policy, before starting the image. Publishing a signature alone does not stop an unsigned image from being deployed.

## What the signature does and does not promise

A valid signature says that the accepted identity signed a payload for these artifact bytes. It does not prove that the source code is safe, that the build is reproducible, or that the identity provider account was uncompromised. A separate provenance attestation can describe which source revision and build process produced the image; vulnerability scanning answers a different question.

Keyless signing reduces long-lived key management, but the temporary key and identity token still need protection while the workflow runs. A compromised release job could use them during that signing window. Verification policy should therefore be specific: trust the intended issuer and workflow identity, and deploy by digest rather than trusting a movable tag.

## Useful settings and operating choices

| Choice                  | Why it matters                                                                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Certificate identity    | Limits accepted signatures to a particular user, repository, or release workflow.                                                                       |
| OIDC issuer             | Separates identities from different providers, even when they use similar names.                                                                        |
| Image digest            | Identifies the exact image bytes being deployed.                                                                                                        |
| Sigstore trust roots    | Tell the verifier which Fulcio certificate authority and Rekor log keys to trust.                                                                       |
| Transparency-log policy | Determines whether a signature must have Rekor evidence. Disabling log upload removes the public audit record and should be a deliberate policy choice. |

The root of trust is also maintained as software: Sigstore uses The Update Framework (TUF) to distribute trusted Fulcio and Rekor metadata. A verifier must keep that trust material current and protect its own configuration.

## References

1. [Sigstore overview and keyless signing](https://docs.sigstore.dev/about/overview/)
2. [Cosign container signing](https://docs.sigstore.dev/cosign/signing/signing_with_containers/)
3. [Cosign signature verification](https://docs.sigstore.dev/cosign/verifying/verify/)
4. [Rekor transparency log overview](https://docs.sigstore.dev/logging/overview/)
5. [Sigstore security model](https://docs.sigstore.dev/about/security/)
