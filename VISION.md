# Vision — why SOULBOTS had to build Lethe first

**SOULBOTS is the company. Lethe is the product.** This page explains why a
company founded on AI companionship spent its first year building an identity
layer — and why that ordering was forced, not chosen.

---

## Where SOULBOTS started

The founding idea predates Lethe and is bigger than it: AI today is tool-based —
you interact with assistants, not companions. Humans naturally connect with
personalities and evolving relationships, and nothing in AI combined
personality, companionship, and (eventually) embodiment. The original SOULBOTS
concept was an AI companion that begins as an egg, grows through stages as it
learns you, and one day steps into the physical world as a robot partner —
software first, hardware only after the software earns it.

![Software to hardware — a companion you can carry](viz-arc.png)

That dream is still the destination. It is not the roadmap, and nothing below
pretends it is. The founding concept is written up in [COMPANY.md](COMPANY.md).

## The wall every companion hits

The original SOULBOTS deck listed what today's AI assistants lack:

- no persistent identity
- no emotional continuity
- no personality mapping
- no long-term engagement

Building toward the companion exposed what those four bullets actually are:
**the same missing primitive stated four ways.** A companion that grows with
you for years must durably know *who you are* — how you think, decide, and
change — and that knowledge has to survive across models, apps, and time.

Nothing like that existed. Worse, it structurally *cannot* be built inside any
one AI provider: platform memory is a lock-in mechanism, and a companion built
on someone else's silo is a companion that dies when you switch models. The
substrate for a years-long relationship has to be **owned by the user and
portable across every model** — or the relationship is rented, not real.

## So the sequence inverted

You cannot build the companion first and the memory later. The identity layer
is not a feature of the companion; the companion is an application *of* the
identity layer. So SOULBOTS builds bottom-up:

1. **Understanding** — an engine that turns raw conversation into structured,
   evidence-backed observations about a person (the SoulAudit engine,
   spec frozen mid-2026).
2. **Memory** — that understanding made persistent and useful: projects,
   goals, decisions, timelines, patterns (the Lethe beta).
3. **Identity** — the current product: one portable identity you own, that
   every AI and app can read with your permission — delegated in slices,
   revocable, never surveilled. The per-domain profile architecture for this
   is frozen (ADR-48 in the private decision record) and is the build in
   progress.
4. **Companionship** — the long arc: an AI that grows with a person over
   years. Parked, deliberately, behind real usage of the layers below it.

Each layer only matters if the one beneath it is honest. That is why the
architecture is strict about things a demo would never need: append-only
facts that supersede rather than overwrite, evidence quotes behind every
claim, pseudonymization before storage, derived-vs-asserted grading so an
inference is never presented as something you said.

## What "Lethe" means here

Lethe is the river of forgetting. The product is named against itself: it
exists so that what you tell one AI is not forgotten by every other — and so
that *you* decide what is remembered, by whom, and for how long. Forgetting
remains a feature (archive, export, hard delete, a Vault nothing else can
enter); it just stops being the default imposed on you.

## The honest status line

- **Built and live:** the extraction engine, structured memory, project
  workspaces, scoped gateway connections with a per-read access log, privacy
  modes, the Vault, Skills as a graded library.
- **Frozen and next:** per-domain identity profiles with trust levels and
  per-app sharing contracts (ADR-48), and the supporting decisions around it.
- **The dream, stated as a dream:** the companion that grows with you, and
  one day sits on your desk. No date is attached to it here, on purpose.

SOULBOTS' bet, in one sentence: **the human–AI relationship needs an owner,
and it should be the human** — Lethe is that ownership made real, and
everything else the company ever builds stands on it.
