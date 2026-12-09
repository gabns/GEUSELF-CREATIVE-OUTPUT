MAIN OR DUMP?
A card game about your online selves
GEUSELF Y10: Mark Gabriel Abenes, Jeniesis Koinz Buela, George Marie Cabrera, Kurt Nehemiah Martin

-------------------------------------------------------------------
HOW TO OPEN THE GAME
-------------------------------------------------------------------
1. Unzip the folder (right-click > Extract All). Don't run it from inside the zip.
2. Double-click main-or-dump.html.
3. It opens in your browser: Chrome, Edge or Firefox.

No internet, install or account needed. Everything is inside that one file.
If it opens in the wrong app, right-click the file > Open with > Chrome / Edge / Firefox.

To project it in class, open it on the laptop and press F11 for full screen.
Use Ctrl + / Ctrl - to make everything bigger or smaller.

-------------------------------------------------------------------
HOW TO PLAY (short version)
-------------------------------------------------------------------
- Press Start, enter 2-6 player names (or choose Solo), pick Short or Normal.
- On your turn: draw a scenario card, choose Main, Dump, Both or Don't post,
  and explain why out loud.
- Sometimes a new follower (audience card) appears. Keep or change your answer.
- Discuss the prompt as a group, then pass the device.
- The end screen shows everyone's posting style and the reflection questions.

Nothing is saved. Refreshing the page starts over.

-------------------------------------------------------------------
PRINTING A PAPER DECK
-------------------------------------------------------------------
Home > Print Cards > Print / Save as PDF.
In the print dialog:
  - Destination: Save as PDF (or your printer)
  - More settings > turn ON "Background graphics" (otherwise the dark card bars come out white)
  - Margins: Default
You get one rules page with a tally sheet, then every card in a 3x3 cutting grid.

-------------------------------------------------------------------
HOW TO EDIT THE CARDS
-------------------------------------------------------------------
1. Right-click main-or-dump.html > Open with > Notepad (or VS Code).
2. Search (Ctrl+F) for "1. CARD DATA". The three lists are right there:

   SCENARIO_CARDS  one line per card:
     { category: 'Food', text: `Your card text here.` },

   AUDIENCE_CARDS  one line per card:
     { who: 'Your tita', text: `Your card text here.` },

   PROMPTS         one line per card:
     { concept: 'Context collapse (Marwick & boyd, 2011)', text: `Your question here.` },

3. Save the file and refresh the browser.

Rules so nothing breaks:
  - Card text goes between backticks ` `. Don't use a backtick inside the text.
    Apostrophes ( ' ) and quotes ( " ) inside the text are fine.
  - Keep the comma at the end of each line.
  - A scenario's category must be one of: Academics, Appearance, Crushes, Family,
    Achievements, Rants, 3AM Thoughts, Food, Occasions.
    (To add a new category, add it to CATEGORIES a bit further down.)
  - Keep at least 24 scenario cards, so a 6-player Normal game never repeats a card.

The posting-style labels, group takeaways, closing questions and survey numbers
are in section "2. OTHER EDITABLE TEXT", right below the cards.
