# Possible inference providers

*Checked 25 December 2026, from provider docs and public endpoints. No provider is approved yet: I had no API keys, sent no prompts, and did not validate any attestation signatures end to end.*

## Short answer

1. **Tinfoil: build the first integration here.** It has a Rust SDK that verifies before sending, and strong published evidence.
2. **Privatemode: the best match for Agentee's strict rules.** The client can pin the whole deployment, so no server change is accepted without approval.
3. **NEAR AI Cloud: a good third option**, if we supply our own list of approved software measurements.

Venice is usable only through its newer protocol. Phala and Chutes don't fit strict mode as they stand. OpenAI's private option is still a preview.

## What a provider must do

- **A. Attested CPU and GPU**, with evidence our own code can check.
- **B. Encryption that ends inside verified enclaves**, never at an ordinary server.
- **C. The whole request protected**, including tool definitions, tool calls, and tool results. For an agent, that's where the email is.
- **D. Known software:** public code, reproducible builds, and versions we can pin.
- **E. Fail closed:** if a check fails, nothing is sent.

## Comparison

| Provider | A. Hardware | B. Encryption ends at | C. Whole request | D. Known software | Verdict |
|---|---|---|---|---|---|
| **Tinfoil** | Yes; the enclave checks the GPU | Attested router, then attested model | Yes | Strong, with a pinning gap | **First integration** |
| **Privatemode** | Yes; the worker checks the GPU | Attested model worker | Yes | Strongest: full deployment can be pinned | **Strict-mode target** |
| **NEAR AI Cloud** | Yes | Model enclave, with E2EE v4 | Yes, with v4 | We must supply the policy; weights not proven by default | **Candidate** |
| **Venice (`near-v4`)** | Yes, through NEAR | Model enclave | Yes | Same gaps as NEAR | **Conditional** |
| **Venice (`v1`)** | Yes | Model enclave | **No** | Client must check | **Reject** |
| **Phala** | Varies by upstream | Phala's attested gateway | Only selected fields in E2EE | Varies by upstream | **Not for strict mode yet** |
| **Chutes** | Yes, for TEE models | Model instance | Yes | Measurement list comes from Chutes | **Not for strict mode yet** |

E (fail closed) is documented for the Tinfoil SDK, a pinned Privatemode proxy, and Phala's gateway. For the others, our adapter must enforce it.

## Provider notes

### Tinfoil

- The SDK verifies attestation and public build records on the client before sending, without relying on a Tinfoil service. [[docs]](https://docs.tinfoil.sh/verification/verification-in-tinfoil)
- Enclave images are reproducible, and model weights are checked against a pinned hash. [[architecture]](https://docs.tinfoil.sh/verification/attestation-architecture)
- It is unusually open about its limits, including physical attacks and visible metadata. [[security]](https://docs.tinfoil.sh/security)
- **Main gap:** the client verifies the router, and the router verifies the model enclaves. From the docs, pinning the router fixes *which project* serves each model, but not the exact model release. Ask Tinfoil whether that can be pinned too.
- **Setup rule:** keep its web search off, because queries go to outside providers.

### Privatemode (Edgeless Systems)

- Request bodies are encrypted from the client to the attested worker, using a post-quantum hybrid key exchange. [[encryption]](https://docs.privatemode.ai/security/encryption/)
- A single manifest defines the software, model weights, and even the **specific physical machines** allowed. [[manifest]](https://docs.privatemode.ai/security/attestation/manifest/)
- **Setup rule:** pin the manifest. By default, the client accepts new versions published by Edgeless.
- **Gaps:** the options I found are a proxy and a JavaScript SDK, not Rust. The code is public for auditing, but [not under an open-source license](https://github.com/edgelesssys/privatemode-public).

### NEAR AI Cloud

- E2EE v4 seals the full request to the model's attested key, so NEAR's gateway can't read it. [[E2EE]](https://docs.near.ai/cloud/guides/e2ee-chat-completions)
- It has a Rust SDK. [[Rust]](https://docs.near.ai/cloud/inference-sdk/rust)
- **Gaps:** checking software origin is optional, and proving the model weights needs extra evidence. [[model attestation]](https://docs.near.ai/cloud/verification/cloud-api/model-attestations)
- **Setup rules:** require E2EE v4, ephemeral model keys where supported, and approved measurements. Allow only named TEE models, since the same API also serves closed models without E2EE.

### Venice

- **`v1` fails C.** Only `user` and `system` messages are encrypted, and Venice says tool definitions are not. [[guide]](https://docs.venice.ai/guides/features/tee-e2ee-models)
- **`near-v4` fixes this** by sealing the full request. Five of the ten E2EE models listed today support it. [[migration]](https://docs.venice.ai/guides/features/e2ee-migration)
- Venice's sample `v1` code trusts the server's own `verified: true` answer. We must not.
- It adds a middleman in front of NEAR. One possible benefit is its account-free wallet payment, which may reduce identity linking.

### Phala

- The gateway is attested, pins verified upstreams, and signs a receipt for each response.
- **Its E2EE ends at the gateway**, which handles plaintext inside a TEE. [[E2EE]](https://docs.phala.com/phala-cloud/confidential-ai/confidential-model/e2ee-encryption)
- Phala says its proof doesn't imply that every upstream proves GPU binding, model weights, or the same software measurements. [[verification]](https://docs.phala.com/phala-cloud/confidential-ai/verify/overview)
- Its open-source **dstack** is still worth evaluating for Agentee's own TEEs. That's a separate decision.

### Chutes

- TEE models support post-quantum end-to-end encryption, and evidence is public.
- **The standard Python transport and local proxy don't check hardware evidence.** That takes a separate tool. [[docs]](https://chutes.ai/docs/core-concepts/security-architecture)
- GPUs are supplied by a network of independent miners. That makes physical attacks a bigger worry than in a controlled data center.

### OpenAI and Anthropic

- **OpenAI:** Private Inference is listed as an [API preview](https://openai.com/business/private-intelligence/). I found no public attestation format or client verification guide. Worth watching, because it could bring closed models to strict mode.
- **Anthropic:** I found [published research](https://www.anthropic.com/research/confidential-inference-trusted-vms), but no customer API with attestation.

## What I tested live

| Check | Result |
|---|---|
| NEAR gateway, Phala gateway, Venice `v1` model | Returned Intel TDX quotes containing my fresh nonce (hashed, in Phala's case), with debug mode off |
| Tinfoil router | Public list of served models and enclaves, with no verification errors reported |
| Chutes | Public measurement list; 17 of 32 listed models marked confidential |
| Privatemode | Docs only |

This shows the evidence is available and fresh. It doesn't prove the quotes are genuine, because I didn't check their signatures or measurements.

## Risks no provider removes

- **Physical attacks.** [TEE.fail](https://tee.fail) showed that someone with physical access can extract keys and forge attestations. Prefer known data centers and machine allow-lists.
- **Metadata.** Providers can still see the account, timing, model, and approximate size of requests.
- **Bugs** in the attested code, and side channels.

## Before approving one

1. Verify the full chain with our own code: signatures, measurements, debug mode, firmware version, GPU, and key binding.
2. Send a tool call with a marker string through a logging proxy, and confirm the marker never appears in plaintext.
3. Tamper with the nonce, key, and measurement, and confirm that nothing is sent each time.
4. Rebuild the published image and compare its measurement.
5. Test model quality and tool calling on real Agentee tasks.
6. Review pricing, terms, and logging. This document doesn't cover them.
