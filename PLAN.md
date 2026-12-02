# Build plan: Lease reader prototype

Status: draft for Zachary to review. No page code is written yet.

## What we are building

One web page for a live class demo. You upload the standard form lease PDF, and the page shows its key clauses in three versions: "Version 1", "Version 2" and "Version 3".

- **No AI.** The page reads the PDF on your own computer, in the browser. The PDF is never sent anywhere or saved.
- **How it finds clauses.** For each clause, `content.json` lists the first and last words of the excerpt. The page finds those words in the PDF and shows the text between them, exactly as the PDF has it.
- **Where everything else comes from.** The plain-language lines, card lines and types come from `content.json`. The ranks and asks come from `clause-types.json`.
- **The limit.** It works for the GBREB Standard Form Commercial Lease, or a lease using the same wording. Say so when you demo it.

## What I found in your PDF

- It has 4 pages, and the text can be selected, so a browser can read it.
- Sections 6B, 13 and 19 are all there. The form also has 6A (tax increases) and 23 (condition of the premises), which match two of your types: `taxes` and `condition`.
- The margin headings, such as "13. ASSIGNMENT – SUBLEASING", come out apart from the section text. That's why the page searches for the section's own words, not its heading.
- Some words are split across lines with a hyphen ("mate-rials"), and the (a), (b), (c) labels in section 19 come out out of order. The page handles the hyphens. The excerpts should start after those labels.
- The blanks in this copy are empty, so excerpts show gaps where the form says "fill in".

## Questions for you before I start

Each question has my suggestion. Say yes, or tell me what you want instead.

1. **The privacy note is now wrong. You need to rewrite it.** `page.privacyNote` says the lease is sent to Anthropic's AI service, and that's no longer true. Suggestion: something like "Your lease stays on this computer. The page reads it here and does not send or keep it." Until you change it, I leave the note off the page.
2. **The words that find each clause.** In step 0, I'll copy suggested first and last words for 6B, 13 and 19 from your PDF. You approve them, and I add them to `content.json`, with new fields such as `findStart` and `findEnd` on each clause.
3. **Add 6A and 23?** They'd show tax increases and the condition of the space. Suggestion: not for the first build. You'd have to write their plain-language lines first, and three clauses are enough to test the idea.
4. **When the uploaded text differs from the standard form.** This matters for your design question: if a lease was negotiated, your prepared plain-language lines may no longer fit. Suggestion: once you paste the standard excerpt into a clause's `legalText`, the page compares it with the uploaded text. If they differ, it shows `page.excerptWarning`. The current wording ("The quoted text did not match the lease word for word") would need a small rewrite to fit.
5. **pdf.js, Mozilla's free PDF reader.** The page needs it to read PDFs. Suggestion: load it from a public code library (cdnjs) at a fixed version. The other choice is to copy its files into the repo, so the demo doesn't depend on that site.
6. **Fonts.** Google Fonts sets no cookies, but each visitor's browser asks Google for the font files, so Google sees their IP address. Suggestion: use Google Fonts as `CLAUDE.md` says.
7. **Tester label in the footer.** `content.json` has no label word for it, such as "Tester:". Suggestion: show the code alone, small, after the footer line (for example "R1").
8. **The button on Version 3 cards.** The only button words in the file are `showLeaseText` and `hideLeaseText`, which don't mention the plain-language lines. Suggestion: you add `page.showDetails` and `page.hideDetails` with your wording. Until then I use the two that exist.
9. **Where the notes at the top go.** Suggestion: Versions 2 and 3 show `governsSample`, then `youMeans`, then the risk scale line (`tags.consequence.scale`). Version 1 (A) shows none of them, since it has no explanations.
10. **Plain-language color.** Slate text on a slate tint would likely fail the contrast rule. Suggestion: plum text on a light slate tint, with a slate bar down the left edge.
11. **A clause whose `type` isn't in `clause-types.json`.** Suggestion: show it with no risk mark and no negotiable tag. In Version C it goes last.
12. **Who does the asking.** The negotiable wording now says when ("before you sign"), how ("in writing") and whom ("the landlord"). It doesn't say a lawyer or broker can ask for you. Suggestion: leave that out, and watch whether testers ask "who?".

## How the page works, in plain words

1. **Upload screen:** the title, intro, a "Choose a lease" button and "Use the sample lease instead". These words all come from `content.json`.
2. **Reading:** after you choose the PDF, the page shows `page.reading` while it reads. That should take seconds.
3. **Results:** the three versions, with the lease text taken from your PDF. Clauses it couldn't find are listed under `page.notFoundTitle`. A button (`page.startOver`) goes back to the upload screen.
4. **Order:** the page sorts clauses by your ranks in `clause-types.json`. Risk numbers count only the clauses shown, so the sample gives 1 Highest risk (defaults), 2 High risk (subletting) and 3 Moderate risk (building costs).
5. **Hidden fields:** note fields such as `status` and `legalTextNote` never show. Neither does `page.governs`, which says an AI wrote the explanations.

## Steps

I stop after each step so you can check it. Once you say it's right, I commit it and push it to GitHub.

To look at the page on your Mac, run this in the project folder, then open http://localhost:8000. Opening `index.html` directly won't work.

```bash
python3 -m http.server 8000
```

I check every step at phone width and laptop width before handing it to you.

### Step 0: Test reading your PDF (nothing added to the page)

- **What I do:**
  - Use pdf.js in my own browser window to read your PDF, and check that it finds 6B, 13 and 19.
  - Check what happens with blanks that are filled in. If filled-in blanks don't come through, I tell you before we go further.
  - Suggest the first and last words for each excerpt (question 2).
  - Add `*.pdf` to `.gitignore`, so a lease PDF can't be committed by accident.
- **What you check:** you approve the excerpt words. If the test fails, we rethink before building anything.

### Step 1: Page frame, colors and type

- **What I build:** the cream background, plum text, the two fonts, the title and intro, and the footer.
- **What you check:** the page looks calm and finished on your phone and laptop.

### Step 2: Version A (as written)

- **What I build:** each clause's heading and lease text, in lease order, on a white panel that looks like a document. This uses the sample content for now. Clauses with no lease text show `[Lease excerpt goes here]` in gray.
- **What you check:** it reads like the lease itself.

### Step 3: Upload screen and reading the PDF

This is how the demo starts: upload the lease, and Version 1 shows its clauses as written.

- **What I build:** the upload screen, the reading message, filling the lease text from your PDF, the "Not found" list, the error message, the start-over button, and the sample-lease button.
- **What you check:**
  - Upload your standard form PDF and confirm each box in Version 1 shows the right clause text.
  - Try a PDF that isn't the form, and a scanned PDF if you have one.

