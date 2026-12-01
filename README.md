# Il Presente

A browser app for learning Italian present-tense verbs for travel: restaurants, cafés and bars, shops, talking about plans, and following conversations around you.

- **Patterns:** the 10 rules behind present-tense conjugation (-are/-ere/-ire, -isc- verbs, the irregular "boot", piacere, modal verbs).
- **Verbs:** 53 everyday verbs with full tables, notes and example sentences.
- **Phrases:** 116 sentences grouped by situation, with text-to-speech.
- **Conversations:** role-play scenes (bar/café, pizzeria, grocery checkout, deli counter). Staff lines are heard before they're shown, wording varies between runs, and typed replies decide where the conversation goes. Includes ear training for each scene and, in the claude.ai version, a free chat where Claude plays the staff.
- **Practice:** a words quiz (every infinitive plus the vocabulary used in the sentences), conjugation drills, fill-the-gap, full-sentence translation, listening comprehension, and open writing tasks with model answers.

## Run it

It's one static file with no build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Progress is saved in your browser's local storage. Speech uses the device's Italian voices; the Conversations tab has a voice picker that prefers downloaded Enhanced/Premium voices. Claude grading of free-form answers and the Conversations free chat only work when the page is opened as a claude.ai artifact; everywhere else the app shows model answers instead.

## Editing

All content lives in the `<script>` block of `index.html`:

- `VERBS`: infinitive, English, family (`are`/`ere`/`ire`/`isc`/`irr`/`refl`), irregular forms, tags, note. Regular forms are generated.
- `S`: practice sentences `[scene, verb, person 0-5, Italian, English, accepted alternatives, hint]`.
- `FREE`: open writing tasks `[scene, task, model answer]`.
- `WORDS`: quiz vocabulary `[group, word, English, forms as written in S]`. Infinitives from `VERBS` are added automatically.
- `CONVOS`: conversation scenes. Each node has `say` (staff line variants, `[Italian, English]`), `replies` (`ex` example answers, `m` regexes matched against the normalised reply, `go` next node), and optionally `then`, `stage` or `end`.
- `GLOSS_ONLY`: words the highlight-to-translate popup knows but the quiz doesn't ask about, such as articles.
