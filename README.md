# LtbL SDK — Unified Bitcoin Development Platform
## Work Proposal: SDK, Example Projects, Tutorials, Content & AI Discovery

---

*Proposal by [Bitcoin Zavior](https://github.com/BitcoinZavior) & [Stax](https://github.com/StaxoLotl)*
*Let there be Lightning, Inc.*

---

## Executive Summary

**What:** Design and build the LtbL SDK — a unified, high-level Bitcoin and Lightning development package that wraps BDK, LDK Node, PayJoin, Ark, and Nostr Connect under a single importable SDK. Accompany it with example projects, tutorial videos, how-to articles, and a comprehensive SEO and AI discovery strategy.

**Why:** Bitcoin self-custody app development is fragmented across too many libraries with incompatible APIs, inconsistent platform support, and poor discoverability. Developers abandon self-custodial approaches because the barrier is too high. The LtbL SDK lowers that barrier dramatically.

**Scope:** SDK architecture and implementation (Flutter Phase 1, React Native Phase 2), example applications, developer content, search and AI discoverability.

**Relation to existing work:** This extends and builds upon the Spiral-funded BDK/LDK Node bindings work and the AI Enablement & Bindings Modernisation proposal. The SDK consumes the maintained, AI-enabled libraries as its foundation.

---

## The Problem

### Bitcoin Development Is Too Fragmented

A developer building a self-custodial Bitcoin and Lightning wallet today must integrate:

- BDK for on-chain transactions
- LDK Node for Lightning payments
- A separate library or service for backups (VSS)
- Another for route finding (RGS)
- Another for LSP connectivity (LSPS1/2)
- Another for PayJoin (BIP 77/78)
- Another for Ark protocol payments
- Another for Nostr signing and key management (NIP-07/46)

Each library has its own version lifecycle, API surface, documentation style, and platform support matrix. Keeping all of them in sync across iOS, Android, and desktop is a significant ongoing burden that most teams cannot sustain.

**Result:** Developers build custodial wallets, use third-party APIs, or abandon Bitcoin app development entirely.

### The AI Coding Era Makes This Worse

AI coding assistants (Claude Code, Cursor, GitHub Copilot) don't know these libraries well. When a developer asks:

> *"Add Lightning payments and Nostr zaps to my Flutter app"*

The AI either generates broken code, references outdated APIs, or defaults to custodial services. Without a unified, well-documented SDK that AI understands, the fragmentation problem compounds with AI-assisted development.

---

## The Solution

### The LtbL SDK

A single, versioned package that developers import once and get access to the full Bitcoin and Lightning stack — with sensible defaults, swappable backends, and consistent APIs across all protocols.

```
import 'package:ltbl/ltbl.dart';

// Everything from a single import:
// - On-chain wallet (BDK)
// - Lightning node (LDK Node)
// - PayJoin (BIP 77/78)
// - Ark protocol
// - Nostr Connect (NIP-46/07)
// - VSS backup, RGS routing, LSP connectivity
```

Developers can use the high-level unified API or drop down to individual protocol clients (BDK, LDK Node) when they need fine-grained control.

---

## Protocol Components

### 1. BDK — On-Chain Wallet

Bitcoin Development Kit provides the on-chain wallet layer.

**Capabilities exposed via LtbL SDK:**
- HD wallet creation and restoration from mnemonic
- Send and receive on-chain transactions
- UTXO management and coin control
- PSBT (Partially Signed Bitcoin Transaction) creation and signing
- Fee estimation (slow / standard / fast)
- Watch-only wallet support
- Multisig support

**Bundled infrastructure defaults — LtbL hosted (configurable):**
- LtbL Esplora for blockchain data
- Electrum as alternative backend (configurable)
- LtbL VSS (Versioned Storage Service) for encrypted cloud key backup

---

### 2. LDK Node — Lightning Payments

LDK Node provides a ready-to-run Lightning node.

**Capabilities exposed via LtbL SDK:**
- Node setup and lifecycle management
- Send and receive Lightning payments (BOLT11 invoices)
- Channel opening and closing
- Balance and channel state queries
- Zero-conf payments
- BOLT12 offers (receive without sharing an invoice)
- Spontaneous payments (keysend)

**Bundled infrastructure defaults — LtbL hosted (configurable):**
- LtbL RGS (Rapid Gossip Sync) for fast route finding
- LtbL LSP integration for inbound liquidity and just-in-time channel opening (LSPS1/2)
- On-device node option (default)
- Cloud node option *(future — dependent on LtbL infrastructure readiness to support hosted cloud nodes)*

---

### 3. PayJoin — Transaction Privacy

PayJoin (BIP 77 async / BIP 78) allows two parties to co-create a transaction, breaking on-chain heuristics and improving privacy for both sender and receiver.

**Capabilities exposed via LtbL SDK:**
- Send via PayJoin (async BIP 77 — no round-trip required)
- Receive via PayJoin
- Fallback to standard on-chain if counterparty does not support PayJoin
- PSBT negotiation and signing flow

**Why it matters:** PayJoin dramatically improves Bitcoin transaction privacy without requiring any off-chain infrastructure. Building it into the SDK means every LtbL wallet gets privacy by default.

---

### 4. Ark Protocol — Off-Chain Payments

Ark is a second-layer Bitcoin protocol that enables cheap, asynchronous off-chain payments using covenant-based virtual UTXOs (vTXOs) — without requiring Lightning channels or online counterparties.

**Capabilities exposed via LtbL SDK:**
- Boarding (on-chain → Ark)
- Sending off-chain via Ark
- Receiving off-chain via Ark
- Cooperative exit (Ark → on-chain, fast)
- Unilateral exit (Ark → on-chain, trustless)
- vTXO management and balance queries

**Why it matters:** Ark enables users to receive payments without being online, without needing inbound channel capacity, and at very low fees — making it ideal for mobile and emerging market use cases.

---

### 5. Nostr Connect — Identity, Signing & Social

Nostr is a censorship-resistant protocol for identity and communication. Nostr Connect (NIP-46) allows applications to request signing operations from a remote Nostr key without exposing the private key to the app.

**Capabilities exposed via LtbL SDK:**
- Nostr key generation and management (NIP-06 derivation from Bitcoin mnemonic — same seed, one key)
- NIP-07 in-app signing (local key)
- NIP-46 Nostr Connect (remote signing — keys stay on a separate device or signer)
- Event creation, signing, and publishing
- Relay management (connect, publish, subscribe)
- Zaps (NIP-57) — Lightning payments attached to Nostr events
- NIP-04 / NIP-44 encrypted direct messages
- Profile (NIP-01) creation and resolution

**Why it matters:** Nostr is increasingly the identity and social layer for the Bitcoin ecosystem. Zaps tie Lightning payments directly to social interactions. Building Nostr Connect into the LtbL SDK means developers can build wallets, social clients, and payment apps from a single package — and users can use one key for everything, derived from their Bitcoin seed.

**Key design decision — one seed, full stack:**

```
Bitcoin mnemonic seed
    ├── BDK  → on-chain wallet (m/84'/0'/0')
    ├── LDK  → Lightning node keys
    └── NIP-06 → Nostr keypair (m/44'/1237'/0')
```

---

## Infrastructure Services (Bundled & Swappable)

The SDK ships with integrated defaults for all required backend services, all pointing to **LtbL-hosted infrastructure** by default. This means developers get a working, production-ready stack out of the box with zero additional configuration — while retaining the ability to swap any service for a custom endpoint or self-hosted alternative.

**Default infrastructure is LtbL's own hosted services.** This gives LtbL a direct relationship with the apps and developers building on the SDK, enables monitoring and reliability improvements, and creates a sustainable infrastructure layer that can be offered as a managed service.

| Service | Default | Provider | Purpose |
|---------|---------|----------|---------|
| VSS | LtbL VSS | LtbL hosted | Encrypted Lightning channel backups |
| RGS | LtbL RGS | LtbL hosted | Fast Lightning route finding |
| LSP | LtbL LSP | LtbL hosted | Inbound liquidity, just-in-time channels |
| Esplora | LtbL Esplora | LtbL hosted | On-chain blockchain data |
| Nostr Relays | LtbL Relay | LtbL hosted | Event publishing and subscription |
| Ark Server | LtbL Ark Server | LtbL hosted | Ark vTXO management |

All services are configurable — a developer can point any or all of them at their own infrastructure with a single config change.

---

## Platform Support

| Platform | Phase | Coverage |
|----------|-------|----------|
| Flutter (iOS) | Phase 1 | ✅ |
| Flutter (Android) | Phase 1 | ✅ |
| Flutter (macOS) | Phase 1 | ✅ |
| Flutter (Linux) | Phase 1 | ✅ |
| React Native (iOS) | Phase 2 | Planned |
| React Native (Android) | Phase 2 | Planned |

Flutter is prioritised in Phase 1 because a single Flutter codebase covers four platforms simultaneously, maximising reach with minimum additional effort.

---

## Example Projects

Reference applications that demonstrate the LtbL SDK in production-quality code. Each ships with full source on GitHub, an architecture README, and inline educational comments.

### Core Wallet Examples

| Project | Description | Protocols |
|---------|-------------|-----------|
| **Minimal Lightning Wallet** | Send, receive, channel management, balance display | LDK Node |
| **On-Chain Bitcoin Wallet** | BDK wallet with coin control, fee estimation, PSBT signing | BDK |
| **PayJoin Wallet** | Privacy-preserving sends with BIP 77 async PayJoin flow end-to-end | BDK + PayJoin |
| **Ark Wallet** | Off-chain Ark payments, boarding, cooperative and unilateral exit | BDK + Ark |
| **Multi-Protocol Wallet** | Unified balance across on-chain, Lightning, and Ark with protocol selector | Full stack |

### Nostr & Social Examples

| Project | Description | Protocols |
|---------|-------------|-----------|
| **Nostr + Zaps Client** | Nostr feed, posting, encrypted DMs, Lightning zaps | LDK Node + Nostr |
| **NIP-46 Remote Signer** | Sign Nostr events from a remote device using Nostr Connect | Nostr Connect |
| **Bitcoin + Nostr Identity App** | One seed → on-chain wallet + Lightning + Nostr profile | Full stack |

### Developer & Merchant Tools

| Project | Description | Protocols |
|---------|-------------|-----------|
| **Point of Sale App** | Merchant-focused Lightning invoice generation, payment confirmation, receipt | LDK Node |
| **Savings Vault** | Cold storage patterns, watch-only wallet, PSBT coordination | BDK |
| **LSP Demo** | Zero-conf channel opening, LSPS2 just-in-time liquidity | LDK Node + LSP |
| **Hackathon Starter Template** | Barebones LtbL SDK scaffold — works in 5 minutes | Full stack |

---

## Tutorial Videos

A structured video content library published to YouTube, embedded in documentation, and distributed via the LtbL website. Videos are recorded, edited, chaptered, and subtitled.

### Getting Started Series

- What is BDK? Build your first Bitcoin wallet in Flutter in 15 minutes
- What is LDK Node? Add Lightning payments to your Flutter app
- LtbL SDK overview — one import for the full Bitcoin stack
- Setting up your dev environment for Bitcoin mobile development on macOS and Linux
- Deriving a Nostr identity from your Bitcoin seed — NIP-06 explained

### Deep Dives

- How Lightning channels work — and how LDK Node manages them for you
- PayJoin explained — adding transaction privacy with BIP 77
- Ark protocol walkthrough — off-chain payments without Lightning channels
- What is Nostr Connect? Signing, relays, and zaps explained for developers
- VSS backup integration — keeping your users' wallets safe without a server
- Building for self-custody — keys, mnemonics, and secure storage on mobile
- UniFFI explained — how LtbL ships Rust code to iOS, Android, and Flutter

### AI & Vibe Coding Sessions (Screen Recordings)

- Building a Lightning wallet with Claude Code + LtbL SDK — zero to working app
- Using the LtbL Claude Skill — let AI write correct Bitcoin code on the first try
- Cursor + LtbL: building a Bitcoin payment flow with AI assistance
- "Vibe coding" a Nostr + Zaps client with LtbL SDK

### Workshop Recordings

All LtbL developer workshops are recorded, edited, and published with:
- Timestamped chapter markers
- Subtitles
- Links to companion code repositories
- Follow-up Q&A summaries

---

## How-To Articles

Long-form technical articles published on the LtbL website and cross-posted to Bitcoin developer communities (Stacker News, Bitcoin Optech, Delving Bitcoin, Hacker News, dev.to).

### Developer How-Tos

- How to add Lightning payments to a Flutter app using LtbL SDK
- How to implement PayJoin in a mobile Bitcoin wallet (BIP 77 async)
- How to build a watch-only wallet with BDK and Flutter
- How to handle Lightning channel backups with VSS
- How to integrate an LSP for inbound liquidity in your app
- How to migrate from a custodial Lightning API to self-custodial LtbL SDK
- How to implement coin control and UTXO management with BDK
- How to add Ark off-chain payments to an existing Lightning wallet
- How to use Nostr Connect (NIP-46) for remote key signing in Flutter
- How to send a Lightning zap from a Flutter app using NIP-57
- How to derive a Nostr keypair from a Bitcoin seed (NIP-06)
- How to send and receive encrypted Nostr DMs (NIP-44) in a Flutter app

### Explainers for Broader Reach

- BDK vs Bitcoin Core — which should you build on?
- LDK vs LND vs CLN — choosing a Lightning implementation for mobile
- Why PayJoin matters for Bitcoin privacy
- What is Ark? The second-layer protocol explained for developers
- What is Nostr Connect? Decentralised signing and identity for Bitcoin apps
- Self-custodial vs custodial Lightning — a developer's guide
- UniFFI explained — how LtbL ships Rust to iOS, Android, and Flutter
- One seed for everything — Bitcoin, Lightning, and Nostr key derivation

### Series & Newsletter

- **Bitcoin Developer Weekly** — changelog roundup, library updates, new examples
- **Building on Bitcoin** — monthly long read featuring a developer or project using LtbL SDK

---

## SEO Optimisation

### Website

- Keyword research targeting: "bitcoin wallet sdk", "lightning sdk flutter", "bdk react native", "ldk node tutorial", "bitcoin app development", "self-custodial wallet library", "nostr flutter", "ark protocol sdk", "payjoin flutter"
- Structured data / JSON-LD schema markup on all tutorial and how-to pages
- Correct `<title>`, `<meta description>`, `<h1>` hierarchy on every page
- Internal linking: SDK docs → example projects → tutorials → how-tos
- Fast-loading documentation site (Core Web Vitals) — critical for Google ranking
- Canonical URLs and XML sitemap submission to Google Search Console and Bing Webmaster

### GitHub Repositories

- Optimised repository descriptions and topic tags — GitHub search is a primary discovery channel for developers
- `README.md` rewrites with keyword-rich, naturally readable language
- GitHub Pages documentation sites for each repository
- Pinned repositories on the LtbL GitHub organisation

### Content SEO

- Each how-to article targets a specific long-tail keyword
- Code examples published as text (not images) — fully indexable by search engines
- FAQ sections at the bottom of major pages — targets Google featured snippets and AI answer boxes
- Backlink building: Bitcoin developer resource pages, Bitcoin.org developer docs, Awesome Bitcoin lists on GitHub, Lightning Network developer resources

### Video SEO

- YouTube titles, descriptions, and tags optimised for developer search queries
- Custom thumbnails for all videos
- Chapters and timestamps in every video description
- Cross-linking between video descriptions and written documentation

---

## AI Discovery Optimisation

Making LtbL, the SDK, and all component libraries visible and correctly understood by AI coding assistants, LLM-powered search engines, and autonomous coding agents.

### Discovery Files

Deployed across all LtbL repositories and the main website:

| File | Location | Purpose |
|------|----------|---------|
| `llms.txt` | `ltbl.io/llms.txt` | Company-level AI discovery — full SDK overview |
| `llms.txt` | Each GitHub repo root | Library-specific AI summary |
| `AGENTS.md` | Each GitHub repo | Instructions for autonomous coding agents |
| `CLAUDE.md` | Each GitHub repo | Claude Code and Claude.ai-specific guidance |
| `.cursor/rules.md` | Each GitHub repo | Cursor IDE project rules |
| `ltbl-sdk.skill` | ltbl.io/skills | Claude Skill package for the full LtbL SDK |

### Claude Skills

A Claude Skill (`.skill` file) is a packaged instruction set that developers upload to Claude.ai. Once uploaded, Claude knows exactly how to use the LtbL SDK — correct API patterns, platform-specific imports, common errors, and working examples.

Skills to produce:
- `ltbl-sdk.skill` — full unified SDK
- `bdk-flutter.skill` — BDK Flutter bindings
- `ldk-node-flutter.skill` — LDK Node Flutter bindings
- `ltbl-nostr.skill` — Nostr Connect integration
- `ltbl-ark.skill` — Ark protocol integration
- `ltbl-payjoin.skill` — PayJoin integration

### MCP Servers

Model Context Protocol servers allow Claude Code, Cursor, and other agentic tools to directly interact with running Bitcoin and Lightning nodes through natural language.

| MCP Server | Capabilities |
|------------|-------------|
| LDK Node MCP | Create invoices, check balance, open/close channels, send payments |
| BDK MCP | Get address, list UTXOs, build and sign transactions, check balance |
| Nostr MCP | Publish events, fetch profiles, send DMs, query relays |
| LtbL SDK MCP | Unified interface across all protocols |

All MCP servers to be published and listed in the official MCP server directory.

### AI Registry Submissions

- Submit all LtbL libraries to **Context7** (AI-optimised library documentation registry)
- Submit MCP servers to the official **MCP server directory** (Anthropic)
- Submit to emerging AI package discovery registries as they launch

### LLM Training Data Presence

- Publish high-quality, well-commented code on GitHub under permissive licences (MIT/Apache 2)
- Write articles that will be indexed before LLM training cutoffs — establishing LtbL as an authoritative source
- Engage on Stack Overflow, Hacker News, Reddit (r/Bitcoin, r/lightningnetwork, r/nostr) with correct, complete answers that reference LtbL libraries
- Maintain comprehensive `/docs` folders in every repo — the markdown format that LLMs parse most effectively

### AI-Optimised Documentation Format

Every API reference page follows the format AI assistants need to generate correct code:

1. One-sentence description of what the function does
2. Typed parameters with descriptions
3. A minimal working example (complete, runnable)
4. Expected output or return value
5. Common errors and how to fix them

Additionally:
- OpenAPI/JSON Schema specs for all HTTP-accessible APIs
- `training-examples/` folder in each repo with curated, correct code snippets per platform
- Semantic versioning changelog — helps AI understand which API patterns are current vs deprecated

### Perplexity / ChatGPT Search Optimisation

AI search tools (Perplexity, ChatGPT Search, Google AI Overviews) rely on real-time web indexing. Optimising for these requires the same SEO foundations but with additional attention to:

- Answering "What is X?" and "How do I use X?" on every page — the exact queries AI answers
- Comparison content: "LtbL SDK vs [alternative]" — AI frequently answers comparison queries
- Fast page load and clean HTML structure — AI scrapers favour these
- Consistent entity mentions across multiple authoritative sources

---

## Proposed Roadmap

```
Q2 2026                     Q3 2026                     Q4 2026
────────────────────────────────────────────────────────────────────
SDK FOUNDATION              SDK PROTOCOL EXPANSION      CONTENT & DISCOVERY

LtbL SDK Architecture       PayJoin Integration         Tutorial Video Series
• BDK + LDK Node core       • BIP 77 async support      • Getting Started (5 videos)
• VSS / RGS / LSP defaults  • PSBT negotiation flow     • Deep Dives (8 videos)
• Flutter Phase 1           • Fallback to on-chain      • AI Coding Sessions (4 videos)

Nostr Connect               Ark Integration             How-To Article Series
• NIP-06 key derivation     • Boarding flow             • 12 developer how-tos
• NIP-07 local signing      • Send / receive vTXOs      • 8 explainer articles
• NIP-46 remote signing     • Cooperative exit          • Newsletter launch
• Zaps (NIP-57)             • Unilateral exit
• DMs (NIP-44)                                          SEO & AI Discovery
                            Example Projects            • llms.txt all repos
                            • Minimal Lightning Wallet  • AGENTS.md / CLAUDE.md
                            • Multi-Protocol Wallet     • Claude Skills (6 skills)
                            • Nostr + Zaps Client       • MCP Server launch
                            • Hackathon Starter         • Context7 submission
```

---
