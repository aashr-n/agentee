# Existing landscape

*Compiled 26 December 2026. Design reference only; none of these projects has been audited. Decisions live in [architecture.md](../architecture.md).*

| Project | Borrow | Skip |
|---|---|---|
| **[IronClaw](https://github.com/nearai/ironclaw)** (NEAR AI, Rust) | Credentials injected at the network boundary; Wasmtime sandboxing later | Large always-on system tied to one cloud |
| **[NanoClaw](https://github.com/qwibitai/nanoclaw)** (TypeScript) | Small enough to read in an afternoon | TypeScript and Docker don't fit Rust TEE SDKs |
| **[ZeroClaw](https://zeroclaw.com)** (Rust) | Lean static binary, approval gates, tool receipts | Always-on local daemon, not short-lived jobs |
| **[OpenClaw](https://github.com/openclaw/openclaw)** (TypeScript) | Proof that people want proactive personal agents | Too large and broadly permissioned to verify |
| **[Confer](https://confer.to)** (private AI assistant) | Passkey-rooted keys, Noise transport into TEEs, "Signal for AI" clarity | Chat-first, without phone-signed actions |
| **Private coding agents** (Lumo Code, OpenCode + Tinfoil, Claude Code + Privatemode) | Evidence that TEE inference works with tool-calling loops | Protect inference, not local permissions or approvals |
| **Mainstream agents** (OpenAI Dots, Meta Muse, Claude Duet) | The UX benchmark: morning brief, triage, drafts, calm nudges | Centralized data and policy-promised approvals |
| **Hardware wallets** (Clear Signing) | What you see is what you sign | Crypto-only UX; adapt it to plain-English actions |
