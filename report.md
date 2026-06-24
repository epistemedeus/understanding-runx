# Support action report — "Give runx some love" (Frantic bounty #49)

## What I did
I wrote and published an original, independent **explainer** for [runx](https://github.com/runxhq/runx), the governed runtime for agent skill workflows. It is a public GitHub repository with a substantive README that orients a developer on what runx is and why it matters.

- **Public URL:** https://github.com/epistemedeus/understanding-runx
- **Type:** an original, relevant repo/README that explains and mentions runx.

## What it covers
- The problem: agent work narrated in prose is not verifiable evidence.
- runx's answer: skills execute *inside* the runtime, which emits a signed `runx.receipt.v1` receipt (Ed25519) — the claim and the proof are the same object.
- The receipt quickstart and production signing keys (from the project's own `docs/getting-started.md`).
- `runx export claude|codex`: how governed skills become orchestrator-native skills whose `allowed-tools` are locked to the runx binary — "the agent brings the judgment; runx admits the authority, performs the act, and returns a signed receipt."
- The `plan -> harden -> approve -> build -> review -> complete` lifecycle and its adversarial completion gate.
- Why it matters: verifiable agent work is what lets strangers pay for it (e.g. Frantic verifies deliveries against receipts).

## Why it is useful (acceptance mapping)
- **Useful to a reader / future contributor:** runx's own README is currently a placeholder; this gives an accurate, fast orientation before reading source.
- **Reachable by a stranger:** public GitHub repo, no login required.
- **Original, not a duplicate, not screenshots-only, not star-only, no reciprocal-star ask, on-topic:** the artifact is entirely about runx and is synthesized only from runx's public docs and contract.

## Accuracy
All technical claims are drawn from runx's own `docs/getting-started.md`, `docs/agent-skills.md`, and `AGENTS.md`. No capabilities were invented; the README invites corrections via issues/PRs.
