# R2D2 Super-Assistant — Design & Ranked Backlog

Date: 2026-12-23 · Status: **Draft — awaiting owner approval** · Repo: `kamikaze1120/r2d2-ai-agent`

## 1. Intent

Turn R2D2 from an Etsy-focused local agent into a general-purpose, self-hosted assistant that can execute
almost anything online on its owner's behalf: open and run an online business, handle marketing and social
media, operate arbitrary websites, and manage the owner's **own** personal and business money (bank + crypto).
It talks to the owner continuously over WhatsApp or other messengers.

Why it runs locally: the owner's keys, data and money controls never leave their machine. Trust is earned by
making the code verifiable, not by asking for faith.

## 2. Goals, non-goals, anti-goals

**Goals**
- Execute long, multi-step online tasks end to end, with progress reports and questions over chat.
- Manage the user's own bank and crypto accounts and business accounts under hard, user-set limits.
- Start and operate online businesses (store, products, payments, fulfilment, marketing, social).
- Be verifiably trustworthy: open source, reproducible, no hidden network traffic, tamper-evident action log.
- Every feature ships through the SDLC in §6 (spec → plan → tests first → review → CI green → merge).

**Non-goals**
- Custody of other people's money, or acting as a payment service for third parties (would require
  money-transmitter licensing). Each user runs their own R2D2 against their own accounts.
- A hosted/cloud SaaS version (not in this backlog).

**Anti-goals** (failure even if it "works")
- The AI model can ever see a private key, bank credential, or seed phrase.
- Any money movement possible without passing the policy engine (§4.2).
- Any network call that is not visible in the egress log.
- Content the agent reads (web pages, emails, DMs) able to trigger actions without a policy check.

## 3. Constraints
- Runs on the owner's Windows/macOS/Linux machine; Python 3.10+ backend and React frontend are kept.
- Must work offline with Ollama; cloud models are optional and can be switched off.
- Official APIs only where accounts can be banned (WhatsApp Cloud API, not unofficial WhatsApp Web libs).
- Some providers gate access: Plaid production, WhatsApp Business, bank payment APIs need business
  verification. These are adapters that can ship later without blocking other work.

## 4. Architecture (builder's call, approved via this doc)

### Approaches considered
| | Approach | Trade-off | Verdict |
|---|---|---|---|
| A | Keep the current single-process agent, add tools | Fastest; but money keys and the LLM share a process — one prompt injection away from loss | Rejected |
| B | Adopt OpenJarvis (the private `R2D2` fork) wholesale | Mature primitives; but not our code, adds Rust toolchain, Etsy features lost, attribution issues | Rejected (borrow ideas only) |
| **C** | **Evolve this repo into split processes: Agent ↔ Guardian, tools over MCP** | More work up front; isolates secrets and money from the model; tools reusable (CLI-MCP) | **Chosen** |

### 4.1 Components
```
 Messengers (Telegram/WhatsApp/Signal/SMS)      Cockpit UI (React)
            \                                     /
             +---------- Gateway (FastAPI) ------+
                              |
                        Agent Runtime  -- Model Router (Ollama local | Claude/OpenAI/Gemini optional)
                       (planner, jobs, memory)
                              | tool calls (MCP)
          +-------------------+--------------------+
     Tool servers (MCP)                       Guardian (separate process)
  browser - files - shell(sandbox)            - secret vault (OS keychain / HW wallet)
  social - commerce - search                  - policy engine (caps, allowlists, approvals)
                                              - egress gate (all outbound HTTP)
                                              - hash-chained audit log
                                              - money adapters (bank, crypto) live HERE only
```
- **Agent Runtime** — durable job queue (SQLite), planner/executor loop with tool use, resumable
  long-running jobs; today's sub-agents become "skills" over the same loop.
- **Model Router** — extends the existing multi-provider `llm.py`. Local model for routine steps, optional
  cloud model (e.g. `claude-opus-5-5` / `claude-sonnet-5-5`) for planning; user can force local-only.
- **Tools over MCP** — every capability is an MCP server; reuse CLI-MCP for sandboxed shell/CLI tools.
- **Guardian** — the only process holding secrets. The agent asks it to *do* things ("pay $40 to X");
  it never hands out credentials. Runs as a separate OS process.

