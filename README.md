# LedgerFlow

[![DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/longcipher/ledgerflow)
[![Context7](https://img.shields.io/badge/Website-context7.com-blue)](https://context7.com/longcipher/ledgerflow)

**The Missing Authz Layer for x402 AI Payments.**

[Project Home](https://ledgerflow.longcipher.com/) | [Documentation](https://book.longcipher.com/ledgerflow/) | [Design Document](docs/design.md)

LedgerFlow is a **self-hostable / SaaS-deployable, protocol-agnostic generic
transaction component**. It keeps x402 and MPP as the merchant↔agent wire
protocols, adds LedgerFlow authorization (warrants, delegation chains, PoP,
approval gates, revocation, trust anchors) through protocol extensions, and
routes verified payments to settlement rails (EVM / Solana / Tempo / Stripe /
traditional gateways) through a small Facilitator layer.

> Design red line: **no coupling to OneCipher and no coupling to LongCipher
> Platform**. Any wallet and any SaaS platform can integrate through standard
> protocols / standard APIs. See [docs/design.md](docs/design.md) for the
> full design.

## Pre-commit Hooks

This repository ships a [prek](https://github.com/j178/prek) configuration in
`.pre-commit-config.yaml` for fast, commit-sized checks. It runs:

- file hygiene: trailing whitespace, final newline, merge conflicts, large
  files, YAML/TOML/JSON syntax, broken symlinks, and private keys
- [Kingfisher](https://github.com/mongodb/kingfisher) secret scanning on the
  staged files, with `--no-validate --redact` so the hook stays offline and
  never prints a detected secret
- `typos`, `rumdl`, `cargo fmt --check`, `cargo sort --check`, and `cargo
  clippy -D warnings`

Tests are deliberately excluded: `cargo test` stays in `just test` and CI.
The first Kingfisher run downloads and caches the pinned binary; later runs
reuse it. The auto-download hook needs `bash`, `curl`, and `tar` (`unzip` on
Windows); on Windows use the Bash shipped with Git for Windows.

The hooks call `typos`, `rumdl`, and the project toolchain directly, so run
`just setup` once first. Then install the Git hook once per clone (install
prek with `brew install prek`, `uv tool install prek`, or
`cargo install --locked prek`):

```bash
prek install
```

Run every hook on every tracked file:

```bash
just hooks
```

`repo: builtin` is a prek extension, so this configuration is meant to be
run with prek rather than upstream pre-commit.

## Target Architecture

LedgerFlow is the **payment-protocol + authz** layer in a two-project sibling
architecture with [OneCipher](https://github.com/longcipher/onecipher). The
two projects are decoupled by responsibility and communicate only through
standard protocols:

```text
┌──────────────────────────────────────────────────────────────┐
│  LedgerFlow  (this repo) — payment protocol + authz        │  │
│                                                              │
│  x402 / MPP wire protocols  ·  Warrant authz + delegation    │
│  PoP  ·  approval gates  ·  revocation  ·  Facilitator rails  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  WalletSigner (ledgerflow-wallet) — a WalletSigner     │  │
│  │  consumer via loopback JSON-RPC 2.0 (127.0.0.1:18080)  │  │
│  └──────────────────────────┬─────────────────────────────┘  │
└─────────────────────────────┼────────────────────────────────┘
                              │ ledgerflow_sign / ledgerflow_keys
                              │ ledgerflow_sign_payment (base64, JSON-RPC 2.0)
┌─────────────────────────────┼────────────────────────────────┐
│  OneCipher  (sibling repo) — the WALLET, a WalletSigner     │
│                                                        provider │
│  Key custody · hardened memory · local signing · policy ·     │
│  audit · WebUI approvals                                      │
│  wallet-rpc server: 127.0.0.1:18080 (loopback-only)           │
└──────────────────────────────────────────────────────────────┘
```

**Design split (keep OneCipher simple & effective):**

- **LedgerFlow owns payments & authorization**: the x402/MPP wire protocols,
  warrant/delegation/PoP/approval/revocation authz, and settlement routing.
- **OneCipher owns wallet concerns only**: key custody, hardened local
  signing, the policy engine, audit, and human approval flows — it does **not**
  implement payment-protocol logic.
- **Decoupling contract**: OneCipher exposes the LedgerFlow `WalletSigner`
  interface over loopback JSON-RPC 2.0 (`ledgerflow_sign`,
  `ledgerflow_keys`, `ledgerflow_sign_payment`) via its `wallet-rpc serve`.
  LedgerFlow consumes it as a plain `WalletSigner`. There is no compile-time
  dependency between the two repositories.
- LedgerFlow's `ledgerflow-wallet` crate ships the `HttpJsonRpcTransport`
  (real HTTP client) and an `EmbeddedWalletServer` / loopback JSON-RPC server
  for end-to-end use against any wallet that speaks the same wire protocol
  (including OneCipher).

## Architecture

```mermaid
flowchart LR
    subgraph issuer["Human / Issuer"]
        I["👤 Human"]
    end

    subgraph agent_layer["AI Agent"]
        A["🤖 AI Agent"]
    end

    subgraph merchant_layer["Merchant Server"]
        M["🏪 Merchant\nx402 / MPP + LedgerFlow Verifier"]
    end

    subgraph facilitator_layer["LedgerFlow Facilitator"]
        F["⚡ Facilitator\nPayment Verification + Routing"]
    end

    subgraph settlement["Settlement Rails"]
        EVM["EVM"]
        SOL["Solana"]
        TEMPO["Tempo"]
        FIAT["Traditional Gateway"]
    end

    I -->|"issue warrant\n(signed, scoped, short-lived)"| A
    A -->|"x402 / MPP\n+ LedgerFlow extension"| M
    M -->|"verify & forward\npayload"| F
    F -->|"route to rail"| EVM
    F -->|"route to rail"| SOL
    F -->|"route to rail"| TEMPO
    F -->|"route to rail"| FIAT

    style issuer fill:#e8f4fd,stroke:#4a90d9,stroke-width:2px,color:#1a1a2e
    style agent_layer fill:#fef9e7,stroke:#f0b429,stroke-width:2px,color:#1a1a2e
    style merchant_layer fill:#eafaf1,stroke:#27ae60,stroke-width:2px,color:#1a1a2e
    style facilitator_layer fill:#f4ecf7,stroke:#8e44ad,stroke-width:2px,color:#1a1a2e
    style settlement fill:#fdedec,stroke:#e74c3c,stroke-width:2px,color:#1a1a2e
    style I fill:#d6eaf8,stroke:#2980b9,color:#1a1a2e
    style A fill:#fdebd0,stroke:#e67e22,color:#1a1a2e
    style M fill:#d5f5e3,stroke:#1e8449,color:#1a1a2e
    style F fill:#e8daef,stroke:#7d3c98,color:#1a1a2e
    style EVM fill:#fadbd8,stroke:#c0392b,color:#1a1a2e
    style SOL fill:#fadbd8,stroke:#c0392b,color:#1a1a2e
    style TEMPO fill:#fadbd8,stroke:#c0392b,color:#1a1a2e
    style FIAT fill:#fadbd8,stroke:#c0392b,color:#1a1a2e
```

## Real-Network Test Results

LedgerFlow's protocol stack has been validated against two live testnets with
a real wallet (OneCipher) signing the payment credentials.

### x402 exact (EIP-3009) on Arc Testnet

- **Network**: `https://rpc.testnet.arc.io` (chainId 5042002); native USDC
  with an ERC-20 interface at `0x3600000000000000000000000000000000000000`
  (6 decimals; gas token is the 18-decimal native USDC).
- **Flow**: merchant issues a 402 `PaymentRequired` (advertising
  `scheme=exact, asset=USDC@eip155:5042002, payTo=merchant`) → OneCipher signs
  an EIP-3009 `TransferWithAuthorization` typed-data message → merchant settles
  on-chain via `transferWithAuthorization`.
- **On-chain confirmation**: tx
  `0x38a531c917b44c2bceec7cf9d2bbe9f9a7c8e696fc5bcf4926d9a034038abb5f`
  status=0x1 with both `AuthorizationUsed` and `Transfer` (10000 units)
  events.
- **Signature correctness**: OneCipher's EIP-712 signature is byte-identical
  to `cast wallet sign --data` (signature prefix `66a4352d...`), proving
  standards-compliant EIP-712 signing.

### MPP charge on Tempo Moderato

- **Network**: `https://rpc.moderato.tempo.xyz` (chainId 42431); escrow
  contract `0xe1c4d3dce17bc111181ddf716f75bae49e61a336`, pathUSD
  `0x20c0000000000000000000000000000000000000`.
- **Flow**: server issues a `WWW-Authenticate: Payment` challenge (realm
  "MPP Payment", intent charge, method tempo) → the client signs a TIP-20
  transfer transaction → the server broadcasts a fee-sponsored transaction
  (Tempo type-0x76 with `feePayerSignature` / `feeToken` / `calls`).
- **On-chain confirmation**: tx
  `0xa678fb46754092655ef8a3f2587ccfc1c61764ab3b31deb34b88a90190ea5f38`
  status=0x1, sender is the payer account, 3 logs (2× `Transfer` + fee event),
  pathUSD balance decreased by exactly 0.01 + a small fee.

Reusable live-test scripts live in [`testnet-tests/`](testnet-tests/); the
gaps found and fixes applied to the wallet are tracked in
`onecipher/docs/x402-mpp-integration-gaps.md`.

## Workspace Layout

- `crates/ledgerflow-core`: warrant, proof, digest, delegation-chain, approval,
  revocation-seam, and constraint verification logic (pure domain, no I/O)
- `crates/ledgerflow-protocol`: x402 / MPP extension codecs, merchant
  verification middleware, replay protection, and warrant caching
- `crates/ledgerflow-wallet`: `WalletSigner` capability trait + embedded and
  local JSON-RPC signers
- `crates/ledgerflow-facilitator`: payment-verification orchestration,
  revocation store, settlement routing to rails
- `crates/ledgerflow-server`: REST API, webhook, SaaS mode (standalone / saas)
- `bin/ledgerflow-cli`: development fixtures for sample warrants and payment
  payloads
- `bin/ledgerflow-server`: deployable server binary

## Quick Start

```bash
just test

# Deterministic fixtures (development aids)
cargo run -p ledgerflow-cli -- sample-warrant    # sample warrant digest + constraints
cargo run -p ledgerflow-cli -- sample-payment    # x402 payload with LedgerFlow extension
cargo run -p ledgerflow-cli -- approve sha256:<request-hash> [--secret-hex <64 hex>]
                                                 # sign an m-of-n approval for a request hash
cargo run -p ledgerflow-cli -- trust-anchors     # trusted-issuer anchor configuration hint
```

Full issuance/verification flows are programmatic via `ledgerflow-core`
(`WarrantBuilder` typestate) and `ledgerflow-protocol`
(`build_payment_payload`, `MerchantVerifier`).

## Running the Server

`bin/ledgerflow-server` is the deployable REST server (axum). Configuration
is environment-driven and **fail-fast** — invalid or missing required values
abort startup:

| Variable | Default | Meaning |
|---|---|---|
| `LEDGERFLOW_BIND` | `127.0.0.1:8080` | Listen address |
| `LEDGERFLOW_SAAS_MODE` | `standalone` | `standalone` or `saas` (multi-tenant behind a gateway) |
| `LEDGERFLOW_SERVICE_TOKEN` | — | Required when mode is `saas`; shared with the gateway |
| `LEDGERFLOW_TENANT_ID` | `default` | Tenant id used in standalone mode |
| `LEDGERFLOW_ISSUER_KEY` | — | **Required.** Hex Ed25519 issuer key; never defaults to a demo key |
| `LEDGERFLOW_WEBHOOK_URL` | — | Optional webhook delivery endpoint |

```bash
LEDGERFLOW_ISSUER_KEY=<64-hex> cargo run -p ledgerflow-server -- \
  --revocation-store ./data/revocations.jsonl
```

REST API (OpenAPI at `/openapi.json`, Swagger UI at `/swagger-ui`):

| Endpoint | Method | Purpose |
|---|---|---|
| `/healthz` | GET | Liveness |
| `/v1/warrants` | POST | Issue a root warrant (`holder_public_key`, `merchant_id`, `amount_cap`, optional `ttl_secs`) |
| `/v1/revocations` | POST | Revoke a warrant id or holder public key (tenant-scoped) |
| `/v1/settlements/{transaction_id}` | GET | Idempotent settlement query |
| `/v1/audit` | GET | Tenant-scoped buffered audit/webhook events |

In `saas` mode every request must carry the gateway-injected internal
headers validated against `LEDGERFLOW_SERVICE_TOKEN`; revocation and audit
views are tenant-scoped.

## Verification

- `just test` runs the workspace unit, property, and integration tests.
- `just mutate` runs mutation testing (`cargo mutants`) to validate test
  quality (TDD + mutation testing only; no BDD).
- `just bench` benchmarks the `ledgerflow-core` verification hot path with
  Criterion.
- `just fuzz-check` type-checks the `cargo-fuzz` targets for warrant decoding
  and protocol-extension parsing.
- `just fuzz-smoke` runs one-second fuzzing smoke tests against the decoders.
- `cargo test -p ledgerflow-core` focuses on warrant, proof, and delegation
  verification.
- `cargo test -p ledgerflow-facilitator` verifies revocation and rail routing.

## Development Notes

- Merchant servers remain x402/MPP-only and receive LedgerFlow data via
  protocol extensions.
- Warrants support inline-first transport and digest-based cache reuse; the
  full delegation chain is transmitted inline in v1.
- Warrant and LedgerFlow extension fixtures round-trip through deterministic
  CBOR helpers for fuzzing and fixture generation.
- Replay protection combines `challenge_id + nonce` fingerprinting with
  payment-identifier idempotency.
- The Facilitator stays rail-agnostic at the merchant boundary while choosing
  concrete settlement adapters internally.
- On-chain `caip10` subjects route by chain family: `caip10:eip155:...`
  resolves to the EVM adapter, while `caip10:solana:...` resolves to the
  Solana adapter in both the Facilitator and the server runtime.
- Revocation is an online security commitment: production deployments MUST
  persist the revocation store; in-memory mode is demo-only with an explicit
  `--insecure-revoc-memory` flag.
- Configuration is fail-fast: an invalid `[saas]` section is a startup error;
  an absent section is an explicit default to standalone.
- Webhook delivery is best-effort and in-process, but now runs through a
  bounded background worker queue instead of spawning one delivery thread per
  emitted event.

## License

Apache-2.0
