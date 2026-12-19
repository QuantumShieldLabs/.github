# QuantumShield Labs

**What can the network learn from an encrypted conversation?** QuantumShield Chat is a research project that aims to minimize what an adversary can learn about who communicates with whom, when and how often. We’re developing hybrid post-quantum encryption for message content and investigating **Katzenpost/Pigeonhole (KP)** for delivery. The Katzenpost mixnet mixes traffic to make timing harder to correlate. Pigeonhole lets a sender leave an encrypted message for the recipient to retrieve through the mixnet.

[Explore the app preview](https://quantumshieldlabs.org/preview/) · [Read the project status](https://quantumshieldlabs.org/progress/) · [Examine the protocol evidence](https://github.com/QuantumShieldLabs/qsl-protocol/blob/main/docs/public/INDEX.md)

[![QuantumShield Chat v7 with a sample conversation and simulated delivery marks.](https://quantumshieldlabs.org/images/desktop-v7/msg-01-conversation.webp)](https://quantumshieldlabs.org/preview/msg-01/)

*Approved v7 design preview. The conversation, delivery marks and network connection are simulated. The layout and steps will change as we integrate features. The public prototype supports local vault, invitation and contact workflows. Desktop messaging is still in development.*

## What does a delivery mark reveal?

A contact’s laptop can be asleep when the network stores a message. A later authenticated receipt can tell the sender that the device processed it. A person might open the conversation hours later. Our [delivery-receipt research note](https://quantumshieldlabs.org/technology/delivery-receipts/) follows that distinction through the proposed design and explains what we plan to measure.

## Where the research stands

We’re testing whether the same vault can reopen after an interruption and whether a user can finish their first identity backup after restarting the app. The [technical roadmap](https://quantumshieldlabs.org/progress/roadmap/) distinguishes focused development checks from completed milestones. Full vault qualification, an exchange of confirmed messages in both directions over KP and an independent security audit remain ahead. [Project status](https://quantumshieldlabs.org/progress/) · [Source and evidence](https://quantumshieldlabs.org/resources/)

## Explore and contribute

| If you want to… | Start here |
|---|---|
| Review the protocol | Compare the expected results in a [published hybrid message-key vector](https://github.com/QuantumShieldLabs/qsl-protocol/blob/main/inputs/suite2/vectors/qshield_suite2_mk_hybrid_vectors_v1.json) with its cited specification sections. |
| Review the desktop experience | Open the [QSL Desktop prototype](https://github.com/QuantumShieldLabs/qsl-desktop) or [review the delivery marks on screen MSG-02](https://github.com/orgs/QuantumShieldLabs/discussions/60#user-content-msg-02). Which mark was unclear, and what did you expect it to mean? |
| Understand the existing relay | Inspect the [mailbox and invitation service](https://github.com/QuantumShieldLabs/qsl-server) and what its operator can observe. |
| Review file storage | Follow the [encrypted-object service](https://github.com/QuantumShieldLabs/qsl-attachments) through upload, commit and recovery. This service has its own contract. |

QSL is research-stage software. Independent audit and production qualification remain open. Use synthetic data for development. Do not use QSL for safety-critical communications. Security-sensitive findings belong in the affected repository’s private reporting process. [Security policy](https://github.com/QuantumShieldLabs/.github/blob/main/SECURITY.md) · [Project claim boundaries](https://github.com/QuantumShieldLabs/qsl-protocol/blob/main/docs/public/SUITE2_TRIPLE_RATCHET_CLAIM_BOUNDARY.md)

The four code repositories identify their license as `AGPL-3.0-only`. Each repository’s license governs its source.