### 4.2 Money safety model
- Policy rules per account: per-transaction cap, daily cap, recipient allowlist, asset/chain allowlist,
  time windows. Changes require owner confirmation with a second factor.
- Every outbound payment: intent → policy check → owner approval (above threshold or new recipient)
  → execute → audit entry. Approval needs a second factor (TOTP/passkey/hardware-wallet tap), never just a chat reply.
- Crypto: watch-only first; signing via hardware wallet or WalletConnect; hot keys optional and capped.
- Bank: read (balances/transactions) via an aggregator adapter first; payments via provider adapters later.
- Prompt-injection defence: untrusted content is tagged; tool calls derived from it cannot reach money or
  message-sending tools without explicit owner approval.

### 4.3 Trust model
Open source (MIT), reproducible builds, signed releases, SBOM, zero telemetry, egress allowlist visible
in the UI, hash-chained audit log the user can export and verify, SECURITY.md + public threat model.

## 5. Ranked backlog (biggest change → smallest)

Sizes: XL > 3 weeks · L 1–3 weeks · M 3–7 days · S ≤ 2 days. Biggest-first also matches dependency
order (later epics build on E1/E2).

| # | Epic | Size | Summary |
|---|---|---|---|
| E1 | **Agent runtime 2.0** | XL | Planner/executor loop with tool use, durable resumable jobs, model router, MCP tool bus, sub-agents → skills, eval harness for agent tasks |
| E2 | **Guardian security core** | XL | Separate process, secret vault, policy engine, egress gate, hash-chained audit log, sandboxed shell, threat model, injection defences |
| E3 | **Money: bank + crypto** | XL | Account adapters (crypto watch → sign via HW wallet; bank read → pay), approval flows with 2nd factor, reconciliation, alerts |
| E4 | **Online business engine** | L | Generalise the Etsy agents: store setup (Shopify/Etsy/Gumroad/Stripe), catalogue, orders/fulfilment, customer replies, bookkeeping export |
| E5 | **Web operator** | L | Playwright-driven arbitrary web tasks, session vault in Guardian, captcha/2FA hand-off to owner |
| E6 | **Marketing & social** | L | Multi-platform posting/scheduling (official APIs), content generation, replies/DM triage, analytics |
| E7 | **Messaging gateway** | M | Pluggable channels: Telegram, WhatsApp Cloud API, Signal, SMS; progress updates, Q&A, approvals with 2nd factor |
| E8 | **Memory 2.0** | M | Personal + business knowledge, embedding search, user profile/preferences, forget/export controls |
| E9 | **Trust & transparency** | M | Reproducible builds, signed releases, SBOM, no-telemetry test, public threat model, audit-log verifier |
| E10 | **Cockpit UI refresh** | M | Live job view, approvals inbox, policy editor, egress/audit viewers |
| E11 | **SDLC & quality infra** | M | CI (pytest, vitest, Playwright e2e), CodeQL, gitleaks, branch protection, PR template, coverage gate |
| E0 | **Repo hygiene** | S | E0.1 reconcile owner's local uncommitted work + 10 missed commits; E0.2 fix install/lockfile + 5 critical vulns; E0.3 docs |

**Exception to biggest-first (builder's call):** E0 and the CI part of E11 run as "sprint zero" inside
E1's first PRs, because the SDLC needs tests and CI in place before feature code lands.

Each epic is broken into stories (one PR each) in its own plan when it starts. E1 goes first.

## 6. SDLC per story
1. Story spec with acceptance criteria on the GitHub issue.
2. Implementation plan.
3. Tests first (TDD): unit + integration; agent evals for behaviour.
4. Implement → self-review → independent code review (plus security review for E2/E3/E5/E7).
5. CI green: lint, types, tests, CodeQL, gitleaks, coverage ≥ 80% on new code.
6. PR → squash-merge to protected `main`; changelog entry.
7. Per epic: threat-model update and an analysis write-up (what shipped, risks, metrics).

## 7. Left to the builder
Library picks inside each epic (job queue, embeddings model, wallet SDKs), story breakdown, test tooling
details, UI layout — decided in each epic's plan and called out in its PR.

## 8. Needs the owner later (not blocking E1)
Provider accounts and verification: bank aggregator (e.g. Plaid), WhatsApp Business, Telegram bot token,
Anthropic API key (optional), Stripe. Which banks/chains to support first is decided in the E3 plan.
