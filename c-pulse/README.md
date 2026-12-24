# Variant C — Pulse

### Design stance

Progress first, quiet: a light fraction + hairline bar + 7-day dot strip on the left, what's
left as colour chips on the right, streak pill in the corner.

### Key choices

- Layout: small = 96 px ring + caption + next task; medium = split 150 / rest; Android = split 104 / rest with remaining-only chips.
- Typography: 44 px light fraction, 12 px chips, 10.5 px labels.
- Colour: gradient bar (green→cyan), habit dots on chips, red "1 overdue" chip, orange streak pill.
- Interaction: tap a chip to toggle; fraction, bar, dot ring and chips recompute.
- Components proposed: `HabitChip`, `HabitDotStrip` (7-day), `StreakPill`, `ProgressBar`.

### Trade-offs

- Strong at: momentum/streaks, calmest look, most reusable components (dot strip, chips also work in-app).
- Weak at: busiest medium layout; small widget shows no habit names at all.
- Best for: streak-driven users and a more editorial feel.

### Inspired by

Grit / Strides (dot strip + streak flame), Streaks (lock-screen progress), Me+ (big ring).
