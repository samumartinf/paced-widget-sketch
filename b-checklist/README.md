# Variant B — Checklist

### Design stance

The familiar list: today's habits as compact rows you can tick, a fraction card for the small
size, and the next task pinned to the footer.

### Key choices

- Layout: small = ring fraction + "3 habits left" + next task; medium = 4 rows + footer; Android = 3 rows + footer.
- Typography: 13 px names, 12 px header ("Today +1" / "2 of 5").
- Colour: 22 px icon square at 14 % habit colour, check circle fills in the habit colour when done.
- Interaction: tap a row/circle to tick off; `2/4` fraction for multi-count habits.
- Components proposed: `HabitCompactRow` at 30 / 36 / 44 px.

### Trade-offs

- Strong at: zero learning curve, closest to the app's current UI, cheap to build (SwiftUI `List`-like).
- Weak at: least distinctive; four rows max hides the rest (header compensates with "+N").
- Best for: people who already use Todoist/TickTick/Things and expect a list.

### Inspired by

TickTick (today list widget), Things 3, Habitify, Productive.
