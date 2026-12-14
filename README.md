# Word Warm-up – guide for teachers

A vocabulary warm-up for students aged 12 to 15. Students choose one or more levels (Level 1 to 5 go with Project 1 to 5; Level 6 with English File Pre-intermediate, about B1; Level 7 with English File Intermediate, about B1+), an exercise and 10 or 20 words, all words of the chosen levels/units, any other number, or "one by one". The score is out of the number chosen (e.g. 68 / 414). Nothing is saved or sent anywhere.

## Exercises
- **Pick the spelling** – a Czech word, four English spellings, one is right.
- **What does it mean?** – an English word, four Czech meanings.
- **Type the word** – a Czech word, type it in English. Capitals, accents and the kind of apostrophe don't matter. American spellings are accepted with a note.
- **Listen and type** / **Listen and choose** – the device's own English voice (British or American) says the word.
- **Spot the mistake** – four English words, one is spelled wrong.
- **Synonyms and opposites** – an English word; choose the word that means the same or the opposite (words from `thesaurus.js`, by level).
- **Irregular verbs** – at random, students get the Czech word, the infinitive, the past simple or the past participle, and type the other forms. Verbs from Level 2 up to the highest chosen level. British spelling (learnt, spelt); American forms are accepted with a note.
- **Irregular verbs** tab – the full table.
- **Synonyms & opposites** tab – the whole list to browse and search.
- **Word lists** tab – all words by level and unit, with search and a listen button.

## Changing the words
All words are in `words.js`. One word per line:

    english word = český překlad

Lines starting with `##` are unit names. Each word should appear only once, in the first level where it appears (if it appears twice, the site uses only the first one). Text in brackets in Czech, like `(jízdní)`, is a hint for students.

To edit on GitHub: open `words.js`, click the pencil, change the lines, click **Commit changes**. The site updates in a minute or two.

## Translation languages
Students choose the language of the translations in the **Translations** menu (top right). Czech is the default and lives in `words.js` and `verbs.js`. The other languages are in the `lang` folder, one file each: `sk.js` Slovak, `hr.js` Croatian, `lt.js` Lithuanian, `pl.js` Polish, `uk.js` Ukrainian. Only the translations change; the English words, levels and exercises stay the same.

Each file has one line per word, with the English exactly as in `words.js`:

    exercise book = zošit

The irregular verbs are in the second part of the same file (`go = ísť`). A word with no line is simply left out when that language is chosen. While a file says `draft: true`, the site shows a note that the translations are still being checked. When a native speaker has checked the list, change it to `draft: false`.

To add another language: make a new file in `lang` (copy one and change its code and lines), then add one line to the `LANGS` list in `index.html`, for example `{ code: "de", name: "German", own: "Deutsch" },`.

## Changing the synonyms and opposites
They are in `thesaurus.js`, one line per word:

    big = large, huge | small, tiny

Left of `|` = words that mean the same, right = opposites. Either side can be empty. `## Level 2` starts the words for Level 2.

## Changing the irregular verbs
They are in `verbs.js`, one line per verb:

    go = went = gone = jít = We went to the cinema on Friday.

The last part is an example sentence with the past simple (shown after each answer and in the table). Two right forms: `was/were`. `## Level 3` starts the verbs added at Level 3.

## Publishing (once)
Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. The site appears at https://komenskeho288.github.io/English_Vocabulary/

## Sources
Words are chosen to go with the Oxford *Project* course (Level 1 = Project 1, and so on). The site is not connected to Oxford University Press. No texts, exercises, pictures or audio from the books are used, and all Czech translations were written for this site.