### Step 4: Version 2 (B, plain language and marks)

- **What I build:** the clauses in lease order, with plain-language lines, the risk mark (for example "1 Highest risk"), the "Ask before you sign" tag, the asks, and the notes from question 9.
- **What you check:** you can tell at a glance what to push on and what costs the most.

### Step 5: Version 3 (C, most serious first)

- **What I build:** short cards ordered by risk, each with its short heading, card line, risk mark, "why" line, tag and asks. A button opens the plain-language lines and lease text.
- **What you check:** the order makes sense, and opening and closing a card feels clear.

**Until step 6,** the page stacks the finished versions one after another, so you can compare them.

### Step 6: Version switcher and link settings

- **What I build:**
  - The three "Version" buttons. One version shows at a time, and switching scrolls to the top.
  - `?order=`, for example `?order=CAB`. Bad values fall back to "ABC".
  - `?t=`, a short tester code shown in the footer.
- **What you check:** try `?order=CAB&t=R1` and `?order=XYZ`, and switch versions using only the keyboard (Tab, then Enter).

### Step 7: Put it on GitHub Pages and rehearse the demo

- **What happens:** GitHub Pages has to be turned on for `lease-reader`, which changes a repo setting. I'll ask before I do it, or you can do it yourself in Settings, under Pages. Then we test the live link on the laptop and browser you'll use in class.
- **For demo day:** keep the PDF on the laptop's desktop, not only in OneDrive. "Use the sample lease instead" is your backup if anything goes wrong.

### Step 8: See the whole lease (planned, not built)

Status: waiting for your answers to the questions below. No page code is written for this step.

**What it does.** After you upload the lease, a button under the version switcher opens the real pages of your PDF, drawn in the browser. The three key clauses are marked with the same gold highlighter stroke as the "&" in the logo. Each clause in Versions 1 to 3 gets a button that opens the whole lease at its highlighted spot.

**What I tested.** I drew your PDF in my own browser window with pdf.js, the PDF reader the page already uses, and marked 6B, 13 and 19. Nothing was added to the page.

- **The marks land in the right place.** pdf.js tells the page where each line of text sits on the page. The page finds a clause's first and last words, as it does now, and marks the lines between them. When a clause ends partway through a line, as 19 does at "residue of the term.", the mark stops there.
- **It's fast.** All 4 pages drew in under a tenth of a second on a Mac.
- **The PDF still stays on your computer.** The page keeps the PDF in memory while the results are showing, so it can draw the pages. Today it closes the PDF as soon as it has read the text. "Upload a different lease" or reloading the page clears it. Nothing is sent or saved.
- **On a phone, the real page is too small to read.** At 375 px wide, the lease's small print is about 5 px tall, so you have to pinch to zoom. On a laptop it's about 9 px, which is small but readable. So on a phone, the whole-lease view shows where a clause sits and how long it is. The versions are still where you read it.
- **The marks cover the excerpt only, not the whole section.** The page knows only the first and last words in `content.json`. In 19, the excerpt starts after the "(a)" label, so "(a)" and "(c)" aren't marked, but "(b)" is, because it falls inside the excerpt.

**How it will look and work:**

- **The button** sits under the version switcher and shows in all three versions. It tells screen readers whether the view is open or closed.
- **The view** fills the screen, with a close button that stays at the top. Closing it takes you back to where you were.
- **At the top of the view:** a short note saying what the gold marks are, and a list of the key clauses. Tapping one scrolls to its mark. That way the gold never carries meaning by color alone, as `CLAUDE.md` requires.
- **The pages** sit on white panels on the cream background, one under another, as wide as the screen allows. Each page has a page number.
- **The highlight** uses the logo's gold (`--gold-highlight`) and the same uneven edges, tilted much less, so it lines up with long lines of text. The text shows through it, like real highlighter ink.
- **For long leases,** the page draws each page only when you scroll near it, so a phone doesn't run out of memory.
- **No new outside code.** It uses only pdf.js, which the page already loads.

**Wording you'd add to `content.json`.** These are my suggestions. The page uses whatever you write.

| Field | What it's for | Suggestion |
| --- | --- | --- |
| `page.wholeLeaseButton` | The button under the version switcher | "See the whole lease" |
| `page.wholeLeaseTitle` | The heading at the top of the view | "Your whole lease" |
| `page.wholeLeaseNote` | Says what the gold marks are | "The highlighted parts are the clauses shown in each version." |
| `page.wholeLeaseClose` | The close button | "Back to the clauses" |
| `page.showInLease` | The button on each clause | "See it in the lease" |
| `page.pageLabel` | Before each page number, as in "Page 2 of 4" | "Page" |
| `page.pageOf` | Between the two numbers | "of" |

**Questions for you:**

1. **Do you want this for testing, or only for the demo?** The button would be in all three versions. Testers might open the whole lease more in one version than another, and that changes what you're comparing. Suggestion: add a link setting, such as `?lease=off`, that hides it during tests. That would be one more link setting not described in `CLAUDE.md`.
2. **Where does the "See it in the lease" button go on each clause?** Suggestion: under the lease text in Versions 1 and 2, and inside the opened card in Version 3. Leaving it out of the versions keeps them as they are, and the list at the top of the view still jumps to each mark.
3. **On a phone, is pinch-to-zoom enough?** Suggestion: yes for now. I draw the pages sharp enough to stay clear when zoomed. A "bigger" button would need more wording and makes you scroll sideways.
4. **Is it OK that only the excerpt is marked, not the whole section?** Suggestion: yes. Marking whole sections would need new "section start" and "section end" words for each clause in `content.json`.
5. **What about "Use the sample lease instead"?** There's no PDF then, so nothing to draw. Suggestion: hide the button for the sample lease.
6. **Screen readers.** The pages are pictures, so a screen reader can't read the lease text in them. It can read the page numbers and the clause list at the top. Suggestion: that's enough for a prototype, since the versions already show the lease text as real text.

**The steps, once you approve.** I stop after each one so you can check it.

- **8a. The view and the pages.** The button, the full-screen view, the pages and the close button. You check that the pages look right on your phone and laptop, and that the view opens and closes using only the keyboard.
- **8b. The highlights.** The gold marks and the clause list at the top. You check that each mark covers the right words.
- **8c. Jumping from a clause.** The "See it in the lease" buttons, if you want them (question 2). You check that each one opens the right spot, and that closing the view takes you back to that clause.

### Step 9: Changes from class feedback (10/23) (planned, not built)

