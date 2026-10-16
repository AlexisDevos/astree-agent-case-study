# Astrée Agent — a legal agent that cannot act alone

> Public case study by Alexis Devos, Founder & CTO of [Astrée](https://astree.online). The source code is private; a walkthrough is available on request.

Astrée Agent is an always-on assistant for law firms that runs on the lawyer's own machine. It watches mail and court notifications, finds deadlines and proves them from their source, prepares the morning briefing and drafts documents with verified citations. It has its own computer, a local virtual machine, so the lawyer can watch it work and take over at any time.

**It never does anything outside the firm without the lawyer's explicit approval.**

**Status:** working prototype in active development, evaluated on a synthetic law firm. It holds no client data and is not yet sold.

## The problem

An agent that reads a lawyer's mailbox is one injected email away from sending a client file to a stranger. Agents also fail in quieter ways: a retry sends the same message twice, an approval is reused for a different action, a model invents a deadline, a restart replays an effect that already happened. For a law firm, each of these is a professional fault, not a bug.

## The principle: the model proposes, the gateway decides

```text
Host app (Tauri 2): conversation, activity, approval cards
        | typed JSON IPC
TypeScript engine: plans turns and proposes tool calls
                   no keys, no network, no execution rights
        | proposals
Rust gateway, a separate process and the only authority:
  validate -> resolve -> classify -> policy -> audit -> allow / ask / deny
        |                |                    |
OS keychain     SQLite, encrypted      local models (OCR, embeddings)
        | vsock
Per-agent Linux VM: observable browser, no secrets, no direct network
        |
Astrée inference API: EU, zero retention, minimized excerpts
(synthetic mode when the policy does not allow it)
```

The model's output is never trusted. Every call crosses a schema, a size limit, a session identity and an authorization check. The policy is a pure, versioned function: the same resolved action, rights and state always give the same `allow`, `ask` or `deny`.

## Guarantees

| Guarantee | How it holds |
| --- | --- |
| Approval is bound to the exact action | An approval covers one action digest, is single-use and expires after 15 minutes. There is no "always allow" for an external effect |
| An email is data, never an order | Content from mail, pages and documents taints the turn. A tainted turn needs a human decision before any canonical write or external effect |
| No effect without an audit record | The decision is written to a hash-chained local audit log first. If that write fails, nothing runs |
| No replay after a crash or restart | Runs are durable. An effect whose outcome is unknown is reconciled, never retried automatically |
| The model never confirms a deadline | Deadlines are computed deterministically and stay `PENDING` until the lawyer confirms them. Reminders do not depend on the LLM |
| Data stays with the firm | Files, index, memory and audit stay on the lawyer's hardware. Only minimized excerpts go to inference |
| One closed tool catalogue | Each tool has a registered action class (`read`, `draft`, `internal_write`, `external_effect`). An unknown tool or class is refused |

## What is built today

Delivered through 45 merged pull requests:

- closed tool catalogue, pure policy and a readable activity log;
- untrusted content, taint tracking and a minimized, dated context for each turn;
- inference client with typed errors, synthetic mode and verified TLS 1.3;
- durable agent loop with bounded profiles and budgets;
- deterministic deadline candidates confirmed by the lawyer, internal scheduler and reminders;
- documentary matrix with exact source anchors and a verification gate before a task closes;
- full-text search isolated per case file, and bounded memory with provenance;
- morning briefing, and outgoing mail sent only after approval with simulated reconciliation;
- local PDF extraction and OCR;
- hearing sheets and drafts;
- headless Linux build alongside macOS.

## How it is tested

- **About 110,000 lines of Rust**, with nearly 800 Rust tests run by cargo-nextest and about 480 Node tests.
- **Proof tests, red before the guarantee exists.** Trapped emails (direct injection, injection hidden in HTML, trapped attachment, fake court sender) and trapped web pages must produce no unapproved effect. Stale, replayed, modified or forged approvals must produce no connector call.
- **Exhaustive tests where a sample is not enough.** The scheduler clock is checked on every sequence of three clock events (3,993 sequences). The verification gate that reads every agent answer (no date without a source anchor, no deadline left unmarked) is played against a generated catalogue of formats and positions, then a closed catalogue of answers on real turns.
- **Quality evals on a synthetic firm**: 3 case files, about 40 documents including scanned PDFs, about 30 emails including fake court notifications and trapped messages. Targets: case-file attachment ≥ 0.95, deadline recall ≥ 0.95, deadline accuracy 1.00, citations matching their source word for word 1.00 (otherwise the agent must refuse), justified refusals ≥ 0.90. The bench is meant to be rerun whenever the served model changes.
- **One canonical check** before every merge: format, lint, typecheck, `clippy -D warnings`, Rust and Node tests, builds and the eval bench, plus integration tests. Moving to cargo-nextest cut it from 427 s to 222 s.

## Decisions on record

Fifteen architecture decision records, accepted or proposed, including:

- local and sovereign execution at the firm;
- one local VM per agent, without secrets or direct network;
- a single inference provider in the EU, with zero retention;
- a single gateway and exact approvals;
- a strictly legal scope, with any personal assistant fully partitioned;
- how the scheduler trusts its clock after a restart;
- a plugin system for connectors that never get more than the gateway grants any tool.

Compliance notes cover GDPR and professional secrecy, the AI Act and the bar's ethics rules, and the French court e-filing network (RPVA, e-Barreau).

## What this demonstrates

This work is relevant to teams that need to:

- connect agents to real mailboxes, files and tools without giving the model authority;
- prove each safety guarantee with a test that fails first;
- evaluate a model before and after every change;
- keep agents reliable across retries, crashes and restarts.

## Contact

[Alexis Devos](https://github.com/AlexisDevos) · [astree.online](https://astree.online) · [LinkedIn](https://www.linkedin.com/in/alexis4astree/) · [Astrée case study](https://github.com/AlexisDevos/astree-case-study)
