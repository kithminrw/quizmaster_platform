# quizmaster_platform
A Quizmaster platform for the holidays

**Play:** https://www.kithminrw.com/quizmaster_platform/

`index.html` is the quizmaster dashboard for Christmas Star Trivia. It is one self-contained file: open it in any browser, with no build step or server.

A push to `main` updates the live page: `.github/workflows/pages.yml` publishes the repo to GitHub Pages as it is, with no build step.

## Rules
- The bowl holds 12 red, 8 gold, 5 silver, 4 blue, 6 green and 8 white stars.
- A team picks any 3 stars, and the trio decides the question. Every trio has 3 questions, 168 in all. They are shuffled, so the stars say nothing about how hard a question is.
- Teams get 15 seconds to answer. Right: keep 1 star and put 2 back. Wrong: put all 3 back. Either way the question is used up.
- The first team holding all 6 colours wins.

## Good to know
- The game saves in the browser, so it stays on one browser on one device.
- A game started from a downloaded copy does not carry over to the live page.
- **Categories** (or the C key) slides in a panel with every category, how many questions it has left and what they are. Answers stay hidden until you tick **Show answers**.
- Each team shows its players: the first name is the leader, drawn as Santa, and the rest are elves. Change them in **Edit teams**, or for every new visitor in `CONFIG.players`.
- Light snow drifts over the page. `CONFIG.snow` sets how many flakes; 0 turns it off. It stays off for anyone whose device asks for less motion.
- Star counts, timer length and the slide deck link are in `CONFIG`, and the questions are in `QUESTIONS`, both in the last `<script>`.
- Tick **Show when time's up** under a question to show the answer as soon as the timer ends. It stays ticked for every question until you untick it.
- The timer ticks every second, beeps for the last 3 and buzzes at zero. **Mute** (or the M key) turns all sound off.
- **Full screen** (or the F key) fills the screen with larger text for a TV or projector; Esc leaves it. iPhones do not allow it for web pages, so the button is hidden there.
- Every question has a slide in the Google Slides deck. Editing a question in the page does not change the deck.
