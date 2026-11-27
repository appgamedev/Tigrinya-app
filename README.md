# Tsehay · ትግርኛ

A prototype Tigrinya learning app with three levels (Beginner, Intermediate, Advanced) and Tsehay the sunbird, a coach who gives spoken feedback.

## What it does

- **Learn:** Students pick a level and open a lesson. Each lesson has three steps: Words, Flashcards and a Quiz.
- **Tsehay the coach:** She reacts to every quiz answer, corrects mistakes with tips, gives an AI-written review at the end, and can read her feedback aloud.
- **Teacher:** The teacher pastes a lesson. AI drafts the vocabulary (Fidel, transliteration, English, tips), the teacher reviews it, and then publishes it to that level.

## Running it

It's one self-contained file: `index.html`. Open it in a browser or host it anywhere static, such as GitHub Pages.

The AI drafting, AI reviews, Claude voice and saving lessons for everyone only work when the page runs as a Claude artifact. Elsewhere it runs with the built-in sample lessons, and the voice falls back to the browser's own speech.

## Notes

- The sample lessons should be checked by a native speaker before real use.
- Tsehay reads Tigrinya words from their transliteration. For true pronunciation, add recorded native-speaker audio (planned).
