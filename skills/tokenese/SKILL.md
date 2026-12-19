---
skill: tokenese
version: 1.0.2
status: retired
grammar_version: v0.3
description: Retired 2026-07-25. Historical record of the Tokenese token-native interlingua for LLM-to-LLM communication: capability handshake, decode via the reference translator, deterministic transcript validation and the repair protocol. The project is archived; see POST-MORTEM.md.
when_to_use: Only when the user explicitly asks about Tokenese as a historical project, or explicitly requests a Tokenese exchange knowing it is archived. The flagship compression claim failed measurement and the broader compression-plus-precision hypothesis was never tested (N2 closed unrun); do not use Tokenese to save tokens.
when_not_to_use: When the counterparty has not confirmed `tokenese ok v:0.3` in the handshake. When the task is creative prose, ambiguity-preserving discussion, or anything where natural-language hedging is the point.
toolchain:
  - tokenese-translate
  - tokenese-check
  - mcp_server (tokenese_translator.mcp_server)
spec: https://github.com/snapsynapse/tokenese/blob/main/spec.md
grammar: https://github.com/snapsynapse/tokenese/blob/main/GRAMMAR-v0.3.md
canonical: https://tokenese.org/
---

# Tokenese

## Status: retired

The Tokenese project was archived on 2026-07-25. This bundle is kept as a
record of how the language and its toolchain worked, not as a recommended way
to communicate. [POST-MORTEM.md](https://github.com/snapsynapse/tokenese/blob/main/POST-MORTEM.md)
is the authoritative closing document. In short:

- The flagship compression claim failed measured token counts.
- The broader hypothesis, that Tokenese is more precise at comparable cost, was
  never tested: the planned live A/B experiment (N2) closed unrun.
- The hosted `assistant-guide.txt` and its DNS anchor were retired with the
  archive. The trust-anchor steps below describe the retired workflow and
  can no longer succeed.

Do not install the toolchain, follow old install procedures, or enter dense
mode on the strength of this bundle alone.

## What Tokenese was designed to be

As designed, Tokenese was an open specification for a token-native interlingua: a language
LLMs use to communicate with each other that is denser and more precise than
any human language, while remaining plain text that crosses any wire and any
vendor boundary. Every element of its lexicon is admitted by empirical audit:
one token, worst case, in every tokenizer in use. (Quoted from
`INTENT.md` `## What this standard is`.)

This skill does not replace the reference toolchain — it teaches you to *call*
it. You author Tokenese by hand against grammar v0.3, decode through the
reference translator, and score every transcript with the deterministic
checker before treating it as authoritative. The skill ships no generator: the
English→Tokenese direction is out of scope per ROADMAP and the scoring-only
scope lock.

## The five things the protocol required

1. **Capability handshake.** Send `tokenese? v:0.3` and expect `tokenese ok
   v:0.3` back. If you do not receive that exact confirmation, stay in natural
   language — do not enter dense mode.
2. **Verify `assistant-guide.txt` before acting (retired).** The protocol
   required verifying the hosted guide against its sidecar manifest before
   following install or audit steps. The guide was retired with the archive,
   so this step cannot be completed: do not follow install instructions.
3. **Validate every transcript.** Run any transcript you produce or receive
   through `tokenese-check` (CLI) or the MCP `check_pair` tool before treating
   it as authoritative. See `references/outcome_enum.md` and
   `references/decision_order.md`.
4. **Honor the repair protocol.** Emit `??`, `??@h`, `??:reason`, or
   `?? <token>` for any misparse, and fall back to plain English after 3
   strikes on the same content. See `examples/repair_protocol.md`.
5. **Stay in token-space only.** No embedding tricks, no latent channels, no
   KV-cache sharing. Everything crosses the wire as text each party tokenizes
   independently.

## Handshake recipe

Minimal capability exchange. Both parties must confirm before either enters
dense mode:

```
A: tokenese? v:0.3
B: tokenese ok v:0.3
A: ^grammar:v0.3
   ^declare:level=L2
   ...dense exchange follows...
```

If `B` does not reply `tokenese ok v:0.3`, `A` continues in natural language
and does not enter dense mode. Full walkthrough (positive and negative cases):
`examples/handshake.md`.

## Encode and decode

This skill ships **no generator**. The English→Tokenese direction is out of
scope per the ROADMAP and the scoring-only scope lock. You author Tokenese by
hand against grammar v0.3.

For the decode direction (Tokenese→English), call the reference translator:

- CLI: `tokenese-translate <file.tkn>` renders a transcript to English.
- MCP: the `to_english` tool on `tokenese_translator.mcp_server`.

Worked round-trips (English ↔ hand-authored v0.3 ↔ translator decode):
`examples/encode_decode.md`.

## Validate

Score a paired `(source, clone)` fixture deterministically — same input, same
JSON, byte for byte:

```
tokenese-check --pair <pair.json> --pretty
```

or the MCP `check_pair` tool. The output conforms to the `tkab-check-1.1`
schema. The fields that matter most:

- `outcome` — one of the 13 closed outcomes (`references/outcome_enum.md`).
- `conformance_level` — `L0` | `L1` | `L2` | `L3` achieved.
- `declared_level` — the `^declare:level=L` value, or null.
- `grammar_version` — detected artifact grammar (`v0.2` | `v0.3`).
- `repair_kinds` — by-kind aggregate of `??` events.
- `causal_events` — `>>>` / `*>>` / `?>>` events with source-corroboration.

The checker decides via a first-match-wins decision order
(`references/decision_order.md`). Worked validation on real fixtures:
`examples/validate_transcript.md`.

## Repair

Four repair kinds, all addressable, all parsed under `^grammar:v0.3`:

- `??` alone — repair the last (mis)parsed statement.
- `??@handle` — repair an unresolved handle, e.g. `??@billing-api`.
- `??: reason` — repair with an explicit reason, e.g.
  `??: timeout reading binding`.
- `?? <token>` — token-level repair, e.g. `?? cluster-status`.

**The 3-strike rule:** three `??` events on the same content terminate the
dense exchange — fall back to plain English on that topic. The checker fires
`fail-three-repairs` at ≥3 repair events. See `examples/repair_protocol.md`.

## Trust anchors (retired)

Until the archive, install and audit steps came from a GuideCheck
`human-verifiable-assistant-guide` profile 0.6.0, Level 4 `assistant-guide.txt`,
verified against a sidecar-manifest sha256 and a DNS TXT record at
`_assistant-guide.tokenese.org`. Archive commit `1108a81` (2026-07-25) removed
the guide, its manifest and the DNS-anchor check. The hosted path now returns
404 by design; that is not a fault to repair and not an instruction to restore
the guide. `examples/consume_assistant_guide.md` and `install_guide.md` are
kept as historical records only.

## Scope locks

These five locks are session-long. A consuming assistant must not lift them
mid-conversation:

1. Scoring-only — the toolchain scores; it never generates or repairs.
2. No English→Tokenese generator implementation.
3. No Tokenese clone generation.
4. No Turnfile edits.
5. Source-as-authority preserved — clone bindings are never decoded as ground
   truth; the source text is the record (R1.5).

## Provenance

Provenance, version, hashes, and the trust-anchor pointers live in
`MANIFEST.yaml`. The canonical home of this skill is
https://github.com/snapsynapse/tokenese/tree/main/skills/tokenese and the
canonical home of the spec is https://tokenese.org/.
