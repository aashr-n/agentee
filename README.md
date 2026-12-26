# Agentee

**A personal AI agent you can verify, not one you have to take on faith.**

Think Signal, but for AI agents: private by default, open to inspection, and simple enough for everyone.

*Open source. Currently a design, not a finished product.*

## The goal

Signal made private messaging feel like ordinary messaging. We want to do the same for personal agents: get as close to the ideal as current technology allows, and move closer as it improves.

The ideal is an agent that knows your life and works while you sleep, while **nobody else can read your data, and nothing consequential happens without your approval**, given either for the exact action or through a narrow, expiring rule you signed in advance.

## The problem

A useful agent needs your email, calendar, accounts, and memory all in one place. Today that usually means building a central honeypot on an always-on cloud service—and trusting its operator, its servers, and its resistance to every malicious email it reads.

## How it works

Agentee wakes up, does one small job inside sealed hardware, saves its encrypted state, and disappears. Your phone holds the authority.

1. **Watch.** A short-lived, read-only agent checks for something useful, saves drafts in Agentee's own encrypted storage, and proposes everything else. It never holds a credential that can send or change anything in your accounts.
2. **Approve.** Routine actions run under rules you signed in advance, with hard limits and an expiry date the agent can't edit. Everything else goes to your phone, where you sign the exact action with a key that never leaves the Secure Enclave.
3. **Execute.** A tiny, non-AI executor checks your signature and limits, performs only that exact action, returns a receipt, and shuts down.

To you, routine work stays in drafts or inside your signed rules, and anything else consequential is a tap.

## Our principles

- **Private by default.** Your data is decrypted only on your devices or inside attested hardware (TEEs), including when the AI model reads it. Bring your own API key for any supported TEE provider; Agentee verifies the provider first, and if a check fails, nothing is sent.
- **Verified, with no operator to trust.** Keys are split across independent operators, so no one of them, including us, can unlock your data alone. Builds are reproducible and publicly logged, and your phone checks that servers run the published build. In strict mode, new versions get no access until you approve them.
- **You hold the off switch.** Access and resource budgets run on expiring leases from your phone that the agent can't change itself. Stop renewing them and the agent goes dark.
- **Assume the agent can be fooled.** Watchers can't write to your accounts, network access is denied by default, and approvals can't be altered or reused.
- **Collect almost nothing.** Fixed wake schedules, padded storage, and content-free notifications limit what metadata reveals.

You can use a shared hosted pool—cheaper, and harder to single out—or run everything on your own hardware with no cloud compute at all.

## Where today's technology falls short

| The ideal | The closest we can get today | What could close the gap |
|---|---|---|
| Servers compute without ever seeing data | Data is visible only inside attested TEEs | Practical encrypted computation (FHE or MPC), or capable models on your phone |
| No hardware to trust | Keys split across operators and chip vendors; each job sees only the data it needs | Open, verifiable secure hardware |
| An agent that can't be fooled | Strict limits on what a fooled agent can do | Models that reliably resist prompt injection |
| No third party sees your data | Agentee is designed to add no new readers, as long as the TEEs hold, but services like Gmail still see what they hold | End-to-end encrypted services |

So this isn't perfect zero trust. You still rely on chip makers, the physical security of the machines, your phone, and correct code. Signal's cryptography gives a stronger guarantee than TEEs can. We'll say so plainly, and replace each assumption when something better becomes practical.

## First milestone

One complete loop: read an inbox, draft a reply, approve it with a signature, send exactly that reply, and shut down.

Before building it, we'll test whether confidential models can handle real inbox triage. The [build plan](./architecture.md#build-plan) has the full order. We'll publish the threat model and attack the system with prompt injection, replayed approvals, and rolled-back state.

## Documents

- [Architecture](./architecture.md): design decisions, open gaps, and the build plan
- [Landscape](./research/landscape.md): what to borrow from existing projects
- [Inference providers](./research/providers.md): which confidential AI providers fit

**Don't trust us. Verify.**