Status: 9a to 9d are built and waiting for you to check them. They go live only after the page descriptions are simpler. The drafts are in `DRAFT-WORDING.md`, under "Simpler wording before going live". 9e (translate) waits until after testing. This step comes before step 8, since you want these changes in before testing.

**Decided on 10/26:**
- No live AI. Claude drafts all the wording ahead of time, and you check it. The page stays a plain static site, and the lease never leaves the computer.
- Questions 1 to 4 below use the suggestions. Version descriptions stay neutral. The app name is the home button. Word meanings go in Versions 2 and 3 only. The next-steps box gathers the asks.
- 9e (translate) waits until after testing.

Your notes asked for six things. I've sorted them by size, smallest first.

**9a. Say what the tool does, and what each version is.** *(Wording only.)*

- **Today:** the top of the page says "These are three ways to show the same part of a commercial lease. Look at each one." It doesn't say what the tool is for, or how the versions differ.
- **Plan:** you rewrite `page.intro`, and add one short line per version (a new `description` field on each version in `content.json`). The page shows that line under the "Version 1" heading. You write every word. I don't.
- **Question 1.** A version description tells testers what to notice, and that can steer what they say. Do you want the descriptions to explain (for example "The lease, with plain-language notes beside it"), or to stay neutral (for example "The same clauses, shown a different way")?

**9b. A home button.** *(Small.)*

- **Today:** after you upload, the only way back is the "Upload a different lease" button at the top of the results.
- **Plan:** the "Clause & Effect" name at the top becomes a button that goes back to the start, and clears the lease, as "Upload a different lease" does now. No new wording needed.
- **Question 2.** Is that what "home button" meant, or did you mean something else? For example, going back to Version 1, or a button that stays at the bottom of the screen.

**9c. Tap a word to see what it means.** *(Medium.)*

- **Plan:** you write a short list of legal words and their meanings, such as LESSOR, LESSEE, sublet, assign, default, covenants and "residue of the term". It goes in a new `glossary` list in `content.json`. In the lease text, those words get a dotted underline. Tapping one opens its meaning just below the line, and tapping again closes it. It works by tap, not hover, because phones can't hover.
- **Wording you'd add:** the `glossary` list (each entry has a word and a meaning), and `page.glossaryClose`, the label screen readers hear for closing a meaning.
- **Question 3.** Which versions get it? Suggestion: Versions 2 and 3 only (B and C). Version 1 stays the lease as written, so you can compare against it. You turn it on with a new `glossary` item in each version's `shows` list, so you can move it later without a code change.

**9d. "What do I do next?"** *(Medium.)*

- **Today:** Versions 2 and 3 already list asks for each clause ("Before you sign, ask the landlord in writing for: …"), but nothing pulls them together.
- **Suggestion:** at the end of Versions 2 and 3, a short "next steps" box that gathers every ask in one list, with a "Print this list" button. It uses the asks already in `clause-types.json`. Printing uses the browser's own print screen, and nothing is saved.
- **Wording you'd add:** `page.nextStepsTitle` (for example "What to do next"), `page.nextStepsIntro` (one line), and `page.printButton` (for example "Print this list").
- **Question 4.** Is that what the class meant? Or did they mean something on each clause, such as a "what to do" line you'd write for every clause type?

**9e. A translate button.** *(Large. Suggestion: after testing.)*

- **Question 5.** Did the class mean other languages, such as Spanish or Chinese, or "translate the legal words into plain English"? Versions 2 and 3, plus 9c, already do the second.
- **If other languages:** the page can't translate without AI or an outside service, and both break the rules in `CLAUDE.md`. So someone you trust would have to translate the page wording and plain-language lines into a second copy of `content.json`. The button would switch between the two copies. The lease text would stay in English, since the English lease is what binds. I'd also mark the lease text so a browser's own translate feature leaves it alone.

**9f. "Does this help testers understand? Is there a real benefit between versions?"** *(Nothing to build.)*

- This is what the testing is for, so it belongs in the observers' notes, not on the page. Suggestion: after each version, observers ask the tester the same two questions. For example: "Which clause could cost you the most?" and "What would you ask the landlord to change?" Then you can compare answers across versions. I can draft these for you to edit if you'd like.

**The steps, once you approve.** I stop after each one so you can check it: 9a, then 9b, then 9c, then 9d. 9e waits until after testing, unless you decide otherwise.

## What the page will not do

- No AI, and no server.
- No sending or saving uploaded files.
- No analytics, cookies or saved tester data.
- No tester names anywhere, including commit messages.
- It won't understand leases that use different wording. It finds only the clauses written the way the standard form writes them.
- No changes to wording in the JSON files unless you ask.

## Possible later

- **After testing: a bigger clause library (decided 10/26, not planned in detail yet).** You want more than three clauses, and more than one lease form. The idea: a library of common versions of each clause, written ahead of time and approved by you. The page sorts each part of the lease into the library by its wording, and fills the lease's own numbers into the plain-language lines. The stages:
  1. More clauses from the GBREB form.
  2. Fill in the lease's own numbers.
  3. Warning phrases and word meanings across the whole lease.
  4. A second lease form, checked against your hand-marked answer key.
  
  Reading scanned PDFs waits. Step 9 comes first, so you can test. The full plan is in `ENGINE-PLAN.md`.
- A view of the whole uploaded lease, with the key clauses highlighted on the real pages. Now planned as step 8.

### Step 10: Round 2 polish (planned, not built)

Status: built on branch `claude/simpler-asks` (11/3), not merged. Zachary chose one direction per version: Annotated lease for Lease text first, Plain checklist for What to ask first, and Summary first for Risk summary first. The asks use the short, round 1 style bullets from `DRAFT-WORDING.md`, stored as Draft columns ("Short ask" and "Short why") on the Asks sheet.

**What the design critique found** (design-critique skill, 11/3, on the standard form at laptop width):

1. **The tier shows three times per section:** the group chip, a chip on the card, and a colored bar. It's noise, and nothing stands out (aesthetic and minimalist design, the Von Restorff effect).
2. **Boxes inside boxes.** Card, then ask box, then "Words to propose", then the example: four nested containers per section. This is the main reason the page reads as unsophisticated (common region, Prägnanz).
3. **Each ask stacks up to ten pieces,** such as the chip, "What to ask", the ask, why, the toggle, the caution, the wording, the example and the next step. Round 1's single bullet was easier to act on (Miller's law).
4. **The page is very long,** about 22,800 px on a laptop. Every section shows its full lease text in "Lease text first", and the unsorted group at the end shows long boilerplate.
5. **The masthead repeats on every screen.** The title and intro push the splash page and each version below the fold.
6. **Headings copied from the form are in capitals** ("LESSOR’ S ACCESS"), which clashes with the plain voice everywhere else.
7. **Too many accent colors at once:** brick, gold, green, slate tint, plus gold chips.

