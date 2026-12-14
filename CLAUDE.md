# Bio Website: Biology Final Exam Study Guide

A study site for the Biology Fall 2026 final exam. It replaced the old 41-question DNA flashcard page on 2026-12-10. The questions come from the user's study-guide photos (IMG_2999, IMG_3001 and IMG_3002 HEIC files in ~/Downloads).

- **11 topics**, held in `U` as `{n,name,ch,sh,ref,img}`. The page shows **no "Unit N" labels**: each topic is shown by its bold chapter title (`ch`, e.g. "Chapter 8", or `sh` "Ch. 8" in pills) plus its bold name (user request, 2026-12-10), where `U[0]` is "All units". The units are: Science of Biology, Biomolecules, Cell, Photosynthesis, Respiration, Digestion and Blood Sugar, Cell Cycle, Inheritance, DNA Structure, DNA Replication, and RNA and Protein Synthesis.
- **54 study-guide cards** in `C` as `[unit, id, exact question, answerHTML, imgKey]`. The ids follow the guide's numbering (1a, 3c-4, and so on).
- **126 multiple-choice questions** in `Q` as `[unit, cardId, question, correct, d1, d2, d3]`. The correct answer is always index 3, and the choices are shuffled when shown. Decoy lengths are balanced, so the correct answer is the strictly longest choice only about 15% of the time.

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

## Removed
- An "Ask Gemini" chat was added and then removed on 2026-12-10 at the user's request. Don't re-add it.
- Each of the 8 Chapter 8 organelles (3c-1 to 3c-8) has two questions: "Which part does X?" and "What is the role/function of the ___?" (matching the study guide's wording). The second kind was added 2026-12-14 at the user's request.
