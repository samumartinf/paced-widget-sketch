# Variant A — Arc grid

### Design stance

Glanceable tiles: every habit is a segmented completion ring with its icon inside, so you read
*which* habits remain without reading a word.

### Key choices

- Layout: small = 2×2 tiles (no labels); medium = tile row with labels + next-task footer; Android 5 tiles.
- Typography: system, 10.5 px labels, 12 px header.
- Colour: habit colour drives the arc; done = full ring + 14 % tint + check badge.
- Interaction: tap a tile to toggle; ring, count and footer recompute.
- Components proposed: `HabitArcTile` (40 / 48 / 56 / 64) — reuses `HabitCompletionArc`.

### Trade-offs

- Strong at: scanning "what's left", feels like Paced (same arc language), works for multi-count habits.
- Weak at: small widget has no labels, so more than 4 habits are hidden; needs an overflow hint ("+1").
- Best for: users with 3–6 habits who want the home-screen grid feel (Streaks, Grit/Me+).

### Inspired by

Streaks (tile grid), Grit / Me+ (progress ring + icon grid), Paced's own `HabitCompletionArc`.
