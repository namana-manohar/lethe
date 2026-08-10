# Roadmap — how SOULBOTS builds

The company builds **bottom-up, one layer at a time**, and never skips a layer.
The full argument for the ordering is in [VISION.md](VISION.md); this is the
map. Each layer is only worth building if the one beneath it is honest, so a
layer starts only when the one below it has *retention*, not just a launch.

## The four layers

| Layer | What it is | Status |
|---|---|---|
| **1. Understanding** | Turn raw conversation into structured, evidence-backed observations | ✅ Built (extraction engine) |
| **2. Memory** | That understanding made persistent — projects, goals, timelines, patterns | ✅ Built & live (Lethe beta) |
| **3. Identity** | One portable identity you own, read by any app with your permission | 🔨 **Active build** — scoped connections + per-read access log live; per-domain profiles frozen and next |
| **4. Companionship** | An AI that grows with a person over years | 🌙 Parked — the destination, gated on real use of Layer 3 |

## Version history

- **v1** — shipped as "private memory for AI." The users who came back were the
  ones whose context had accumulated — the signal that "memory" undersold it.
- **v2** — launched July 2026.
- **v3** — repositioned to **identity**: *One identity. Every AI.* (current)

## Why the order can't invert

The companion isn't a feature you bolt memory onto later — it's an *application
of* the identity layer. A companion that grows with you for years needs a
durable, user-owned model of who you are, one that survives across every model
and app. Build that first, or the relationship is rented from whichever AI
provider you happened to use.

## What we won't claim

No dates on Layer 4. Software before any hardware. The gap between "designed"
and "shipped" is stated honestly everywhere — including in the private
architecture record, which marks every decision as built, frozen, or
not-yet-implemented. We'd rather show a smaller true thing than a bigger
promised one.
