# Lethe — system architecture (public overview)

High-level map of how Lethe works. The product's source and its full
architecture-decision record — 50+ written ADRs, each frozen before its code
was written, each marked built / frozen / not-implemented — live in a private
repository. This overview summarizes them and deliberately never claims more
than the code does; ADR numbers below are references into that record.

## Stack

- **Web app:** Next.js on Vercel — the entire product surface.
- **Cloud:** Supabase (Postgres + auth) — holds *derived* data only.
- **Extraction:** a TypeScript, provider-agnostic pipeline (DeepSeek is the
  default provider for cost; Anthropic supported). The Python engine that
  pioneered the extraction contracts remains the benchmark reference, not the
  runtime.
- **Device:** IndexedDB — the local-first store every surface reads.

## The storage split

The architecture's one non-negotiable: **raw conversations are never persisted
server-side.** The device holds raw; the server holds only the derived,
pseudonymized layer — observations, entities, relationships, reports — all of
it exportable and deletable by the user. A zero-knowledge Vault (client-side
key derivation, AES-GCM) exists for content that should never reach a server
in any form.

## The derived layer

- **Observations are append-only.** A fact is never edited or deleted; new
  extractions *supersede* old ones and the chain is preserved. Corrections,
  archival, and dismissal all work by filtering the active view, never by
  rewriting history.
- **Entities are Knowledge Objects:** materialized views of one real-world
  thing — type, attributes, relationships, evidence, timeline — computed from
  the observation stream. Identity is opaque and alias-resolved, never
  name-keyed.
- **Everything user-facing is a View, not a store:** the workspace, timeline,
  patterns, attention, and the import reveal are computed on read from the
  same graph. If a view is wrong it is recomputed, not repaired.
- **Commit-time stages** enrich each extraction on the way into the store:
  entity resolution, domain and workspace assignment, temporal normalization
  (relative dates resolve against the observation's own timestamp, not
  read-time), and relationship normalization — each a small deferred
  decision, never one big prompt.

## Privacy layers

Defense in depth, each layer independent of the rest:

1. **Pre-call anonymization** (balanced/private modes): identifiers are
   scrubbed and third-party names replaced before text ever reaches a model
   provider.
2. **Post-call pseudonymization:** third parties are stored under pseudonyms;
   the graph itself never holds their real names.
3. **Local-only name hydration:** the pseudonym→real-name map lives
   exclusively on the device and is applied on the display path only — so the
   user sees real names while every egress (sync, export, gateway) remains
   pseudonymous *by construction*.
4. **The Vault:** on-device, passphrase-derived encryption; syncs ciphertext
   only; no connected AI can read it.

## The gateway (how other AIs read you)

An MCP endpoint any capable client (Claude, Cursor, …) can connect to. Every
connection gets a scoped token; every read is written to an access log the
user can inspect. Outbound facts carry calibrated confidence so a consuming
model knows the difference between "certain" and "unconfirmed" instead of
treating every fact as settled. The frozen next step (ADR-48) is per-domain
identity profiles with trust levels and per-app sharing contracts —
delegation as the product, not a setting.

## Sync

Sign-in triggers pull-then-push: the device merges the cloud graph, then
pushes its full local graph back (chunked, idempotent upserts) — so work done
before an account existed survives account creation, and the cloud is
self-repairing. Anonymous local use is an intended state, not an edge case;
sync simply activates when auth appears.

## Working discipline

Architecture decisions get a written ADR *before* code; the ADR is frozen,
then one slice is built to a tested boundary at a time. The deliberate gap
between "frozen" and "implemented" is part of the method — the docs never
claim more than the code does.
