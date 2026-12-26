# Architecture

*Design only. No runtime code has been written or audited yet. See the [README](./README.md) for the goal.*

## Approach

Build a small custom Rust workspace instead of forking an existing agent. An LLM tool loop is only a few hundred lines; daemons, UIs, connectors, and plugin marketplaces are what bloat a Trusted Computing Base (TCB) and hurt reproducible builds. The [landscape notes](./research/landscape.md) cover what to borrow.

## The three crates

Watch and Execute are separate binaries, so LLM SDKs, HTML/email parsers, and inference-provider dependencies aren't even compiled into Execute.

1. **`agentee-core`** *(no network, no LLM)*: canonical action types, signed policy and lease schemas, signature verification, and monotonic counter / anti-rollback logic.
2. **`agentee-execute`** *(no AI)*: checks the phone's signature, or a signed standing rule and its counters. It then decrypts one scoped credential, performs the exact action, writes a signed receipt, and exits. It should be small enough to read in 20 minutes.
3. **`agentee-watch`** *(the only place AI lives)*: a minimal typed tool-calling loop over Tinfoil's Rust SDK, behind an adapter trait for other providers. It has read-only mail and calendar tools, and its turn, token, byte, and time caps are enforced outside the prompt.

Rough target for these three crates: 1,500–3,000 lines. **This is not the size of the whole trusted system**, which also includes the parts below.

## Not designed yet

These parts have no home in the three crates, and may be the hardest to build:

- **Key release:** how independent operators check a job and release their key shares.
- **Attestation checking:** who verifies Agentee's own enclaves, and against which approved measurements.
- **Wake scheduling:** what starts each job, and what the scheduler learns.
- **State storage:** where encrypted state lives, and what anchors rollback protection.
- **Phone signer:** action display, Secure Enclave keys, leases, and build approval.

## Rules

### Watch never holds a write credential

Gmail has no draft-only permission: [`gmail.compose` and `gmail.modify` both allow sending](https://developers.google.com/workspace/gmail/api/auth/scopes). A compromised Watch holding either one could send email.

- Watch gets read-only credentials, such as `gmail.readonly`.
- Drafts and labels stay in Agentee's own encrypted state.
- Only Execute holds a credential that can write or send. Copying a draft or label into Gmail goes through Execute too.

### Tool calls are requests, never permissions

Limits live in a user-signed policy outside the LLM. The agent can't raise its own limits; it can only propose a change, shown as an exact old → new diff. Untrusted text must never look like a system justification.

### Three buckets

1. **Free:** reading, private digests, and drafts or labels inside Agentee's own state.
2. **Standing rules:** signing a rule *is* the approval for actions that fit it. Rules are narrow and expiring, and Execute enforces them using typed fields and counters. Each job receives only the data it needs.
3. **Everything else:** a batched notification, a review of the exact action, then a Secure Enclave signature. What you see is what you sign.

AI may rank items and reduce noise, but it never acts as a permission gate.

### Credentials stay at the network boundary

OAuth tokens, SMTP passwords, and payment keys never appear in prompts, tool outputs, or logs.

### No open-web access for private jobs

Inbox and background jobs have no open-web access, and the inference provider's built-in web search stays off.

## Anti-patterns

- Putting LLM classifiers in the security boundary ("does this action look safe?").
- Asking users to approve raw mechanisms (`curl`, shell commands, regex globs) instead of typed effects (`Send email to X`).
- Giving the cloud agent a general logged-in browser.
- Using one company account for all the "independent" key-splitting operators.
- Optimizing attestation before proving that confidential models can handle messy inbox work.

## Build plan

1. **Test model quality.** Use a small throwaway script to compare Tinfoil, NEAR AI Cloud, and Privatemode on messy email triage, drafting, and tool calling.
2. **Design the `agentee-core` schemas:** email and calendar actions, limits, leases, and anti-rollback state. Study IronClaw's credential boundary first.
3. **Build one complete loop** with simulated attestation and a command-line signer: read an inbox, draft a reply, approve it, send exactly that reply, and shut down.
4. **Design the missing parts** listed above.
5. **Move to real TEE hardware** and attack the system.

## Later

Not needed for the first milestone:

- **Shared hosting:** stateless multi-tenant TDX workers with a shared three-operator quorum. A rough, untested estimate is $1–$2 per user per month plus tokens. Keep jobs stateless from the start so this stays possible, with self-hosting as the escape hatch.
- **Public web lane:** a separate stateless search/fetch worker with no inbox, identity, or cookies, behind a shared proxy.
- **Handoff:** deep links to the user's own browser, or a capped virtual card.
- **Plugins:** `wasm32-wasip2` sandboxing via Wasmtime, once third-party tools are actually needed.
