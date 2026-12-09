# GA Rules Q&A

Styled in Gundam Assemble's crimson, charcoal and grey.

A rules question-and-answer bank for **Gundam Assemble**. Every answer cites the section and page of the Official Core Rulebook v1.2 (updated 6 Nov 2026).

- **Browse**: search, filter by topic, and tap a question to reveal its answer and rule reference.
- **Quiz me**: random questions from the current filter. Mark each one "Got it" or "Missed", then retry only the ones you missed. The score is saved in your browser.

- **LoS check**: a 9×9 hex board. Place the attacker, target, enemies, allies, Bases and terrain heights to see whether Line of Sight is clear or blocked, with the reason, the range and the elevation Accuracy modifier. It follows Core Rulebook pp. 20–23 (AoE, p. 25). If the line runs exactly between two hexes, both sides are checked and the attacker gets the clear one. "Swap" re-checks from the target's side.

- **Timeline**: enter both squads with their starting Timeline values, then tap the TL each unit spends. It shows the Phase, the round and the next unit to act. It follows the alternation rule (when both sides share a space, the player who acted most recently goes last), handles stack order, wrapping into the next Phase and the +2 penalty for a defeated unit, and reminds you of the end-of-Phase steps. It also tracks the last player to act, who wins a VP tie, and has Undo.

The whole app is a single `index.html` with no build step. Open it in any browser.

## Editing questions

Questions live in the `R` array near the bottom of `index.html`, one per line:

```js
["Topic", "Question", "Answer", "Rulebook section", "Page(s)", "Optional ruling note"]
```

A new topic name creates a new filter chip automatically.
