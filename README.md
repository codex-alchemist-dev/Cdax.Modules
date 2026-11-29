# Cdax.Modules

Catalogue of the CDAX module repositories. Each module is a git submodule under `modules/`.

Clone with submodules: `git clone --recurse-submodules https://github.com/codex-alchemist-dev/Cdax.Modules.git`

| Module | Repository | Description | Status |
|---|---|---|---|
| `Cdax.Core` | [Cdax.Core](https://github.com/codex-alchemist-dev/Cdax.Core) | Kernel: Principal, PrincipalAction and Scope types, module manifest with Family and DataAuthority, dependency ordering and impact reports, hybrid logical clocks, Microsoft.Extensions hosting adapter (namespace `Cdax.Core`; net10 and net11; net12 advisory) | v0.1.0 at 1133d2c (tag pending on GitHub), consumed by Bazaar |
| `Module.Aludel` | [Module.Aludel](https://github.com/codex-alchemist-dev/Module.Aludel) | Secret store: per-scope data keys under a KEK, checked and audited access | Extracted, pushed |
| `Module.Annales` | [Module.Annales](https://github.com/codex-alchemist-dev/Module.Annales) | Program logging contract: structured records, tiers, rotation, redaction, retention, live tail, line reader (v0.1.0) | Extracted, pushed |
| `Module.Backup` | [Module.Backup](https://github.com/codex-alchemist-dev/Module.Backup) | Backup contracts, retention rules, bundle manifests, integrity checks (namespace `Cdax.Backup`; net10 and net11; v0.1.0 for Bazaar and Resibo) | v0.1.0, consumed by Bazaar |
| `Module.Blob` | [Module.Blob](https://github.com/codex-alchemist-dev/Module.Blob) | Content-addressed blob store: SHA-256 ids, chunked uploads, one-call store, exists and delete; namespace `Cdax.Blob`; net10 and net11 (net12 advisory) | Hardened, merged; v0.1.0 tag pending (owner tags modules) |
| `Module.Conduit` | [Module.Conduit](https://github.com/codex-alchemist-dev/Module.Conduit) | Remote-connectivity contracts: LAN discovery, offers, relay framing, key pinning | Extracted, pushed |
| `Module.Constellation` | [Module.Constellation](https://github.com/codex-alchemist-dev/Module.Constellation) | 2D graph renderer: scene, camera, LOD, tiling, frame pacing | Extracted, pushed |
| `Module.Identity` | [Module.Identity](https://github.com/codex-alchemist-dev/Module.Identity) | Sign-in handoff codes, passkey (WebAuthn) ports, access-token callers | Extracted, pushed |
| `Module.Jobs` | [Module.Jobs](https://github.com/codex-alchemist-dev/Module.Jobs) | Background job queue with leases, retries and recurring jobs | Extracted, pushed |
| `Module.Kodo` | [Module.Kodo](https://github.com/codex-alchemist-dev/Module.Kodo) | Health module: component state scoring and tamper-evident journal | Extracted, pushed |
| `Module.Notifications` | [Module.Notifications](https://github.com/codex-alchemist-dev/Module.Notifications) | Channel-neutral notifications: registry, typed failures, atomic sends, content-free wakes, approval decisions; net10 and net11 | v0.1.0, merged (design doc 94 PROPOSED) |
| `Module.Ouroboros` | [Module.Ouroboros](https://github.com/codex-alchemist-dev/Module.Ouroboros) | Release versions, update decisions and package verification contracts (namespace `Cdax.Ouroboros`; net10 and net11; net12 advisory) | Hardening PR open (Module.Ouroboros #1); v0.1.0 tag pending |
| `Module.Rubedo` | [Module.Rubedo](https://github.com/codex-alchemist-dev/Module.Rubedo) | Declarative expression language: lexer, parser, type checker, evaluator | Extracted, pushed |
| `Module.Settings` | [Module.Settings](https://github.com/codex-alchemist-dev/Module.Settings) | Typed, scoped settings registry with validation and approval tiers | Extracted, pushed |
| `Module.Setup` | [Module.Setup](https://github.com/codex-alchemist-dev/Module.Setup) | Headless setup plan model, validation, secret-reference and template rules | Extracted, pushed |
| `Module.Status` | [Module.Status](https://github.com/codex-alchemist-dev/Module.Status) | Health and status vocabulary: named checks, overall state, freshness rule, plain-text status view (`Cdax.Status`) | v0.1.0 (commit 5aa47d6; tag pending) |
| `Module.Tabula` | [Module.Tabula](https://github.com/codex-alchemist-dev/Module.Tabula) | Tamper-evident audit log: hash chains, verifier, operation vocabulary, retention rules, reason-tagged access-grant payloads, anchor contract | Extracted, v0.1.0 (merged; tag pending) |
| `Module.Telemetry` | [Module.Telemetry](https://github.com/codex-alchemist-dev/Module.Telemetry) | Crash and telemetry logic: consent, fingerprinting, grouping, redaction | Extracted, pushed |
| `Module.Testing` | [Module.Testing](https://github.com/codex-alchemist-dev/Module.Testing) | Shared test kit (namespace `Cdax.Testing`): seeds, deterministic ids, fake clock, fake secrets, replay fixtures, live-eval harness; no package dependencies; net10 and net11 (net12 advisory) | v0.1.0 (merged; tag push refused by the session's git proxy, to be tagged) |
| `Module.Portability` | [Module.Portability](https://github.com/codex-alchemist-dev/Module.Portability) | Import and export library (namespace `Cdax.Portability`; net10 and net11; net12 advisory): canonical JSON, bundle manifests, archive and XML guards, import limits, secret scanning, staging, pure three-way reimport merge, snapshot base tokens, idempotence, export provider registry. Used by Bazaar as a submodule (design doc 85 section 3d) | Pinned at 9e119d1 on main; v0.1.0 tag pending (push refused by the session git proxy) |
| `Module.Screening` | [Module.Screening](https://github.com/codex-alchemist-dev/Module.Screening) | Untrusted-content screening: sniffing, polyglot signals, archive preflight, verdict policy (design doc 73 PROPOSED) | Extracted (doc 73 PROPOSED) |

Licence: AGPL-3.0-only, copyright The Bazaar Authors. Module repos may state their own module-exception terms in their README.
