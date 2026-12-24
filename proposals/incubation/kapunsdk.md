---
layout: default
title: KapunSDK
parent: Incubation
grand_parent: Project Proposals
---

# Project Identifier

KapunSDK Project Proposal v0.1

# Sponsor(s)

- **Primary Sponsor:** Patrick Amrein, Lead Maintainer (Ubique Innovation AG) — [amrein@ubique.ch](mailto:amrein@ubique.ch), GitHub: [@ubamrein](https://github.com/ubamrein)
- **Supporting Sponsors:**
  - Alexey Lebedenko, Maintainer (Ubique Innovation AG) — [lebedenko@ubique.ch](mailto:lebedenko@ubique.ch), GitHub: [@lebedenko-ubique](https://github.com/lebedenko-ubique)
  - Fabian Aggeler, Maintainer (Ubique Innovation AG) — [aggeler@ubique.ch](mailto:aggeler@ubique.ch), GitHub: [@UBaggeler](https://github.com/UBaggeler)
  - Christopher Meier, Maintainer (Ubique Innovation AG) — [meier@ubique.ch](mailto:meier@ubique.ch), GitHub: [@Mawdie](https://github.com/Mawdie)

# Abstract

KapunSDK is a collection of independent, composable modules for building digital identity wallets, issuers, and verifiers. Implemented in Kotlin Multiplatform and Rust, it targets Android, iOS, JVM, and partially WASM. It supports the EUDI Wallet, ISO mDL, and Swiss trust ecosystems.

# Context

KapunSDK is an existing OpenWallet Foundation project with an established codebase, tagged releases published to Maven Central, and automated tests. It was proposed to the OpenWallet Foundation as a Growth project ([openwallet-foundation/project-proposals#80](https://github.com/openwallet-foundation/project-proposals/pull/80)) and is now proposed for transfer as part of the OpenWallet Foundation transition to LF Decentralized Trust. The code is currently developed in the [KapunSDK/kapun-sdk](https://github.com/KapunSDK/kapun-sdk) repository, which is managed by the OWF.

The project originated at Ubique as the Heidi SDK, which evolved out of the [SPRIND Funke EUDI Wallet Prototypes competition](https://www.sprind.org/en/actions/challenges/eudi-wallet-prototypes). It implements open protocols and credential formats used between wallets, issuers, and relying parties:
  - **Protocols and APIs:** OpenID for Verifiable Credential Issuance (OpenID4VCI), OpenID for Verifiable Presentations (OpenID4VP) with the Digital Credentials Query Language (DCQL), and the Digital Credentials API
  - **Credential Formats:** SD-JWT VC, ISO/IEC 18013-5 mdoc, W3C Verifiable Credentials, BBS, and Open Badges 3.0.

It has since been extended with research use cases such as BBS-based zero-knowledge proofs and ZK-JWT (SD-JWT with zero-knowledge presentation).

KapunSDK does not aim to be a wallet application or a hosted service. It is a library that wallet, issuer, and verifier implementers embed into their own applications.

# Dependent Projects

KapunSDK has no required dependency on another existing LF Decentralized Trust project and does not require changes to another LFDT codebase.

## Relationship to Other LFDT Identity Projects

Several identity projects are moving from the OpenWallet Foundation to LFDT. KapunSDK is complementary to them:

- **EUDIPLO** is self-hosted server middleware that issuers and relying parties call. KapunSDK is an embeddable library, primarily for mobile wallets and verifiers, and can also be used on the JVM.
- **Identity Common TypeScript** provides TypeScript libraries for the same standards. KapunSDK serves the Kotlin/Swift/JVM ecosystem.
- **Digital Credential Frameworks (ACA-Py, Credo, Bifold, …)** provide agent and wallet frameworks that support several credential ecosystems, including AnonCreds and DIDComm as well as OpenID4VC. KapunSDK is a Kotlin Multiplatform library for native Android, iOS, and JVM applications, focused on OpenID4VC, ISO mdoc, and the EUDI and Swiss profiles.
- **Multipaz** is the closest in scope: a Kotlin Multiplatform SDK for wallets, issuers, and verifiers. KapunSDK differs in:
  - a Rust core for cryptography and credential parsing, exposed to Kotlin Multiplatform through UniFFI;
  - zero-knowledge presentations based on BBS and ZK-JWT;
  - trust evaluation for the Swiss profile and OpenID Federation in addition to the EUDI profile;
  - OCA-based credential rendering, Typst-based PDF output, and Possum business-rule evaluation;
  - fine-grained modules that can be adopted individually (e.g. only DCQL or proximity, as swiyu does).

# Motivation

Building a wallet, issuer, or verifier for the emerging digital identity ecosystems requires implementing a large and fast-moving set of standards: multiple credential formats, issuance and presentation protocols, query languages, proximity flows, trust frameworks, and the underlying cryptography. These must work identically on Android, iOS, and backend platforms, and they must be secure and privacy-preserving by default. Re-implementing them per platform and per project is costly and error-prone, and it leads to subtle interoperability differences.

KapunSDK addresses this by providing a single, shared implementation of the identity stack with these properties:

- **Modular:** each capability (credential formats, DCQL, issuance, presentation, proximity, trust, visualization, …) is a separate module. Implementers pick only what they need and can replace individual modules.
- **Multiplatform:** core logic is written once in Rust and Kotlin Multiplatform and exposed to Android, iOS, JVM, and partially WASM, which keeps behavior consistent across platforms.
- **Multi-ecosystem:** it implements the profiles adopted by the EU Digital Identity Wallet, ISO mDL, and the Swiss e-ID ecosystem, as well as OpenID Federation-based trust.
- **Privacy-forward:** beyond selective disclosure, it includes research-grade support for zero-knowledge presentations (BBS, ZK-JWT). We hope to facilitate the adoption of these newer technologies by providing working proofs of concept and demonstrating how they fit into the digital identity ecosystem.
- **Both sides of the exchange:** the same modules support wallet, issuer, and verifier roles, including proximity (ISO/IEC 18013-5) presentation for both wallet and verifier.

The project is built with a focus on privacy and security and is actively developed in collaboration with developers, standards bodies, and academia.

With the OpenWallet Foundation's transition to LF Decentralized Trust, the maintainers want KapunSDK to have a long-term home that is neutral with respect to vendors and national deployments, so that implementers from different organizations and ecosystems can rely on it and contribute to it on equal terms.

# Status

**Proposed for Incubation.**

KapunSDK is an actively developed OpenWallet Foundation project. Its repository contains tagged releases (latest stable release v1.1.1), artifacts published to Maven Central under the `org.kapunsdk` group, CI/CD via GitHub Actions, a contribution guide, a security policy, a code of conduct, a technical charter, and an Apache License 2.0 license.

The initial maintainers are:

| Name | GitHub | Organization | Role |
| --- | --- | --- | --- |
| Patrick Amrein | [@ubamrein](https://github.com/ubamrein) | Ubique Innovation AG | Lead Maintainer |
| Alexey Lebedenko | [@lebedenko-ubique](https://github.com/lebedenko-ubique) | Ubique Innovation AG | Maintainer |
| Fabian Aggeler | [@UBaggeler](https://github.com/UBaggeler) | Ubique Innovation AG | Maintainer |
| Christopher Meier | [@Mawdie](https://github.com/Mawdie) | Ubique Innovation AG | Maintainer |

The maintainers request that the existing `KapunSDK` GitHub organization be reused, preserving commit history, issues, pull requests, and releases. The repository already enforces Signed-off-by (DCO) commits and follows governance practices from its time in the OpenWallet Foundation.

# Solution

## Scope

KapunSDK provides building blocks for wallets, issuers, and verifiers. Its modules are:

| Module | Purpose |
| --- | --- |
| `kapun-credential-core` | Shared credential models (credential, identity, issuer, key material, OCA bundle), claims pointers and JWK thumbprint |
| `kapun-credentials` | Umbrella module for backward compatibility; re-exports `kapun-credential-core` and all `kapun-dcql-*` format modules |
| `kapun-crypto` | JWT, JWS, JWE, and cryptographic helper functions |
| `kapun-dcql` (+ `-sdjwt`, `-mdoc`, `-w3c`, `-bbs`, `-openbadges`) | Digital Credentials Query Language, with per-format matchers |
| `kapun-issuance` | OpenID4VCI |
| `kapun-presentation` | OpenID4VP |
| `kapun-proximity` | ISO/IEC 18013-5 proximity presentation over BLE (GATT and L2CAP) and the Digital Credentials API, for wallet and verifier side |
| `kapun-trust` | Trust evaluation: EUDI profile, OpenID Federation, Swiss profile |
| `kapun-possum` | Business-rule evaluation over JSON data, based on Possum, a JsonLogic-compatible expression language with a readable syntax |
| `kapun-visualization` | OCA-based credential rendering |
| `kapun-pdf` | PDF rendering based on Typst |
| `kapun-util` | Logging, randomness, locale matching, network config, platform abstractions |
| `kapun-wallet` | High-level wallet SDK combining the modules above |

User interfaces, credential storage policy, backend business logic, and application-specific decisions remain in the integrating application.

## Architecture

Security- and performance-critical logic (cryptography, credential parsing and verification, ZKP) is implemented in Rust crates and exposed to Kotlin Multiplatform via UniFFI. Kotlin Multiplatform modules provide the protocol flows and the public API for Android, iOS, and JVM. iOS consumers use the generated Swift/Objective-C framework. Modules depend on each other only through narrow interfaces, so integrators can adopt a single module (e.g. DCQL or proximity) without taking the full wallet SDK.

## Security and Privacy

KapunSDK is built with a focus on privacy and security. It supports selective disclosure across all credential formats and zero-knowledge presentation via BBS and ZK-JWT, which minimize the data shared with relying parties. Implementing parsing and cryptography in Rust provides memory safety for the code that handles untrusted input.

KapunSDK supports hardware-backed keys: on Android it uses Android Keystore/StrongBox where the device provides it; on iOS the host application supplies a signer backed by the Secure Enclave.

The repository includes a public [security policy](https://github.com/KapunSDK/kapun-sdk/blob/main/SECURITY.md) for private vulnerability disclosure. Kotlin lint checks run in CI, and Dependabot keeps the GitHub Actions dependencies up to date.

## Interoperability and Testing

KapunSDK is integrated in the Heidi wallet and the Heidi platform, where interoperability is tested regularly, including with the OpenID Foundation conformance suites for OpenID4VCI and OpenID4VP.

The project maintains automated Rust and Kotlin tests. CI builds the Android, iOS, and JVM targets and runs lint checks on every push. Semantically versioned releases are produced through GitHub Actions and published to Maven Central.

## Adoption, Applications, and Use Cases

KapunSDK is used in production applications, including the Swiss national e-ID wallet ecosystem.

| Organization or project | Type of use | Public evidence or contact |
| --- | --- | --- |
| Heidi | Production: uses KapunSDK for all wallet, issuer, and verifier use cases | [heidi-universe.ch](https://heidi-universe.ch/en/index.html) |
| swiyu (Swiss Confederation) | Production: uses `kapun-proximity`, `kapun-presentation`, `kapun-dcql`, `kapun-credentials`, and `kapun-crypto` in its wallet implementation | [swiyu-wallet-shared-kmp](https://github.com/swiyu-admin-ch/swiyu-wallet-shared-kmp) |
| Swisscom | Sandbox: uses KapunSDK for credential validation | [LFDT case study](https://www.lfdecentralizedtrust.org/case-studies/the-other-side-of-the-counter-how-swisscom-makes-digital-identity-verification-enterprise-ready) |

Additional references are available on request.

## License and Trademarks

The KapunSDK codebase is licensed under the [Apache License 2.0](https://github.com/KapunSDK/kapun-sdk/blob/main/LICENSE). Dependencies are declared in [`Cargo.toml`](https://github.com/KapunSDK/kapun-sdk/blob/main/Cargo.toml) for Rust and in [`libs.versions.toml`](https://github.com/KapunSDK/kapun-sdk/blob/main/gradle/libs.versions.toml) for Kotlin. They are predominantly Apache 2.0 or MIT licensed; some use other licenses, such as BSD or MPL 2.0. Several supporting Rust crates are maintained in the [heidiverse](https://github.com/heidiverse) GitHub organization and consumed as Git dependencies.

The KapunSDK name is used as a project identifier; its continued use or transfer will follow applicable Linux Foundation and LFDT trademark review.

# Effort and Resources

KapunSDK is actively developed and maintained by Ubique Innovation AG, with additional contributions from the digital identity community (see the [GitHub contributors graph](https://github.com/KapunSDK/kapun-sdk/graphs/contributors)). The sponsors and current maintainers are committed to continuing technical leadership, review, releases, documentation, and community support during and after the transition.

## Contributor Base and Community Growth

All initial maintainers are currently from Ubique Innovation AG. A principal objective of joining LFDT is to grow an organizationally diverse contributor and maintainer base, starting with the organizations that already depend on KapunSDK.

The transition plan is:

1. Complete LFDT TAC proposal review and confirm repository transfer checklist.
2. Transfer the `KapunSDK` GitHub organization and associated project resources under the process agreed with LFDT.
3. Preserve release continuity, Maven Central publishing, documentation, issue history, and contributor attribution during migration.
4. Align governance, security, release, and reporting practices with LFDT requirements.

# How To

## Use the Published SDK

Released artifacts are available from Maven Central. Add `mavenCentral()` to your repositories and depend on the module you need:

```kotlin
dependencies {
    implementation("org.kapunsdk:kapun-wallet:1.1.1")
}
```

## Build and Run the Sample Apps

Prerequisites: JDK 17 or newer, the Rust toolchain, Android Studio for Android, and Xcode 16 or newer for iOS.

```shell
git clone https://github.com/KapunSDK/kapun-sdk.git
cd kapun-sdk
./gradlew :examples:android-wallet:installDebug
./gradlew :examples:android-verifier:installDebug
```

For iOS, open `sample-ios-kapun.xcodeproj` in Xcode and run the `sample-ios-kapun` target (iOS 18.1 or newer).

With the required wallet and backend configuration in place, you can issue a credential into the sample wallet via OpenID4VCI and present it to the sample verifier via OpenID4VP or BLE proximity.

# References

- [KapunSDK source repository](https://github.com/KapunSDK/kapun-sdk)
- [KapunSDK releases](https://github.com/KapunSDK/kapun-sdk/releases)
- [KapunSDK security policy](https://github.com/KapunSDK/kapun-sdk/blob/main/SECURITY.md)
- [KapunSDK contribution guide](https://github.com/KapunSDK/kapun-sdk/blob/main/CONTRIBUTING.md)
- [OpenWallet Foundation proposal (PR #80)](https://github.com/openwallet-foundation/project-proposals/pull/80)
- [SPRIND Funke EUDI Wallet Prototypes](https://www.sprind.org/en/actions/challenges/eudi-wallet-prototypes)
- [OpenID4VCI](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html), [OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html), [ISO/IEC 18013-5](https://www.iso.org/standard/69084.html), [SD-JWT VC](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/), [Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0/)
- [LFDT project lifecycle](https://lf-decentralized-trust.github.io/governance/governing-documents/project-lifecycle/)
- [LFDT project proposal process](https://lf-decentralized-trust.github.io/project-proposals/)

# Closure

KapunSDK will be considered successful within LFDT when it provides a sustainably governed, interoperable, and production-capable SDK for wallets, issuers, and verifiers. Progress will be measured by:

- Continued versioned releases with automated build, test, and release processes.
- Maintained compatibility with the stable versions of the supported protocols and credential formats.
- Repeatable interoperability with independent wallet, issuer, and verifier implementations.
- Publicly referenceable production or pilot deployments.
- Meeting LFDT security, OpenSSF Best Practices / Scorecard, DCO, and CI/CD standards.
- Active maintainers and contributors from multiple independent organizations.
