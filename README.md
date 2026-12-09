# GA Rules Q&A

A rules question-and-answer bank for **Gundam Assemble**. Every answer cites the section and page of the Official Core Rulebook v1.2 (updated 6 Nov 2026).

- **Browse**: search, filter by topic, and tap a question to reveal its answer and rule reference.
- **Quiz me**: random questions from the current filter. Mark each one "Got it" or "Missed", then retry only the ones you missed. The score is saved in your browser.

The whole app is a single `index.html` with no build step. Open it in any browser.

## Editing questions

Questions live in the `R` array near the bottom of `index.html`, one per line:

```js
["Topic", "Question", "Answer", "Rulebook section", "Page(s)", "Optional ruling note"]
```

A new topic name creates a new filter chip automatically.