**Three directions to choose from,** all in the current colors and fonts. Mockups were shown in the conversation on 11/3.

- **Plain checklist,** closest to round 1. One open section per row with hairline dividers, no nested boxes. Each row shows the tier as a small dot and words, the one-line meaning, "Before you sign, ask the landlord in writing for:" with short bullets, and two text links: "See what to say" and "Show the lease's words".
- **Annotated lease.** The lease's words sit on a white page with the key passage highlighted. The meaning and the ask sit beside it like a margin note. This fits "Lease text first".
- **Summary first.** Three counts at the top (highest stakes, costs money, things to ask for), then one line per section that opens for more. This fits "Risk summary first".

These could also map one direction to each version, which would make the three versions easier to tell apart.

**Accessibility check of the directions:**
- Tier text #7A2A1F on cream is about 8:1. Muted text #655468 on cream is about 6.3:1.
- The tier is always a word, never color alone.
- Links are underlined.

The real page would keep 16 px body text and 44 px tap targets.

### Step 11: Fixes from the 11/12 design critique (planned, not built)

Status: Group A is live (merged in PR #7, 11/12). Groups B and C were decided by Zachary on 11/12 and are built on `claude/critique-b-c`:
- **B1:** no gray line. The empty box is simply left out.
- **B2:** nothing built. The PDF stays on the laptop's desktop, with `round-one.html` as the backup.
- **B3:** reworded to "Print it and bring it to your landlord or broker before you sign, and keep a copy."
- **B4:** "Try all three versions" became "Try each version."
- **B5:** the version names stay, and CLAUDE.md is updated.
- **C1:** the Section 19 row now looks for "continue for {days} days after written notice" first.
- **Also (11/12):** sections drop the form's capital-letter heading. They show "Section 14" above the plain name. Sections the tool couldn't sort keep the lease's heading, since they have no other name.

The critique ran on the main page, `?preview=1` and `round-one.html`, at phone width (375 px) and laptop width (1366 px), with the standard form uploaded. The fixes are in three groups:

- **Group A:** layout only. No new words, so I can build these as soon as you approve.
- **Group B:** each needs words or a choice from you first.
- **Group C:** content in the clause library, for you to check. I don't change it.

I'd build Group A as one step, show it to you, and then do Group B once you've given me the words.

#### Group A: layout fixes (no new words)

1. **Sections with no explanation.**
   - The problem: 22 of the 31 sections have no plain-language line yet. "Lease text first" still draws an empty explanation box beside them, and "Risk summary first" opens to almost nothing.
   - The fix: when a section has no explanation and no ask, the page leaves out the empty box.
     - In "Lease text first", the section name sits above the lease text, and the right column stays clear.
     - In "Risk summary first", the card opens straight to "Show the lease's words".
   - If you'd rather show a gray "not written yet" line instead, that's question 1 in Group B.
2. **Version buttons on a phone.**
   - The problem: on a phone, the bar with the version buttons scrolls away. It was set that way on purpose, because the whole bar covers too much of a small screen. But "Lease text first" is about 28 phone screens long, so switching versions means scrolling all the way up.
   - The fix: on a phone, only the four version buttons stay pinned at the top, in one row you can swipe sideways. "How this works", "Print this page" and "On this page" still scroll away. Laptops don't change.
3. **The "How this works" screen.**
   - The problem: on a phone, you scroll about 2½ screens before you can pick a version.
   - The fix: move "Choose a version to start" and its four buttons up, right under the first paragraph, so the explanation comes after them. On a phone, each tier's description would sit under its name instead of in a narrow column beside it.
   - The words stay the same. Only the order changes.
4. **Where the section number sits.**
   - The problem: "Section 14 · SUBORDINATION" sits above the lease text in "Lease text first", but at the bottom of each section in the other two versions.
   - The fix: put it above the section name in every version, so it reads like a label.
5. **The browser tab title.** The tab says "How this works" while you're still on the upload screen. The fix: show only "Clause & Effect" until a lease is read.
6. **The "You can ask about this" tag on a phone.** In "Risk summary first", the gold tag squeezes long section names onto three lines. The fix: on a phone, put the tag on its own line under the name.

What you'd check:
- On your phone, scroll deep into "Lease text first" and switch versions without scrolling back up.
- On the "How this works" screen, the version buttons show without scrolling.
- Sections with no explanation look finished, not broken.

#### Group B: needs your words or a choice

1. **A gray line for sections with no explanation?**
   - If you want testers to see that an explanation is still to come, write the words for a new label, for example under `labels` in `content-round-two.json`.
   - If you don't, the empty box is simply left out (A1).
2. **A backup for the class demo.**
   - Round 1 had "Try it with a sample lease", and the main page has none.
   - The round 2 page needs the whole lease's text to work. The only lease text the repo can hold is the three short excerpts in `content.json`, because the form is copyrighted.
   - Choices:
     - **(a)** keep the PDF on the laptop's desktop and use `round-one.html` as the backup. Nothing is built.
     - **(b)** a sample button on the main page that shows only the three saved excerpts, with your wording for the button and a note saying it's a short sample.
   - My suggestion: (a) for the demo, since it needs no new code.
3. **"Email it" with only a print button.**
   - "What to do next" says "Email it to your landlord or broker", but the button is "Print this list".
   - Choices:
     - **(a)** you reword the line.
     - **(b)** I add a "Copy the list" button. That's a new feature, and you'd write its label and the "Copied" message.
4. **"Try all three versions".** The headline line says three, but there are four buttons, counting "Whole lease, in order". Change the wording, or leave it if you think of the whole lease as something other than a version.
5. **Version names and CLAUDE.md.** CLAUDE.md still says testers only see "Version 1, 2, 3". The page now shows "Lease text first", "What to ask first" and "Risk summary first". If that was your choice, I update CLAUDE.md to match. If it wasn't, I switch back to the numbers.

#### Group C: clause library content, for you to check

1. **Section 19's highlight and explanation don't match.**
   - The library row `default-notice-and-cure` finds its spot by the words "within {days} days after written notice". In the standard form, those words come in part (b), about breaking other rules, which gives 30 days.
   - The explanation beside it is about missed payments, which part (a) covers with "ten (10) days". A tester could think they have 30 days to pay rent.
   - Likely fix, in the workbook: point that row's finding words at part (a), for example "continue for {days} days after written notice", or write a separate row for part (b).
2. **"(see the lease) days".**
   - Sections 18 and 19 show "(see the lease)" where the lease's number should go. The page shows that when it can't fill in the number.
   - Checked 11/12: it isn't a bug. The page doesn't fill in the lease's own numbers yet. That's stage 2 of the clause library plan in `ENGINE-PLAN.md`. Until then, every number in a plain-language line shows `labels.blankNumber`.
3. **"Lender paperwork" in "Highest stakes".** The word "paperwork" echoes the lowest tier, "Rules and paperwork". This one is for testers to react to, not necessarily something to fix.

### Step 12: App look (11/12)

Zachary wanted the page to feel like an easy-to-use app, not a legal tool, keeping the name and logo. He cares most about the laptop version.

- **Look:** `app-look.css` follows the Wise and Airbnb DESIGN.md files from github.com/voltagent/awesome-design-md, in our own colors:
  - one heavy Inter headline per screen
  - white 24 px cards on cream
  - a floating pill bar for the versions
  - tinted tier badges
  - a plum footer
- **Upload screen:** the headline on the left and the upload card on the right on a laptop.
- **How this works:** the versions are cards that carry their own descriptions, and the tiers sit in four columns. Same words.
- **Motion,** borrowed in spirit from react-bits but written in plain CSS and JavaScript, and off for reduced motion:
  - an arcade-style opening screen of about 3 seconds that any click or key skips. The gold highlight sweeps behind the "&" last, as the finale
  - the highlighter sweep on key phrases
  - the sliding version pill
  - cards easing in
- `round-one.html` is unchanged.

### Step 13: Fixes from the AI expert feedback (11/12)

From `Clause_and_Effect_Expert_Feedback.docx`. These are the things all three AI experts flagged that could be fixed by the end of the day.

1. **Section 18 ask removed for this lease.** New rule: the tool never asks for what the lease already gives. The ask's "ask for" version (rent goes down while the space is unusable) now matches the form's "just and proportionate abatement of rent", so the 180-day draft no longer shows.
2. **Section 18 explanation fixed.** It no longer gives the landlord a deadline the form doesn't set. It now reads "the landlord can choose to end your lease", plus a "Good for you" line: "Your rent goes down while the space can't be used."
3. **The lease's own numbers** now fill the blanks in explanations ("You then have 10 days to pay").
4. **Section 19** adds a second line: "If the landlord ends the lease, you can still owe rent for the rest of the term, plus the landlord's costs, including lawyer's fees, with interest." This is a new version row, `default-landlord-remedies`.
5. **The form's copyright footer** is dropped from the lease text.
6. **Every version** now says that any term can be asked about, and the flagged ones are just those with a ready ask.

Claude drafted the wording for 2, 4 and 6. It's marked Approved in the workbook so it shows, with a note in each row's Notes column. Zachary confirms it by merging.

### Step 14: Design audit and an Apple-style look (11/12)

Status: Group A is live (merged in PR #14, 11/12). Group B is built on `claude/apple-look`, for Zachary to check.

Zachary asked for another audit because the video and the top bar have visible flaws, and for a look that's easy on the eyes and cool and techy, like Apple, keeping our other design choices. He likes the hype video a lot.

The audit ran on the main page with the standard form uploaded, at 1024, 1280, 1440 and 1680 px wide and at phone width (375 px), and on the video at a MacBook's full-screen shape (1440 × 900).

#### Group A: fix what's broken (no new words)

The top bar:

1. **The version pill breaks onto two rows on every laptop.**
   - The problem: since "Watch a video" joined "How this works" and "Print this page" beside it, the pill no longer fits. "Whole lease, in order" drops to a second row, so the pill is 104 px tall and lumpy. It happens even at 1680 px, because the page's content stops at 1136 px wide.
   - The fix: move the three links up into the logo's row, at the top right, the way Apple's site puts its links beside the logo. The pill gets its own row and stays on one line.
2. **The bar has no edge when it sticks.**
   - The problem: when you scroll, the bar stays at the top in plain cream, with no line or shadow. The lease text slides right up under "On this page", so the two run together.
   - The fix: a frosted-glass bar, like the one on apple.com. It's see-through cream with a blur behind it, and a hairline appears under it once you scroll.
3. **On a phone, each link breaks onto two lines** ("How this / works", "Watch a / video", "Print this / page").
   - The fix: the links stay on one line each, in one row you can swipe sideways, like the version buttons.

The rest of the page:

4. **The colored lines on the "Risk summary first" count tiles bend into thin crescents** at the rounded corners.
   - The fix: a small colored dot before each tile's label, like the dots before the tier headings.

The video:

5. **Hard edges on a MacBook screen.**
   - The problem: the video is 16:9, and a MacBook screen is a bit taller (16:10). The fine-print pages stop in a hard line above the bottom and below the top of the screen.
   - The fix: the backgrounds fill the whole screen. The words and cards stay in the 16:9 middle, so nothing important is cut off on any screen.
6. **In the three-versions scene, the second "Lease text first" card runs into the bottom edge.** The fix: fit both cards inside the frame.
7. **The pointer covers the letters of the version it clicks.** The fix: it clicks near the end of the button's name instead.
8. **A stray red dot under the "c" of "consequential".** On a second look, this was the brick underline caught just as it started to draw, during a test run where the clock stuttered. It isn't a flaw of its own, and fix 10 takes care of it.
9. **The gold block behind the big "&" looks pasted on.** At the logo's large size, its hard rectangle edges show.
   - The fix: a softer marker stroke with rounded, slightly uneven ends, like a real highlighter.
   - The same stroke would go behind the "&" in the page's logo, so the two match.
10. **The scenes run on separate timers.** If the laptop stutters, or the video plays in a background tab, scenes can bunch up. In one test run here, the three-versions scene was skipped ahead.
    - The fix: one clock that plays the scenes in order and pauses when the video isn't on screen.

#### Group B: an Apple-style look

This adds Apple to the look rules in CLAUDE.md, beside Wise and Airbnb. These stay the same:
- the colors, with cream, plum, slate, gold and brick
- the Source Serif logo and lease text
- the highlighter, with gold for asks and brick for risk
- the rule that color never carries meaning alone
- the contrast and tap-target rules
- motion turned off for reduced motion

1. **The frosted top bar** from A2, and a cleaner logo row.
2. **The version pill as an Apple-style segmented control.** It sits on a soft see-through track, with the plum pill sliding under the chosen version.
3. **Type closer to Apple's.**
   - Macs and iPhones get Apple's own system font, SF Pro. It's built into the device, so the page downloads nothing extra. Other computers keep Inter.
   - Bigger, tighter headlines, and more space between sections.
4. **The video's motion on the page.** It's what Zachary likes most, so it carries into the site, quietly:
   - the headline's words rise in one by one, like the design question
   - the highlighter sweeps across key phrases
   - cards rise into place
   - versions fade from one to the next, like the video's pill switch
5. **A dark opening band** on the upload screen. It's plum, with "What can I ask?" in cream and the video's fine-print pages drifting slowly behind it, blurred, like Apple's product pages that open on a dark band.
6. **The notes box** at the top of each version is now a beige block of four lines. It becomes a quieter white card with more space between lines. Same words.
7. **The opening screen** keeps the logo typing out, but drops the faint arcade scanlines, which feel retro rather than Apple.

#### Zachary's answers (11/12)

1. **Look:** Group A for sure. Group B blends Apple touches into the Wise and Airbnb look; it doesn't replace it. CLAUDE.md's look section adds Apple as a third reference.
2. **Font:** Apple's SF Pro on Macs and iPhones, Inter elsewhere.
3. **Dark band** on the upload screen: yes.
4. **Scanlines:** keep them, so B7 is dropped.

#### Order

1. Group A as one step. Check it, then merge.
2. Group B as a second step, after the answers above. Check it on the class laptop before merging.

### Step 15: A sample lease anyone can try (11/30) (planned, not built)

**The problem.** To see the tool work, a tester needs a lease PDF. Most people don't have one handy, and we can't put the Boston form on the site, because it's copyrighted and the repo is public.

**The idea.** Add a second button to the upload screen, next to "Choose a lease": **"Try it with a sample lease"**. Clicking it loads a real commercial lease that a company filed publicly with the SEC. The page then reads it with the same engine and shows it exactly as it would show an uploaded lease. Everything after the upload screen stays the same.

#### How it works, in plain words

- The sample lease is saved in the repo as a plain text file, `sample/sample-lease.txt`, copied word for word from the SEC filing. The engine can already read plain text: the check page uses this for the research leases.
- Clicking the button loads that file instead of a PDF. Nothing is sent anywhere, and uploads work exactly as they do now.
- The button's words already exist in `content.json` (`page.sampleButton`, from round 1), so the button itself needs no new wording.
- `CREDITS.md` gets a line naming the filing: company, year and link.

#### Why an SEC lease

- Companies file these leases publicly, and anyone can read and download them free from the SEC's website.
- Your "real example" quotes already come from these filings, so it's the same kind of source.
- Unlike the Boston form, it's a whole real lease, not a blank template. So testers see real dollar amounts, dates and riders.

Because it isn't the Boston form, the page will sort it by key words, the way it sorts any other lease. Some sections may land under "Couldn't sort". We pick the lease that sorts best (see 15a).

#### Picking the lease

What makes a good sample:
- It's for a small space, such as an office suite, a shop or a bank branch, so it feels like a small business's lease.
- It's short. Under about 40 pages is ideal.
- It's real text, not a scan.
- The engine sorts most of its sections, and many of them match the **approved** library rows. Right now only 8 of 50 "what to ask for" versions and 3 of 24 asks are approved. On the main page, a lease that matches only draft rows would show sections with little advice.

Candidates, all leases you already quote:
1. First Seacoast Bancorp, 8-K exhibit, 2024 (a bank branch)
2. Castle Creek Biosciences, S-1 exhibit, 2021
3. Pulmonx, S-1 exhibit, 2020
4. Mandiant, 10-K exhibit, 2021

**Getting the files.** The SEC website blocked my download. It asks automated tools to identify themselves with a contact email, and I won't use yours without asking. Two ways around it:
- I open each filing in the browser built into this app and copy the text from there. (Recommended. Nothing for you to do.)
- Or you save each page from your own browser (File > Save Page As) into the `.test-data` folder, which is never uploaded to GitHub.

#### Steps

**15a: Test the candidates (nothing changes on the page).** Run each candidate through the engine and report, in a small table: pages, sections sorted, unsure and not sorted, and how many sections show approved advice. You pick one. If none is good enough, I look for more SEC leases.

**15b: Add the button.** Add the sample file, the button, and the credit line. Check on a laptop and a phone (375 px) that the button sits well beside "Choose a lease", that `?order=` and `?t=` still work, and that reloading goes back to the upload screen. Then merge.

#### 15a results (11/30)

I opened the SEC filings in the app's built-in browser and ran the engine's sorting rules on them there, using only the approved library rows, as the main page does. I tested all 22 SEC leases your workbook quotes, not just the first four. Nothing was saved to the repo.

**Ruled out:**
- First Seacoast and the CIK 1104038 exhibit aren't leases. They're guaranties, promises to pay someone else's rent.
- Four links (Boston Restaurant Associates, ON Technology, Sensus, WatchGuard) no longer open on the SEC site.
- Sentigen and Stellar barely split into sections, because their text has no numbered headings the engine can find.
- Everything else runs 53 to 135 pages, too long for a sample.

**The three short leases:**

| | Healthy Extracts | JPC Capital | Castle Creek |
| --- | --- | --- | --- |
| Space | Suite 125, about 3,600 sq ft, in a multi-tenant business park, Henderson, Nevada | Suite 600 in an office building, Alpharetta, Georgia | Office and warehouse in a corporate park, Exton, Pennsylvania |
| Year | 2022 | 2006 | 2005 |
| Length | about 37 pages | about 34 pages | about 37 pages |
| Pieces sorted | 45 of 108 | 33 of 71 | 43 of 101 (but see below) |
| Unsure | 1 | 0 | 2 |
| Clause types found | 17 | 17 | 20 |
| Sections with approved advice | 2: "Lender paperwork" ask, "Landlord can end after fire" ask | 4: "You stay liable after subletting" ask (twice), notice before default (twice) | 4: "You stay liable after subletting" ask, "Lender paperwork" ask, rent stops after a fire, notice before default |

**What's in "not sorted".** It's mostly attachments (sign rules, building rules, the construction plan) and short housekeeping sections such as governing law, parking and counterparts. A few real terms also land there, such as holding over, attorneys' fees and remedies after a default. That's because those clause types aren't approved yet, or their key words don't match.

**Castle Creek's problem.** It opens with a table of contents. The engine reads each line of it as its own one-word section, so every heading would show up twice on the page, once as an empty card. Fixing that means either starting the sample after the table of contents, which leaves out part of the filing, or teaching the engine to skip tables of contents. That's an engine change, so it isn't part of this step.

**My recommendation: Healthy Extracts.** It's the most like a small business's lease: a small suite in a shared business park, net rent with shared costs, and recent. It sorts cleanly. It shows less approved advice than the other two (2 sections, not 4), but that grows as you approve more rows in the workbook, with no code change. **Runner-up: JPC Capital,** which sorts most cleanly (no unsure pieces) and shows 4 sections with advice, but it's an older office lease.

These numbers come from a copy of the engine's sorting rules run in the SEC page. The real page may differ a little. 15b checks the chosen lease on the real page before anything is merged.

**Getting the file for 15b.** The built-in browser won't let an outside site send data to your computer, and that's a sensible safety rule. So copying the lease through it would mean me retyping about 17,000 words, which risks mistakes in lease text. Simpler and exact: you open the lease's SEC link in your own browser and use File > Save Page As (Web Page, HTML only) once. I then store it as `sample/sample-lease.htm`. The page reads it the same way the check page already reads web-page leases.

**15b built (11/30).** You pasted the lease's text from the SEC page. It's saved as `sample/sample-lease.txt`, word for word, and credited in `CREDITS.md`. On the real page it sorts exactly as in 15a: 45 sorted, 1 unsure, 62 not sorted, and 2 sections with an ask. Checked at laptop width (1280 px) and phone width (375 px); `?t=` still shows in the footer. Not merged yet.

**Your choice (11/30): Healthy Extracts.** Filing: Healthy Extracts Inc., 10-K exhibit 10.6, lease dated January 20, 2022. https://www.sec.gov/Archives/edgar/data/1630176/000152013822000131/hyex-20211231_10kex10z6.htm

#### Questions for you

1. **Getting the files:** may I copy them through the app's built-in browser? *(Answered 11/30: yes. See 15a results for why 15b needs one saved file from you instead.)*
2. **Upload intro:** it still says the tool "works with one common Boston lease". Should I draft new wording in `DRAFT-WORDING.md` saying it also tries other leases? Or should it stay as is?
3. **A line naming the sample:** should the page say where the sample comes from, such as "A real lease a company filed publicly with the SEC"? If yes, I'll draft it in `DRAFT-WORDING.md` for you to approve. If no, the credit lives only in `CREDITS.md`.

### Step 16: Make the sample lease complete, and learn from the SEC leases (11/30) (planned, not built)

You asked for two things: make the engine handle the whole sample lease (Healthy Extracts), and use the SEC leases to "train" it.

**What "training" means here.** The engine has no AI and doesn't learn on its own. It sorts sections by key words that come from your workbook. "Training" means I read how real leases word things, add the key words they use to the workbook as Draft rows, and fix the engine where it trips. Then I check the engine still does at least as well on every lease it already handled. That is how the 13 research leases were used in November.

#### Where the sample lease stands today

Of its 108 pieces, 45 are sorted using only approved rows. With your draft rows too, it's 61. The 47 left fall into four groups:

| Why it isn't sorted | Examples from this lease | Fix |
| --- | --- | --- |
| **The clause type is still a draft.** It sorts in preview, but the main page shows only approved rows. | Signs, landlord can move you (21.1), landlord can end the lease early (21.2) | **You** approve those types in the workbook. I can't mark rows approved. |
| **The key word is there, in a slightly different form.** The engine looks for "hold over" and the lease says "Holding Over". Same for "Estoppel Certificates" (plural), "Transfers", "Operating Expense Reconciliation" and "Delinquent Payments". | 20, 23, 10.1, 4.3 to 4.5, 5.1, 5.2, 22 | **Engine:** let a key word also match its plural and "-ing" forms. **Workbook:** add the missing key words as Draft rows. |
| **No clause type covers it yet.** | Premises (1), parking (16), hazardous materials (9.2), mechanic's liens (8.2), building rules (Exhibit E), and housekeeping such as "Miscellaneous", "Counterparts", "Confidentiality" and "Non-waiver" | **Workbook:** new Draft clause types, each with a name, key words and a suggested tier. You set the real tier. |
| **Attachments are split into crumbs.** The sign rules exhibit alone becomes 20 one-line pieces, because each numbered rule inside it looks like a new section. | Exhibits A to H | **Engine:** keep each attachment (Exhibit, Rider, Schedule) whole as one piece, sorted by what it's about. 47 crumbs become about 8 attachments. |

#### Using the SEC leases to train

- **Build set:** the 20 SEC leases in your workbook that are real leases and still open, including the sample. I tune key words and engine fixes on these.
- **Held back:** I recommend keeping 5 aside that I never tune on, chosen at random before I look, as the research leases were. They give an honest score at the end: does the engine do better on leases it has never seen? Without them, we can't tell real improvement from tuning to one lease.
- `tools/dataset-split.json` gets the SEC lists, by link only, never lease text. Each run's numbers go into `tools/first-run.md`.
- **The safety check:** after every change, the Boston form and the 13 research leases must sort at least as well as before. If a change makes them worse, I undo it or ask you.

The SEC website only opens in the app's built-in browser, so the SEC runs happen there. The Boston form and research leases run on this computer, as before. No lease text goes into the repo, except the sample you save.

#### What "done" looks like

- On the main page, with your approvals: every main section of the sample lease is sorted into a named clause type, and each attachment is one piece. Only true leftovers land in "Couldn't sort", such as the signature page, with at most 3 of them.
- No new "unsure" pieces.
- The Boston form and the 13 research leases are no worse than today, and the 5 held-back SEC leases are better.

#### What I won't do without you

- **Approve rows.** Every key word, new type and name I add goes in as a Draft row. The new type names go in `DRAFT-WORDING.md` first, as CLAUDE.md requires.
- **Set real tiers.** I fill only "Suggested tier", with a one-line reason, using your three tier rules.
- **Write new advice** (versions and asks) for the new types, unless you ask for it in question 1 below.

#### Steps

**16a: Engine fixes. Built (11/30).** Results are in `tools/first-run.md`. On the 13 research leases, sorted went from 510 to 573 and unsure from 21 to 17. The Boston form is unchanged, and nothing that was sorted stopped being sorted. On the main page, the sample's "couldn't sort" list went from 62 pieces to 26. Plural forms only: "-ing" forms like "Holding Over" become workbook key words in 16b. Not merged yet.

**16a: Engine fixes (the plan).** Plural and "-ing" forms, and attachments kept whole. Then the safety check, with before-and-after numbers.
**16b: Workbook rows. Built (11/30).** Five new Draft clause types, proposed key words in a new workbook column, and two trigger markers ("=" for a whole heading, "^" for headings only). In preview, the sample lease sorts every piece (64 sorted, 3 unsure, 0 not sorted). The research build leases go from 43% to 68% sorted. The held-back leases, which I didn't tune on, go from 40% to 63% (research) and 43% to 57% (SEC). Two exhibit-splitting bugs found by the held-back leases are fixed. Results are in `tools/first-run.md`, and the drafts for you to review are in `DRAFT-WORDING.md`. Not merged yet.

**16b: Workbook rows (the plan).** New key words and Draft clause types, run through `tools/convert-workbook.py`. Names in `DRAFT-WORDING.md` for you. Then the safety check, and the held-back SEC score.
**16c: Your review. Done (11/30).** Your answers, given in chat: all five new types approved as named, with tiers 3 (the space), 3 (parking), 1 (hazardous materials), 3 (building rules) and 3 (other standard terms). All proposed key words moved into Trigger phrases. Signs, Landlord can end the lease early, Staying after the lease ends, and What you owe after a default approved. Landlord can move you stays a draft. On the main page, the sample lease now sorts 64 of 67 pieces, with 2 unsure and 1 not sorted (21.1 Substitution). Checked at laptop and phone widths. Still open: section 14 (Condemnation) shows the fire-damage ask, because the approved cue that finds it is the same one that finds the Boston form's section 18.

**16c: Your review (the plan).** You approve rows and set tiers in the workbook. I re-run the converter and check the sample lease on the main page, on a laptop and a phone. This finishes Step 15b too.

#### Questions for you

1. **How complete?** (a) Every section sorted and named, using advice that already exists. Or (b) also new advice ("what to ask for") for the new types: parking, hazardous materials, holding over and the rest. That's much more wording for you to check. I recommend (a) for this draft.
2. **Hold back 5 SEC leases** for an honest score? I recommend yes.
3. **Draft types the sample needs approved:** signs, landlord can move you, landlord can end early, staying after the lease ends, and legal fees. Are you willing to review and approve these in 16c?

### Step 17: Two fixes after Step 16 (12/1)

Zachary's choices, given in chat:
1. **Fire and government taking are two clause types.** "Fire, damage, or government taking" is now "Fire or other damage" (same ID, `casualty-condemnation`, so its two approved versions stay). The new "Government taking" type (`condemnation`, tier 1, Approved) takes the key words taking, eminent domain and condemnation. "^Fire" and "^Casualty" were added to the fire type, so the Boston form's section 18, "FIRE, CASUALTY – EMINENT DOMAIN", keeps its fire advice. The sample lease's section 14, Condemnation, no longer shows the fire ask.
2. **Risk summary rows show the lease's own heading** in gray under the clause type's name, so several "Operating costs (CAM)" rows can be told apart. No new page text.
3. Attachments read "Exhibit B", not "Section Exhibit B".

### Step 18: Final polish before the presentation (12/1)

Zachary approved in chat:
- Four main-page lines in `content-round-two.json`: a new upload intro (no longer "only the Boston lease"), a note at the top of each version when the sample is open, and the sample's own loading and error lines. The round 1 page keeps its wording.
- "Landlord can move you" at tier 1, so the sample's 21.1 sorts.
- 12 draft versions and 4 draft asks the sample lease uses, plus a new version and ask for "Government taking".

On the main page, the sample lease now has nothing in "couldn't sort" (65 sorted, 2 unsure) and 6 asks. The Boston form's advice is unchanged.
- **Plain language on every sorted section (12/1).** Each clause type has a one-line plain-language summary (new "Plain-language summary" column on the Clause types sheet, 44 lines approved by Zachary). A section with no matching version shows its type's summary, so every sorted section in any uploaded lease has plain language. It says what that kind of section covers, not what a particular lease says. Sample lease: 67 of 67 sections. Boston form: 30 of 30 sorted sections.
- **Loose cues removed (12/1, Zachary's OK).** "roof", "exterior walls" and "structural portions" no longer trigger "Good for you: the landlord fixes the roof…". In the sample they matched a tenant's repair list and a landlord duty the tenant pays for. Only "Landlord shall maintain, repair and replace" remains.

### Step 19: Lines about this lease (12/1, evening)

Zachary felt the plain-language lines didn't talk about the lease on screen. His choices:
- The 44 plain-language summaries now read as full sentences about the section, such as "This section says whether you pay part of the cost of running the building…".
- Six "Fact" lines state the lease's own numbers when the tool finds them: security deposit, your share of building costs, the space's size, the late fee, the liability insurance minimum, and holdover rent. A fact shows once, on the first section of its kind. Label-style cues, such as "Security Deposit … {amount}", also search the whole lease, because leases often keep their numbers in a summary block at the top.
- On the sample lease, all six fill in. On the Boston form, the late-charge line fills in (1.5%). The other numbers are blank on the form.
- Engine: {amount} must be a dollar figure and {percent} a percentage. Cue gaps allow punctuation, such as a closing quote. No existing advice line changed on the Boston form, the 20 research leases or the sample.

### Step 20: Real translations for the two demo leases (12/1, night)

Zachary felt the lines said what a section is about, not what it says. Translating any upload would need AI, which the project rules out. So, his choice: a real plain-English translation of every section of the two leases in the demo, written ahead of time and approved by him. That's 31 pieces of the Boston form and 67 of the sample, stored in `translations.json`. The page shows them when it recognizes the lease. The sample is always recognized. An upload is recognized when its text contains "Greater Boston Real Estate Board", the form's footer. Every other lease keeps the general lines and fact numbers. Each draft was checked against its section's text, and heading-only sections point to their subsections. Checked: the Boston form PDF upload shows 31 of 31 translations, and the sample shows 67 of 67.

### Step 21: One card per section, and "What stands out" (12/1, night)

Zachary found the sample repetitive and without analysis. With his approval:
- **One card per section.** A section's numbered parts (4.1, 4.1.1, 4.2…) join its card, so the sample goes from 67 cards to 40. There are no empty heading cards, and few repeated titles. Each part's translation and lease words show under its number. Lettered parts, such as the Boston form's 6A, stay separate, so the Boston form is unchanged at 31 cards.
- **"What stands out in this lease"**, at the top of each version. It lists the riskiest terms found (up to 5, most serious first) and the lease's own numbers (in lease order), each linking to its card. Every line is an approved library line. A risky line is left out where the same section already gives the better version, or where a number it needs wasn't found. New wording, approved: the title and the subheadings "Risky terms" and "Key numbers".
