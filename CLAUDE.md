# Bio Website: Biology Final Exam Study Guide

A study site for the Biology Fall 2026 final exam. It replaced the old 41-question DNA flashcard page on 2026-12-10. The questions come from the user's study-guide photos (IMG_2999, IMG_3001 and IMG_3002 HEIC files in ~/Downloads).

- **11 units**, held in `U` as `{n,name,ref,img}`, where `U[0]` is "All units". The units are: Science of Biology, Biomolecules, Cell, Photosynthesis, Respiration, Digestion and Blood Sugar, Cell Cycle, Inheritance, DNA Structure, DNA Replication, and RNA and Protein Synthesis.
- **54 study-guide cards** in `C` as `[unit, id, exact question, answerHTML, imgKey]`. The ids follow the guide's numbering (1a, 3c-4, and so on).
- **118 multiple-choice questions** in `Q` as `[unit, cardId, question, correct, d1, d2, d3]`. The correct answer is always index 3, and the choices are shuffled when shown. Decoy lengths are balanced, so the correct answer is the strictly longest choice only about 15% of the time.

## Sections
- **Flashcards:** unit tiles with images and progress bars. Cards have a 3D flip, tilt and glare, swipe (right = known, left = review), a KNOWN stamp, and confetti. Known cards are saved in localStorage under `bio-final-known`.
- **Answer key:** every question and answer, grouped by unit. It has a search box with highlighting, unit jump pills with scroll-spy, collapse/expand, and links between the answer key and the flashcards.
- **Practice test:** 10, 20 (default), 30 or 50 questions, with a unit picker. A test covers every chosen unit first, then prefers study-guide items not used yet. After each answer it shows the study-guide answer the question came from. Results include a grade ring, a by-unit breakdown, the missed questions, and "retry missed". The best score is saved in localStorage under `bio-final-best`.
- **No "what does this image show?" questions** (user rule, 2026-12-10). Images are decoration only.

## Images
`images/` holds 19 JPEGs from Wikimedia Commons, 1100px wide. They are public domain, CC0, or CC BY / CC BY-SA. The credits are inlined as `CREDITS` and listed under "Image credits" at the bottom of the page. `IMG[key]` is `{cap, fit}`, where fit is "cover" for photos and "contain" for diagrams.

## Code
- Everything is in one `index.html`, with no build step. The hero is a canvas DNA helix.
- Check for syntax errors with `osascript -l JavaScript` (Node isn't installed).
- **Live:** https://shorebreakos.github.io/biology-flashcards/ (GitHub Pages from `main`). To update: edit, commit, `git push`.

## Ask Gemini (added 2026-12-10)
- There's a floating "Ask Gemini" button and a chat panel, plus "Ask Gemini about this card" in the flashcard tools and "Ask Gemini to explain" after each test answer.
- It calls the Google Gemini API directly from the browser, streaming the reply (`streamGenerateContent?alt=sse`).
- **No API key is in the repo.** Each visitor pastes their own free key from aistudio.google.com/apikey, which is stored in localStorage under `bio-gemini-key`. The model is picked automatically from ListModels (the newest `gemini-X-flash`, falling back to `gemini-2.5-flash`) and cached under `bio-gemini-model`.
- The system prompt includes the whole study guide (`GUIDE`, built from `C`), so answers stay consistent with it. Chat history is kept for the session only, using the last 16 turns.
