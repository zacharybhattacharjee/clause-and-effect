# Draft wording for Step 9

Status: **unverified.** Claude wrote all of this for Zachary to check. Nothing here is on the page yet.

How to review it:
- Change anything you want, right in this file, or tell me the changes.
- Pay the most attention to the word meanings. They are legal content, and the testers will rely on them.
- Once you approve a section, I copy it into `content.json` and build that part. Until you've checked each draft, its field name stays in a new `unverified` list in `content.json`. You delete a name when you've checked it.

---

## 9a. What the tool does, and each version

Approved on 10/26 and copied into `content.json`. Each field is named in the `unverified` list there until you check it on the page.

### The intro at the top of the page (`page.intro`, replaces the current one)

Now: "These are three ways to show the same part of a commercial lease. Look at each one."

> Before you sign a commercial lease, you need to know two things: what you can ask to change, and what can cost you the most. This tool finds key clauses in a lease and shows them three ways. Look at each one.

### The upload screen intro (`page.uploadIntro`, replaces the current one)

Now: "Upload a commercial lease as a PDF. The tool finds the key clauses and shows them three ways."

> Upload a commercial lease as a PDF. The tool finds the key clauses and shows them three ways. It works with the Greater Boston Real Estate Board standard form, or a lease that uses the same wording.

### The privacy note (`page.privacyNote`, replaces the wrong one)

Now: "Your lease is sent to Anthropic's AI service to be read. This tool does not keep a copy." This is no longer true, so the page leaves it off today.

> Your lease stays on this computer. The tool reads it here and does not send it anywhere or keep a copy.

### One line under each version heading (new `description` on each version)

These describe what's on the screen, without saying which version is better, so they don't steer testers. Each line stays with its version when `?order=` changes the numbers.

| Version | Line |
| --- | --- |
| A (as written) | The key clauses, word for word as the lease writes them. |
| B (plain language and marks) | The same clauses as the lease writes them, with plain-language notes, a risk number, and what to ask the landlord. |
| C (most serious first) | Short cards, starting with the clause that can cost you the most. Open a card to see the plain-language notes and the lease text. |

### The Version 3 card button (`page.showDetails` and `page.hideDetails`, new)

The cards now say "Show the lease text", but the button also opens the plain-language notes.

> Show the details

> Hide the details

## 9b. Home button

Copied into `content.json` on 10/26, and named in the `unverified` list there.

The "Clause & Effect" name at the top becomes the button, so there's no new visible wording. Screen readers hear the name, then this:

| Field | Wording |
| --- | --- |
| `page.homeLabel` | Back to the start |

## 9c. Tap a word to see what it means

Approved on 10/26 and copied into `content.json` (`page.glossaryHint` and `glossary`). Both are named in the `unverified` list there until you check them on the page.

### The hint shown above the lease text (`page.glossaryHint`)

> Tap an underlined word to see what it means.

### The word list (`glossary`)

Each entry has the words as the lease writes them, and a meaning. Only the first time a word appears in each clause gets an underline, so the lease text doesn't turn into a sea of dotted lines. All 23 come from the three clauses on the page.

**Who's who and what's rented**

| Lease words | Meaning |
| --- | --- |
| LESSOR | The landlord: the owner who rents the space to you. |
| LESSEE | You, the tenant: the business renting the space. |
| leased premises | The space you are renting. |

**6B. Operating cost escalation**

| Lease words | Meaning |
| --- | --- |
| additional rent | Money you owe on top of your base rent. The lease counts it as rent. |
| operating expenses | The landlord's costs of running and keeping up the building and its land. This section lists what counts. |
| capital expenditure | Money spent on a lasting improvement to the building, such as a new boiler or roof. |
| amortized | Spread out over several years. You pay a yearly share, not the whole cost at once. |

**13. Assignment and subleasing**

| Lease words | Meaning |
| --- | --- |
| assign | Hand your lease over to another business, which takes your place as tenant. |
| sublet | Rent some or all of your space to another business while you stay the tenant. |
| prior written consent | Permission in writing, which you must get before you act. |
| Notwithstanding | Even so. Here: even if the landlord says yes. |
| liable | Legally responsible. If someone else doesn't pay, you must. |
| covenants | Promises you make in the lease. |

**19. Default and bankruptcy**

| Lease words | Meaning |
| --- | --- |
| default | Failing to do something the lease requires, such as paying rent on time. |
| written notice | A written message from the landlord about a problem. Your time to fix it starts from the notice. Section 20 says when a notice counts as delivered, which can be when it is mailed. |
| insolvent | Unable to pay your debts as they come due. |
| for the benefit of creditors | Handing your business property to someone who sells it to pay the people you owe. |
| re-enter and take complete possession | Come back into the space and take it back from you. |
| effects | Your belongings in the space, such as furniture, equipment and stock. |
| without prejudice to any remedies | Without giving up any of the landlord's other ways to get paid. |
| arrears | Money that is overdue. |
| indemnify | Pay someone back for a loss. Here, you pay the landlord back for the rent it loses. |
| residue of the term | The time left on the lease. |

**Check these closely:**
- **written notice.** The meaning points to section 20, because that's where the form says when a notice counts as served. Check that you're comfortable with "can be when it is mailed".
- **re-enter and take complete possession.** This gives only what the words mean. It doesn't say whether Massachusetts law limits how a landlord can do it. Decide whether testers need that.
- **additional rent.** "The lease counts it as rent" is how I read the words "additional rent hereunder". Check it against your reading of the form.

## 9d. What to do next

Approved on 10/26 and copied into `content.json`. The three fields are named in the `unverified` list there.

A box at the end of Versions 2 and 3 that gathers every ask on the page into one list.

| Field | Wording |
| --- | --- |
| `page.nextStepsTitle` | What to do next |
| `page.nextStepsIntro` | Here is every ask on this page in one list. Before you sign, send it to the landlord in writing, and keep a copy. |
| `page.printButton` | Print this list |

The asks themselves come from `clause-types.json`, as they do now. I didn't write new asks.

---

## Simpler wording before going live (drafted 10/26)

Status: **approved on 10/26 and copied into `content.json`,** using the second-pass versions where they overlap. Every changed field is named in the `unverified` list there. You asked for descriptions an average business owner can understand right away.

What changed in these drafts:
- Short sentences, mostly under 12 words.
- No legal or design words: no "clause", "governs", "plain-language notes" or "risk number".
- The version lines still only say what's on the screen, not which version is better.

### Lines I drafted earlier

| Field | Now | Suggested |
| --- | --- | --- |
| `page.intro` | Before you sign a commercial lease, you need to know two things: what you can ask to change, and what can cost you the most. This tool finds key clauses in a lease and shows them three ways. Look at each one. | See what you can ask to change in your lease, and what could cost you the most. Try all three versions. |
| `page.uploadIntro` | Upload a commercial lease as a PDF. The tool finds the key clauses and shows them three ways. It works with the Greater Boston Real Estate Board standard form, or a lease that uses the same wording. | Choose your lease as a PDF. The tool pulls out the parts that matter most. It works with the Greater Boston Real Estate Board standard lease. |
| `page.privacyNote` | Your lease stays on this computer. The tool reads it here and does not send it anywhere or keep a copy. | Your lease stays on your computer. Nothing is sent or saved. |
| `versions.A.description` | The key clauses, word for word as the lease writes them. | The lease's own words. |
| `versions.B.description` | The same clauses as the lease writes them, with plain-language notes, a risk number, and what to ask the landlord. | The lease's own words, explained simply, with how risky each part is and what to ask for. |
| `versions.C.description` | Short cards, starting with the clause that can cost you the most. Open a card to see the plain-language notes and the lease text. | The riskiest parts first. Tap a card to see more. |
| `page.nextStepsIntro` | Here is every ask on this page in one list. Before you sign, send it to the landlord in writing, and keep a copy. | Everything to ask for, in one list. Send it to the landlord in writing before you sign. |

Two of these say a little less than before:
- **The upload line** drops "or a lease that uses the same wording". That's still true, but most owners won't know whether their lease uses the same wording.
- **The next-steps line** drops "and keep a copy". Add it back if you want it.

### Your own lines, which you may also want simpler

You wrote these earlier, so I've only suggested changes. Keep any as they are.

| Field | Now | Suggested |
| --- | --- | --- |
| `page.governsSample` | The plain-language explanations help you read the lease. The lease text governs. | These explanations help you read the lease. If they ever differ, the lease's own words win. |
| `page.youMeans` | In these explanations, "you" means the tenant: the business renting the space. | "You" means your business, the tenant. |
| `tags.consequence.scale` | Ranked from 1, the clause that can cost you the most. | Number 1 could cost you the most. |
| `page.notFoundNote` | The tool did not find these clauses. The lease may not have them, or the tool may have missed them. | The tool didn't find these parts. Your lease may not have them, or the tool may have missed them. |

The other lines are already short and clear, so I left them alone: the title, "Upload Your Lease", the reading message, the error message and the tap-a-word hint.

### Second pass: a Boston owner using it for the first time

Picture someone who runs a café or a salon, has never read a lease closely, and just got one by email from a broker. I went through the page screen by screen and asked where they'd get stuck.

**Wording changes.** These replace the suggestions above where they overlap.

| Where | The owner thinks | Suggested |
| --- | --- | --- |
| Upload screen (`page.uploadIntro`) | "Is mine a Greater Boston Real Estate Board lease? How would I know?" | Choose your lease as a PDF. The tool pulls out the parts that matter most. It works with one common Boston lease: look for "Standard Form Commercial Lease" at the top of page 1. |
| Privacy note (`page.privacyNote`) | On a phone: "What computer?" | Your lease never leaves this device. Nothing is sent or saved. |
| Sample button (`page.sampleButton`, your line) | "Instead of what? Is this my lease?" | Try it with a sample lease |
| Error (`page.error`, your line) | "What does 'select the text' mean?" Most owners get a scanned copy, which is exactly when this appears. | The tool couldn't read this file. If it's a scan or a photo, ask your landlord or broker for the original PDF. |
| Top of Versions 2 and 3 (`tags.consequence.scale`, your line) | "Risk of what?" | Number 1 could cost you the most money, or your space. |
| What to do next (`page.nextStepsIntro`) | "Can I just email this to the landlord?" | Everything to ask for, in one list. Email it to your landlord or broker before you sign, and keep a copy. |

**Things wording can't fix.** These are layout or content calls, so they're yours. Each comes from the same first-time owner.

1. **"Who do I ask, and do I need a lawyer?"** The page says to ask the landlord, but many first-time owners won't feel able to. One line pointing to free help, such as the Community Business Clinic, could matter most of all. Any wording that names the CBC goes through this file first. You'd also need to confirm the clinic is happy to be named.
2. **The tap-a-word hint is easy to miss.** It sits in the notes box at the top. On a phone, the owner has scrolled well past it before seeing the first dotted underline. Moving it next to the first lease text would be a layout change.
3. **Blank form, blank gaps.** Your test PDF is the blank form, so 6B reads "…percent of any increase in operating expenses over those incurred during the calendar year ." with gaps where the numbers go. A tester may think the tool broke. Testing with a filled-in copy would avoid that, as long as it has no real tenant's details.
4. **"Version 1, 2, 3" means nothing to an owner.** That's on purpose for testing, and the intro now says to try all three. Just know that a real owner, rather than a tester, would want one view, not three.
5. **"Upload a different lease" is the first button after the upload.** A first-timer might press it, thinking it's the next step. Moving it below the versions would be a layout change.
6. **Many Boston owners read English as a second language.** That's 9e (translate), which you set aside until after testing. Worth noting as something to watch in testing.

## Workbook fixes from the first engine run (drafted 11/3)

Status: **for you to paste into `library/clause-library.xlsx`.** I haven't changed the workbook. After you paste them, run `python3 tools/convert-workbook.py` (or ask me to), and the engine picks them up. Until then, the same fixes are in `library/proposed-fixes.json`, so the check page can try them. Delete that file once they're in the workbook.

I tested every fix below on the GBREB form and the 13 build leases, by applying them to a temporary copy. Both columns include the engine fixes listed next:

| | Today's library | With these fixes |
| --- | --- | --- |
| GBREB form (31 pieces) | 18 sorted, 0 unsure, 13 not sorted | 27 sorted, 0 unsure, 4 not sorted |
| 13 build leases | 459 sorted, 21 unsure | 511 sorted, 21 unsure |

On the form, only the title area, 1 parties, 2 premises and 27 other provisions stay "not sorted". They have no clause type, which is accurate.

(Earlier I wrote "28 sorted, 3 not sorted". That was a counting mistake: it's 27 and 4.)

### Two engine fixes I already made (code, not the workbook)

- **LESSOR and LESSEE now match Landlord and Tenant.** Every cue phrase in the workbook says "Landlord" and "Tenant", but the GBREB form says "LESSOR" and "LESSEE", so most versions couldn't match the form. The engine now reads the two pairs as the same words. Keep writing cues with Landlord and Tenant.
- **Sections 6 and 11 no longer take their parts' text.** On the form, 6A's and 11A's text starts beside the parent heading. The engine now gives that text to 6A and 11A, and drops headings with no text of their own, such as 6 "RENT ADJUSTMENT".
- **A phrase inside a longer matched phrase doesn't count again.** "maintenance" inside "Common Area Maintenance" now counts only for building costs, and "in good order" inside "good order and condition" counts once.
- **The heading wins a close call.** When two types are close but only one of them appears in the section's heading, the heading's type wins. A section headed "BROKERS" that also mentions "indemnify" is now about brokers.

### Why some build-lease sections became unsure

With my first list of fixes, 13 build-lease sections became unsure and 8 stopped being unsure, so the count rose by 5, not by 5 particular sections. The 13 came from four phrases:

| Phrase | Sections | What it was | Fix |
| --- | --- | --- | --- |
| "brokers", "brokerage" (new brokerage type) | 4 | Sections headed "BROKERS" also mention "indemnify" and "hold harmless". Brokerage was right. | The heading rule above. No change to the phrase. |
| "maintenance" (repairs) | 5 | Three are one mixed section ("Repairs, Maintenance, Services and Utilities"), one is "Maintenance, Repairs and Alterations", and one is "Common Area Maintenance Charges". | The phrase-inside-a-phrase rule fixes the last one. The other two really are about two things, so "unsure" is honest. |
| "use of the premises" (use) | 3 | Too common in lease text, such as inside subletting and rooftop sections. | Removed from the use triggers. "Use" is added instead, and as a single word it counts only in headings. |
| "in good order" (repairs) | 1 | It counted twice, next to "good order and condition". | The phrase-inside-a-phrase rule. |

With the changes below, the build leases' unsure count stays at 21. Three sections still change to unsure, and each heading names two topics: "Repairs, Maintenance, Services and Utilities", "Maintenance, Repairs and Alterations" and "Premises, Term and Use".

### Changes to existing rows

Paste each "new value" over the whole cell.

**Clause types sheet, "Trigger phrases" column:**

| Clause type ID | Why | New value |
| --- | --- | --- |
| rent-base | "escalation" made 6A and 6B unsure. Rent on the form is "fixed rent at the rate of", and 6C is about the Price Index. | Base Rent; Annual Rent; Minimum Rent; Fixed Rent; rent adjustment; rent at the rate of; CPI; Consumer Price Index; Price Index |
| operating-costs | "Additional Rent", "Base Year" and "proportionate share" also appear in tax clauses, so 6A looked like both. The form's heading says "operating cost". | Operating Expenses; Operating Costs; operating cost; Common Area Maintenance; CAM |
| repairs | The form's heading is "MAINTENANCE", and its wording is "agrees to maintain" and "in good order". | repair; maintain; maintenance; agrees to maintain; maintain the structure; good order and condition; in good order; in good repair; HVAC; structural; roof; exterior walls |
| condition-premises | The form's heading is "CONDITION OF PREMISES", without "the". | as is; condition of the Premises; condition of premises; Landlord's Work; Tenant's Work |
| use | The form's heading is "USE OF LEASED PREMISES". "Use" counts only in headings, since it's a single word. | Use; Permitted Use; use the Premises for; use of leased premises; for no other purpose |
| assignment-subletting | Only the heading counted before. Single words like "sublet" count only in headings. | assign; assignment; assign or sublet; sublet; sublease; transfer; change of control; recapture |

**Versions sheet:**

| Version ID | Column | Why | New value |
| --- | --- | --- | --- |
| casualty-landlord-may-terminate | Cue phrases | "fire or other casualty" is in every casualty clause, so it doesn't tell this version apart. The form still matches through "Landlord may … terminate this Lease". | Landlord may ... terminate this Lease; days after the damage |
| transfer-tenant-stays-liable | Cue phrases | The form says "shall remain liable". | remain primarily liable; shall not relieve Tenant; shall not release Tenant; shall remain liable |
| subordination-only | Cue phrases | The form says "subject and subordinate to any and all mortgages". A lease that also has a non-disturbance promise will match both versions, and both will show. | subject and subordinate to the lien of any mortgage; subject and subordinate to |
| opex-base-year | Numbers to fill | The converter's one problem: `share` is listed, but the sentence has no `{share}`. | base_year |

### New clause types

These fill the gaps on the form (sections 9, 10, 22, 24 and 26). Add each as a new row on the Clause types sheet. The "Plain name" is owner-facing wording, so it's a draft for you to change. Tier stays blank for you.

| Clause type ID | Plain name (draft) | GBREB section | Trigger phrases | Tier | Status |
| --- | --- | --- | --- | --- | --- |
| liability-of-owner | Limits on what the landlord owes you | 26 | liability of owner; liability of landlord; landlord's liability; limitation of landlord's liability; no owner of the property | | Draft (Claude) |
| force-majeure | Delays no one can control | 24 | force majeure; beyond the control of; beyond its reasonable control; acts of God; unavoidable delays | | Draft (Claude) |
| brokerage | The real estate broker | 22 | brokerage; broker; brokers; brokerage commission; real estate broker | | Draft (Claude) |
| compliance-with-laws | Following laws and local rules | 9 | compliance with laws; comply with all laws; applicable laws; by-law or ordinance | | Draft (Claude) |
| insurance-increase | Uses that raise the building's insurance | 10 | fire insurance; make voidable any insurance; extra insurance premiums; increase the rate of insurance; rate of fire insurance; increase in insurance premiums | | Draft (Claude) |

These have no versions yet, so they'll show as sorted but with nothing to explain until you add versions.

### Your call

- **Section 10, "FIRE INSURANCE",** now has its own type, `insurance-increase` (you decided on 11/3). Section 17 still sorts as "insurance", and no build lease changed.
- **Parties (1), premises (2) and other provisions (27)** stay "not sorted". That seems right to me, since they're basic terms and signatures, not risks. Add types only if you want them in the tier list.
- **The 15 number blanks that can't be filled yet** wait for stage 2. I'll draft their cue phrases then.

## Round 2 test page wording (drafted 11/3)

Status: **unverified.** These lines are in `content-round-two.json`, which only the round 2 test page (`round-two.html`) reads. The live page and `content.json` are unchanged. Once you approve them, they move into `content.json` when round 2 goes live.

### My drafts, for you to approve

| Field | Draft |
| --- | --- |
| `page.draftNote` | Test version. Some wording on this page is still a draft. |
| `splash.title` | How this works |
| `splash.whatItIs` | This tool reads your lease and sorts its sections by what they could cost you. For each section, it shows what the lease says, what it means, and what you can ask the landlord to change. |
| `splash.sortingTitle` | How your lease is sorted |
| `splash.sorting` | Each section gets a tier, shown in red, yellow or green, always with its name. Sections the tool couldn't match go in their own group at the end, with the lease's own words. |
| `splash.versionsTitle` | Three ways to read it |
| `splash.versionsIntro` | All three show the same sections and the same explanations, arranged differently. Try each one. |
| `splash.scaleTitle` | What the tiers mean |
| `splash.wholeLeaseTitle` | The whole lease, in order |
| `splash.wholeLease` | To read every section in the lease's own order, choose “Whole lease, in order” at the top of any version. |
| `splash.chooseTitle` | Choose a version to start |
| `versions.A.name` | Lease text first |
| `versions.A.description` | Each section starts with the lease's own words, with its explanation beside them. |
| `versions.B.name` | What to ask first |
| `versions.B.description` | In each tier, sections you can ask to change come first, each with what to ask and why. |
| `versions.B.flagLine` | Flagged sections are ones you can ask the landlord to change. Each one shows what to ask, and why. |
| `versions.C.name` | Risk summary first |
| `versions.C.description` | Short summaries, highest stakes first. The lease's own words are one click away. |
| `tiers.notSetMeaning` | This section's tier hasn't been set yet. |
| `labels.flag` | You can ask about this |
| `labels.leaseSays` | The lease says |
| `labels.whatItMeans` | What it means |
| `labels.showLeaseWords` | Show the lease's words |
| `labels.hideLeaseWords` | Hide the lease's words |
| `labels.whyYouCanAsk` | Why you can ask |
| `labels.nextStep` | Next step |
| `labels.realExample` | In a real lease |
| `labels.wholeLease` | Whole lease, in order |
| `labels.howItWorks` | How this works |
| `labels.close` | Close |
| `labels.printPage` | Print this page |
| `labels.onThisPage` | On this page |
| `labels.notSortedIntro` | The tool couldn't match these sections to a clause type. Read the lease's own words, and tap an underlined word to see what it means. |
| `labels.blankNumber` | (see the lease) |
| `labels.section` | Section |
| `labels.startOfLease` | Start of the lease |

### Your own wording, from your answers

These come from your answers on 10/26 and the workbook's "How to use" sheet (the tier meanings). They need no approval, just a check that I copied them right.

| Field | Wording |
| --- | --- |
| `tiers.1.name` | Highest stakes |
| `tiers.2.name` | Costs money |
| `tiers.3.name` | Rules and paperwork |
| `tiers.1.meaning` | Could cost you the space, the business, or personal assets, or puts no limit on what you could owe. |
| `tiers.2.meaning` | Costs money, but the amount is limited or can be worked out from the lease. |
| `tiers.3.meaning` | Rules and paperwork that cost nothing directly unless you miss them. |
| `tiers.notSet` | Tier not set |
| `labels.goodForYou` | Good for you |
| `labels.whatToAsk` | What to ask |
| `labels.wordsToPropose` | Words to propose |
| `labels.ifTheySayNo` | If they say no, ask for this instead |
| `labels.legalCaution` | Wording to suggest to the landlord. It changes what the lease means, so read the final version carefully before you sign. |
| `labels.proofLine` | From a lease a company filed publicly. Larger tenants often get better terms, so this shows the wording exists, not that your landlord will agree. |
| `labels.datasetCredit` | From Leivaditi, Rossi & Kanoulas (2020), CC BY-NC 4.0. |
| `labels.unsureLine` | This section could be either of these. Check the lease's own words. |
| `labels.notSortedTitle` | Sections the tool couldn't sort |

### In the workbook, also drafts

- **Versions sheet:** "Suggested tier" and "Reason" for all 49 versions, in green cells. The real "Tier override" column is still blank. If you agree with a suggestion, copy it into "Tier override", or into the clause type's Tier.
- **Asks sheet:** "Why you can ask", "Next step" and "Softer way to say it" for all 24 asks, in green cells. Each row keeps its "Draft (Claude)" status until you approve it.

## Simpler asks, like round 1 (drafted 11/3)

Status: **for you to approve.** Nothing on the page or in the workbook has changed yet.

Round 1 testers liked short, clear bullets under one line: "Before you sign, ask the landlord in writing for:". Round 2 stacks six parts under every ask. This draft brings back the bullet and puts everything else behind one click.

### How a flagged section would look

> **Before you sign, ask the landlord in writing for:**
> - A cap or an end date on your personal guaranty
>
> *Why:* It protects your own savings.
>
> ▸ See what to say

- **The bullet** finishes the sentence "ask the landlord in writing for:". That line is your round 1 wording (`tags.negotiable.askIntro`), already approved.
- **"Why"** is one short line.
- **One closed button, "See what to say", holds the rest:** the words to propose with your caution line, the real lease example, the fallback, and the next step.

### How "What to do next" would look

> **What to do next**
>
> Everything to ask for, in one list. Email it to your landlord or broker before you sign, and keep a copy.
>
> 1. A cap or an end date on your personal guaranty. *Why:* It protects your own savings.
> 2. Written notice and time to pay before a late payment is a default. *Why:* A real lease includes this.
> 3. …
>
> [Print this list]

- It's numbered, highest stakes first, with one ask and one short "why" per line.
- The printed list adds the words to propose under each ask, so you can hand it to the landlord. Say if you'd rather print only the bullets.

### The short asks and why lines

Revised with the UX writing skill (11/3).
- **Every ask finishes the sentence** "Before you sign, ask the landlord in writing for:", so they all read the same way.
- **Asks are 14 words or fewer,** and most are under 12.
- **Each "why" is one short line.** Where a real lease example exists, the line is always "A real lease includes this." The example itself is behind the button.

These would replace the longer "Plain-language ask" and "Why you can ask" drafts in the workbook. The longer versions would move behind the button.

| Version | Ask for | Why |
| --- | --- | --- |
| default-no-notice | Written notice and time to pay before a late payment is a default | A real lease includes this. |
| default-notice-limited | Written notice before every default, not just the first few | A real lease includes this. |
| default-statutory-notice-replaced | Notice that adds to the law's notice, instead of replacing it | Otherwise you could get less time than the law gives. |
| guaranty-unlimited | A cap or an end date on your personal guaranty | It protects your own savings. |
| guaranty-payment-not-collection | A promise to collect from the business before coming to you | You should be the backup, not the first stop. |
| guaranty-survives-changes | Your written OK before your guaranty covers a renewal or change | You shouldn't owe on terms you never saw. |
| opex-full-share | Paying only cost increases over a base year, or a yearly cap | A real lease includes this. |
| opex-includes-capital | Leaving major upgrades, like a new roof, out of your share | They outlast your lease. |
| opex-estimates-only | A limit on charges above the estimate, and a look at the records | So you can plan and check the bill. |
| opex-cap-carryforward | A yearly cost cap that resets each year | Otherwise a quiet year allows a bigger jump later. |
| transfer-sole-discretion | A promise not to refuse a transfer without a good reason | Otherwise the landlord can block a sale of your business. |
| transfer-change-of-control | The right to sell your business without asking permission | It keeps the sale of your business in your hands. |
| transfer-recapture | A promise not to take the space back when you ask to transfer | Asking shouldn't cost you the space. |
| transfer-tenant-stays-liable | Release from the lease once the landlord approves your buyer | The buyer should owe the rent from then on. |
| relocation-or-lease-ends | A promise not to move you without your agreement | Moving can cost you customers. |
| relocation-cost-unstated | Moving costs paid by the landlord, and the new space finished first | A real lease includes this. |
| termination-on-notice | More notice, and repayment of what you spent on the space | A real lease includes this. |
| deposit-top-up | More time to refill the deposit, such as 30 days | A few days may not be enough. |
| utilities-no-liability | Lower rent if an outage the landlord causes lasts more than a few days | You shouldn't pay full rent for space you can't use. |
| utilities-no-rent-reduction | Lower rent if a service is out for more than a few days | You shouldn't pay full rent for space you can't use. |
| surrender-remove-all | Removing only the changes the landlord names in writing | You'll know your move-out costs up front. |
| casualty-landlord-may-terminate | No rent while the space is unusable, and a way out if repairs drag | A real lease includes this. |
| subordination-only | A promise from the landlord's lender to keep your lease | Without it, a new owner might not keep your lease. |
| no-early-exit | A way to end the lease early, with notice and a fee | It limits what closing could cost you. |

### Two more page lines, for "Risk summary first" and the ask bullets

| Field | Draft |
| --- | --- |
| `labels.thingsToAsk` | Things to ask for |
| `labels.why` | Why |

### One new button label

Buttons work best at 2 to 4 words, so the label is shorter than my first draft.

| Field | Draft |
| --- | --- |
| `labels.moreAboutAsk` | See what to say |

## Still yours to decide

- **9e. Translate.** I left it out, as you asked. It waits until after testing.
- **Who does the asking.** "Send it to the landlord" leaves out a lawyer or broker, as question 12 in the first plan suggested. Watch whether testers ask "who?".

## New clause types and key words (drafted 11/30, Step 16b)

**Approved by Zachary on 11/30**, except "Landlord can move you", which stays a draft. The tables below are kept as a record.

All of this is in `library/clause-library.xlsx` as drafts. Nothing shows on the main page until you approve it. To see it now, add `?preview=1` to the page address.

### Five new clause types (Clause types sheet, rows 40 to 44)

The plain name is what the page shows on each card. The tier column is yours. I only filled "Suggested tier", using your three rules.

| ID | Plain name (my draft) | Suggested tier | Reason |
| --- | --- | --- | --- |
| premises | The space you're renting | (blank) | Either way: the size of the space sets the rent and your share of shared costs, which can be worked out (tier 2), but most of this section only describes the space (tier 3). |
| parking | Parking | (blank) | Either way: if the lease charges for parking, the cost is limited and can be worked out (tier 2); if parking comes with the space, it's rules (tier 3). |
| hazardous-materials | Hazardous materials | 1 | Cleanup costs have no limit, and they can come from employees, contractors or visitors, not only from the owner's own choices. |
| building-rules | Building rules | 3 | Rules and paperwork. |
| general-terms | Other standard terms | 3 | Rules and paperwork. Covers housekeeping sections: "Miscellaneous", "Counterparts", "Governing Law", "Quiet Enjoyment", "Confidentiality" and similar. |

### Proposed key words for clause types you already have

These are in a new column on the Clause types sheet, "Proposed trigger phrases (Claude's draft…)". To approve one, move it into "Trigger phrases" in the same row. Each comes from headings that went unsorted in the build leases.

| Clause type | Proposed key words |
| --- | --- |
| Base rent | =Rent, Payment of Rent, Basic Rent, Rent Adjustments |
| Operating costs | Additional Rent, Net Lease, =Audit, Tenant Audit, Expense Statement |
| Late fees | =Late Payment, =Late Payments, Delinquent, Delinquent Payment, Handling Charge |
| Repairs | good working order, good condition and repair, repair and maintenance, necessary repairs |
| Changes to the space | mechanic's lien, mechanics' lien, mechanics lien |
| Limits on what the landlord owes | Sale by Landlord, Landlord Transfers, Transfer of Landlord's Interest, Definition of Landlord |
| Landlord entering your space | Right of Entry, Entry by Landlord, =Inspection, =Entry |
| Fire, damage, or government taking | =Casualty, Casualty Damage, Damage and Destruction, Destruction and Restoration, =Destruction, Damage to Premises, Damage to Leased Premises |
| Length of lease and renewal | option to renew, Extension Option, Renewal Option |
| Condition at move-in | Work Letter, condition of leased space, Acceptance of Premises |
| What counts as breaking the lease | =Bankruptcy, Bankruptcy of Tenant, confession of judgment |
| Covering the landlord's losses | =Indemnity |
| Uses that raise the building's insurance | premium increases |
| Lender paperwork | Mortgagee Protection |
| Staying after the lease ends (draft type) | holding over |
| What you owe after a default (draft type) | =Remedies, Landlord's Remedies, Remedies of Landlord |
| Legal fees (draft type) | attorney fees, attorneys fees, attorney's fees |
| Giving up a jury trial (draft type) | waiver of trial by jury, =Arbitration, Arbitration of Disputes |
| Landlord can move you (draft type) | =Substitution, substitute space |

Two markers are new, and are explained on the workbook's How to use sheet:
- **=Rent** counts only when the whole heading is "Rent". "Additional Rent" and "Abatement of Rent" don't count.
- **^Governing Law** counts only in a heading, never in a section's text. The "Other standard terms" key words all use it, so a long section that mentions "successors and assigns" in passing isn't moved.

### Draft clause types the sample lease needs you to approve

These already existed as drafts. On the sample lease they catch sections 18, 20, 21, 21.1, 21.2 and the sign exhibits:
- Signs (`signage`)
- Landlord can move you (`relocation`)
- Landlord can end the lease early (`landlord-termination`)
- Staying after the lease ends (`holdover`)
- What you owe after a default (`damages`)

## Fire and government taking (12/1)

Approved by Zachary in chat on 12/1: the clause type name "Fire or other damage" (was "Fire, damage, or government taking") and the new clause type "Government taking", tier 1.

## Final polish before the presentation (drafted 12/1)

**Approved by Zachary in chat on 12/1**, all as drafted.

### Four page lines (main page only, `content-round-two.json`)

The round 1 page keeps its own wording in `content.json`, unchanged.

| Field | Today | My draft |
| --- | --- | --- |
| `page.uploadIntro` | Choose your lease as a PDF. The tool pulls out the parts that matter most. It works with one common Boston lease: look for "Standard Form Commercial Lease" at the top of page 1. | Choose your lease as a PDF. The tool sorts its sections by what they could cost you. It works best with the Boston "Standard Form Commercial Lease", and it reads most other commercial leases too. |
| `page.sampleNote` (new: shown in the notes at the top of each version, only for the sample) | (none) | This is a sample: a real lease a company filed publicly with the U.S. Securities and Exchange Commission. |
| `page.readingSample` (new: while the sample loads) | Reading your lease. This can take a minute. | Opening the sample lease. |
| `page.sampleError` (new: if the sample fails to load) | The tool couldn't read this file. If it's a scan or a photo, ask your landlord or broker for the original PDF. | The sample lease didn't open. Check your internet connection and try again. |

### Advice for "Government taking" (new workbook rows)

**Version** `taking-landlord-may-terminate` (Worst, tier 1 from its clause type)
- Cue phrases: Landlord may ... terminate this Lease; either party may terminate
- Plain-language sentence: If the government takes part of the property, the landlord can end your lease.

**Ask** for that version
- Short ask: A right to end the lease yourself if the space no longer works, and your own claim for moving costs
- Short why: A taking can end your lease without any say from you.

## Plain-language line for every clause type (drafted 12/1)

**Approved by Zachary in chat on 12/1**, all 44 as drafted.

Shown on a section when no specific version matches it, so every section the tool sorts gets plain language, in any uploaded lease. Each line says what that kind of section covers. It doesn't claim what a particular lease says. Goes in a new workbook column, "Plain-language summary", on the Clause types sheet.

| Clause type | My draft |
| --- | --- |
| Base rent and increases | Says how much rent you pay, when it's due, and when it goes up. |
| Real estate taxes | Says whether you pay part of the property's real estate taxes, and how your share is worked out. |
| Operating costs (CAM) | Says whether you pay part of the cost of running the building, such as cleaning, repairs, and snow removal. |
| Late fees and interest | Says what extra you owe if a payment is late, such as a fee or interest. |
| Security deposit | Says how much money you leave with the landlord as security, and when you get it back. |
| Length of lease and renewal | Says when the lease starts and ends, and whether you can stay longer. |
| What you can use the space for | Says what kind of business you're allowed to run in the space. |
| Exclusive right to sell | Says whether the landlord can rent nearby space to a business that competes with yours. |
| Condition at move-in | Says what shape the space is in when you move in, and who pays to get it ready. |
| Repairs and maintenance | Says who fixes and pays for what: inside the space, the building systems, the roof, and the walls. |
| Changes to the space | Says whether you need the landlord's OK to change the space, and who owns the changes. |
| Selling the business or subletting | Says whether you can pass the lease to a buyer of your business, or rent part of the space to someone else. |
| Insurance you must carry | Says what insurance you must buy, and how much coverage you need. |
| Covering the landlord's losses | Says when you must pay the landlord's losses or legal costs if someone makes a claim. |
| What counts as breaking the lease | Says what counts as breaking the lease, and how much time you get to fix it. |
| What you owe after a default | Says what you can owe the landlord after you break the lease, sometimes for the rest of the term. |
| Personal guaranty | Says whether you're personally responsible if the business can't pay. |
| Landlord can move you | Says whether the landlord can move your business to a different space. |
| Landlord can end the lease early | Says whether the landlord can end the lease early, for example to sell or rebuild. |
| Landlord entering your space | Says when the landlord can come into your space, and how much notice you get. |
| Signs | Says what signs you can put up, and who has to approve them. |
| Fire or other damage | Says what happens if a fire or other damage makes the space hard to use: repairs, rent, and whether the lease can end. |
| Staying after the lease ends | Says what you owe if you stay after the lease ends, often more than your usual rent. |
| Move-out duties | Says what shape you must leave the space in when you move out, and what you must remove. |
| Lender paperwork | Says how your lease ranks against the landlord's mortgage, and what forms you must sign for a lender or buyer. |
| How notices must be sent | Says how official notices must be sent, and where. |
| Legal fees | Says who pays the lawyers' fees if there's a dispute. |
| Giving up a jury trial | Says whether you give up a jury trial, or must settle disputes another way. |
| Your right to end early | Says whether you can end the lease early, and what it costs. |
| Utilities and service outages | Says who pays for electricity, water, heat, and other services, and what happens if they stop. |
| Right to more space or to buy | Says whether you get the first chance at more space, or at buying the property. |
| Riders and changes to the lease | Adds to or changes terms in the main lease. |
| Limits on what the landlord owes you | Limits what you can collect from the landlord if something goes wrong. |
| Delays no one can control | Says who is excused from the lease's deadlines when something outside anyone's control happens, like a storm. |
| The real estate broker | Says which real estate brokers were involved, and who pays them. |
| Following laws and local rules | Says who must follow building codes and other laws, and who pays to meet them. |
| Uses that raise the building's insurance | Says you can't run your business in a way that raises the building's insurance, or that you pay the increase. |
| Increases tied to inflation | Says how your rent goes up with inflation, measured by a price index. |
| The space you're renting | Describes the space you're renting: where it is, how big it is, and your share of the building. |
| Parking | Says where you, your staff, and your customers can park, and whether it costs extra. |
| Hazardous materials | Says what you can't bring into the space, such as chemicals, and who pays to clean up. |
| Building rules | Points to the building's rules, which you must follow and which the landlord can usually change. |
| Other standard terms | Standard terms about how the lease is read, signed, and enforced. |
| Government taking | Says what happens if the government takes the property for public use, and whether the lease ends. |

## Lines about this lease (drafted 12/1, evening)

**Approved by Zachary in chat on 12/1**, all as drafted.

Zachary chose: reword the plain-language lines so they read as being about the section on screen, and pull in the lease's own numbers.

### The 44 plain-language lines, reworded

Same meaning as the approved lines, now full sentences about the section on screen.

| Clause type | Reworded line |
| --- | --- |
| Base rent and increases | This section says how much rent you pay, when it's due, and when it goes up. |
| Real estate taxes | This section says whether you pay part of the property's real estate taxes, and how your share is worked out. |
| Operating costs (CAM) | This section says whether you pay part of the cost of running the building, such as cleaning, repairs, and snow removal. |
| Late fees and interest | This section says what extra you owe if a payment is late, such as a fee or interest. |
| Security deposit | This section says how much money you leave with the landlord as security, and when you get it back. |
| Length of lease and renewal | This section says when the lease starts and ends, and whether you can stay longer. |
| What you can use the space for | This section says what kind of business you're allowed to run in the space. |
| Exclusive right to sell | This section says whether the landlord can rent nearby space to a business that competes with yours. |
| Condition at move-in | This section says what shape the space is in when you move in, and who pays to get it ready. |
| Repairs and maintenance | This section says who fixes and pays for what: inside the space, the building systems, the roof, and the walls. |
| Changes to the space | This section says whether you need the landlord's OK to change the space, and who owns the changes. |
| Selling the business or subletting | This section says whether you can pass the lease to a buyer of your business, or rent part of the space to someone else. |
| Insurance you must carry | This section says what insurance you must buy, and how much coverage you need. |
| Covering the landlord's losses | This section says when you must pay the landlord's losses or legal costs if someone makes a claim. |
| What counts as breaking the lease | This section says what counts as breaking the lease, and how much time you get to fix it. |
| What you owe after a default | This section says what you can owe the landlord after you break the lease, sometimes for the rest of the term. |
| Personal guaranty | This section says whether you're personally responsible if the business can't pay. |
| Landlord can move you | This section says whether the landlord can move your business to a different space. |
| Landlord can end the lease early | This section says whether the landlord can end the lease early, for example to sell or rebuild. |
| Landlord entering your space | This section says when the landlord can come into your space, and how much notice you get. |
| Signs | This section says what signs you can put up, and who has to approve them. |
| Fire or other damage | This section says what happens if a fire or other damage makes the space hard to use: repairs, rent, and whether the lease can end. |
| Staying after the lease ends | This section says what you owe if you stay after the lease ends, often more than your usual rent. |
| Move-out duties | This section says what shape you must leave the space in when you move out, and what you must remove. |
| Lender paperwork | This section says how your lease ranks against the landlord's mortgage, and what forms you must sign for a lender or buyer. |
| How notices must be sent | This section says how official notices must be sent, and where. |
| Legal fees | This section says who pays the lawyers' fees if there's a dispute. |
| Giving up a jury trial | This section says whether you give up a jury trial, or must settle disputes another way. |
| Your right to end early | This section says whether you can end the lease early, and what it costs. |
| Utilities and service outages | This section says who pays for electricity, water, heat, and other services, and what happens if they stop. |
| Right to more space or to buy | This section says whether you get the first chance at more space, or at buying the property. |
| Riders and changes to the lease | This section adds to or changes terms in the main lease. |
| Limits on what the landlord owes you | This section limits what you can collect from the landlord if something goes wrong. |
| Delays no one can control | This section says who is excused from the lease's deadlines when something outside anyone's control happens, like a storm. |
| The real estate broker | This section says which real estate brokers were involved, and who pays them. |
| Following laws and local rules | This section says who must follow building codes and other laws, and who pays to meet them. |
| Uses that raise the building's insurance | This section says you can't run your business in a way that raises the building's insurance, or that you pay the increase. |
| Increases tied to inflation | This section says how your rent goes up with inflation, measured by a price index. |
| The space you're renting | This section describes the space you're renting: where it is, how big it is, and your share of the building. |
| Parking | This section says where you, your staff, and your customers can park, and whether it costs extra. |
| Hazardous materials | This section says what you can't bring into the space, such as chemicals, and who pays to clean up. |
| Building rules | This section points to the building's rules, which you must follow and which the landlord can usually change. |
| Other standard terms | This section holds standard terms about how the lease is read, signed, and enforced. |
| Government taking | This section says what happens if the government takes the property for public use, and whether the lease ends. |

### Fact lines: this lease's own numbers

A fact line shows only when the tool finds the number. Its cue phrases find the number in the section. A cue that starts with words, like "Security Deposit …", can also find it anywhere in the lease, such as the Basic Lease Information block at the top. Then it shows on the first section of that kind. Blanks: {amount} needs a dollar figure, {percent} needs a percentage, and the others take any number.

| Clause type | Fact line | Cue phrases |
| --- | --- | --- |
| Security deposit | In this lease, the security deposit is {amount}. | Security Deposit ... {amount} |
| Operating costs (CAM) | In this lease, your share of the building's costs is {percent}. | Proportionate Share ... {percent}; Pro Rata Share ... {percent}; Tenant's Share ... {percent} |
| The space you're renting | In this lease, the space is about {area} square feet. | approximately {area} rentable square feet; approximately {area} square feet; containing {area} rentable square feet; containing {area} square feet |
| Late fees and interest | In this lease, a late payment can cost an extra {fee}. | late charge equal to {fee}; late charge of {fee} |
| Insurance you must carry | In this lease, your liability insurance must cover at least {amount} for each incident. | per occurrence limit of at least {amount}; limits of not less than {amount} per occurrence; not less than {amount} per occurrence |
| Staying after the lease ends | In this lease, if you stay after it ends, your rent becomes {percent} of what you paid before. | {percent} of the monthly installment of Base Rent; {percent} of the monthly Base Rent; {percent} of the Base Rent; {percent} of the Rent |

## Section-by-section translations (drafted 12/1, night)

**Approved by Zachary in chat on 12/1**, all 98. Heading-only sections get a short pointer to their subsections (his choice).

Zachary chose real translations for the two leases in the demo: the Boston form and the sample. Each translation says what that section's own words mean. The page shows them only when it recognizes the lease. Every draft was checked against its section's text. Stored in `translations.json`.

### Boston form (31 pieces, a blank form)

| Section | Translation |
| --- | --- |
| start | The lease's title, with a spot for the office that prepared it. |
| 1 | The landlord named on the form rents the space to you. "Landlord" also covers anyone who later steps into the landlord's place, such as heirs or a buyer. |
| 2 | You, and anyone who later takes over your side of the lease, rent the space described in the blank on the form. You may also share the hallways, stairs, elevators, and nearest restrooms with others who have the right to use them. |
| 3 | The lease lasts for the length of time written in, starting and ending on the dates filled in on the form. |
| 4 | You pay the yearly rent written in, in monthly payments of the amount filled in, paid in advance. Rent for a partial month is reduced to match. You must pay rent in full, without subtracting anything you think the landlord owes you. |
| 5 | When you sign, you pay the landlord the deposit amount written in. The landlord holds it to make sure you keep the lease's terms, and returns it at the end, without interest, if you have kept them. |
| 6A | If the building's property taxes rise above the taxes for the base year filled in, you pay the landlord the percent written in of that rise, as extra rent, when the landlord tells you in writing. This applies each year from the starting year written in. If the landlord wins a tax cut, you get your share back, minus reasonable costs of getting it. |
| 6B | You pay the landlord the percent written in of any rise in the property's operating costs over the base year filled in, as extra rent, when the landlord tells you in writing. Operating costs cover almost everything the landlord spends running the property, such as insurance, cleaning, snow removal, staff, utilities, and repairs, plus some big improvements spread out over time with interest. A partial year is prorated. |
| 6C | Starting one year after the lease begins, your rent rises with inflation, measured by a federal price index. The new rent is the base rent times the index for the month written in, divided by the index for the starting month filled in. This can never lower your rent. If the index ends, the landlord may pick a replacement. |
| 7 | You pay the bills for electricity and other utilities metered separately to your space, and for fuel in a tank that serves only your space. The landlord provides the other utilities, water, reasonable heat and air conditioning in business hours, elevators, hallway lights, and customary cleaning, but these can stop for repairs, accidents, strikes, supply trouble, or anything beyond the landlord's control. Any extra utilities or equipment you need, you install and maintain yourself, with the landlord's written consent. |
| 8 | You may use the space only for the purpose written in on the form. |
| 9 | You may not use the space for anything illegal, improper, noisy, or offensive. You may not bring or keep hazardous, toxic, flammable, or explosive materials anywhere on the landlord's property. You are responsible for meeting the Americans with Disabilities Act's rules for your space's layout and any work you do there. |
| 10 | You may not use the space in a way that could void the property's insurance or break fire insurance rating rules. If your use raises insurance costs, you must repay the extra premiums to the landlord, and to the other tenants, when asked. |
| 11A | You must keep the space in good condition, except for damage from fire or other disasters, and replace broken glass when needed. By signing, you agree the space and its glass are in good order now. You may not overload or damage the space, and you need the landlord's written consent before putting up any sign. |
| 11B | The landlord must keep the building's structure in the condition it is in when the lease starts, or as improved later. This doesn't cover normal wear and tear, damage from fire or other disasters, or repairs needed because of you or people you are legally responsible for. |
| 12 | You may not make structural changes. You may make non-structural changes with the landlord's written consent, which the landlord may not unreasonably refuse or delay. You pay for all changes, they must be at least as good as the current construction, and they belong to the landlord when you leave. If a contractor files a lien for your work, you must clear it right away, at no cost to the landlord. |
| 13 | You may not transfer the lease or sublet any part of the space without the landlord's written consent first. Even with consent, you still owe all the rent and must keep every promise in the lease. |
| 14 | Your lease ranks below any mortgage on the property, now or in the future. When asked, you must promptly sign papers showing this. |
| 15 | The landlord or its agents may enter at reasonable times to look at the space, make repairs or changes, show it to others, and take down signs that weren't approved. In the last three months of the lease, the landlord may put up a sign offering the space for rent or sale, and you may not interfere with it. |
| 16 | You must pay for the landlord's losses from anything that happens in your space, unless the landlord's own carelessness or misconduct caused it. You must also pay for losses anywhere caused by your own fault or carelessness. The form leaves a blank for who must clear snow and ice from the sidewalks next to the space. |
| 17 | You must carry public liability insurance and property damage insurance, in the amounts filled in on the form, covering both you and the landlord, from insurers licensed in Massachusetts. Give the landlord proof of insurance before the lease starts, and again 30 days before each policy runs out. The policies must require at least ten days' written notice before they can be cancelled. |
| 18 | If fire, another disaster, or a government taking badly damages a large part of the space or property, the landlord may end the lease. If the space becomes mostly unusable, your rent is fairly reduced, and you may end the lease if the landlord doesn't promise in writing within 30 days to restore it, or doesn't restore it within 90 days. Payment for a government taking goes to the landlord, except for your fixtures, property, and equipment. |
| 19 | If you don't pay within ten days of written notice, don't fix another broken term within 30 days of written notice, or go bankrupt or insolvent, the landlord may take back the space, end the lease, and remove your things. You then owe the rent the landlord loses for the rest of the term. The landlord may also fix a breach and charge you the cost, including reasonable lawyer's fees, plus interest at the rate written in, as extra rent. |
| 20 | The landlord can give you notice by leaving it at your space or mailing it there by registered or certified mail. You must send notices to the landlord by registered or certified mail, return receipt requested, to the address the landlord gives you in writing. Rent goes to the address filled in on the form. |
| 21 | When the lease ends, you must remove all your belongings, including your signs, and return the space, keys, and any changes you made in good condition, except for fire or disaster damage. If you leave anything behind, the landlord may store it at your cost, keep it, sell it without notice and put the money toward what you owe, or destroy it, without being responsible for its loss. |
| 22 | The broker named on the form confirms being licensed in Massachusetts. The landlord pays the broker the fee written in, or the fee in the broker's attached schedule, when the lease begins. You confirm you dealt with no other broker, and if another broker claims a fee, you must pay for the landlord's losses, including reasonable lawyer's fees. |
| 23 | Unless the lease says otherwise, you take the space as it is on the day the lease begins. The landlord doesn't have to do any work to get it ready for you. |
| 24 | If something reasonably beyond the landlord's control stops or delays repairs or other duties, the landlord isn't responsible to you for it. You get no rent reduction for it, except as the fire and taking section allows, and you can't claim it effectively forced you out of the space. |
| 25 | If rent or any other payment is unpaid for ten days, you owe a late charge of 1.5% of the amount due for each month, or part of a month, that it stays unpaid. |
| 26 | An owner of the property is responsible only for the landlord's broken duties during the time it owned the property. You can collect for those only from the landlord's interest in this property, not its other assets, and none of its partners, officers, employees, or similar people are personally responsible. |
| 27 | A blank space for any extra terms the two sides agree to, followed by the date and the signature lines for the parties and the broker. |

### Sample lease (67 pieces)

| Section | Translation |
| --- | --- |
| start | Schnitzer Properties, LLC (the landlord) rents Healthy Extracts Inc. (you) Suite 125, 7375 Commercial Way, Henderson, Nevada: about 3,632 square feet, for office, warehouse and distribution of health products only. The lease runs from February 4, 2022 to January 31, 2025. Base rent is $3,891.00 for February 4–28, 2022, then $4,358.00 a month, $4,576.00 from February 2023 and $4,805.00 from February 2024. You also pay 1.947% of project costs (estimated $1,017.00 a month) and a $17,466.00 security deposit. |
| 1 | The landlord can change the project, its common areas and parking whenever it decides. The landlord promises nothing about whether the space suits your business, owes you nothing if you can't operate there, and you pay for any changes needed to meet codes for your use. You must send the landlord copies of your licenses and permits within 15 days of getting or renewing them. |
| 2 | The lease starts on the scheduled date, or, if the landlord hands over the space late, on handover or when you start using it, whichever is first. You accept the space as-is, except improvements the landlord builds. A late start doesn't cancel the lease or make the landlord owe you anything, but you pay no rent before the start unless you caused the delay. With written approval, you may move in early just to install furniture and fixtures, under all lease terms, including rent. |
| 3 | You pay base rent every month, in advance, on the first of the month, without being asked and without deductions; the first full month's rent is due when you sign. If the lease starts mid-month, rent for that partial month is prorated and due on the first of the next month. Everything else you owe the landlord, including your share of operating costs, also counts as rent, payable in US dollars wherever the landlord tells you. |
| 4 | This heading has no text of its own. The rules on operating costs follow in 4.1 to 4.5. |
| 4.1 | On top of base rent, you pay 1.947% of the project's operating costs: almost every cost of owning, managing, repairing, replacing and running the building and project, except costs the lease puts on the landlord alone or that are yours directly. The landlord can change your share if buildings are added or removed or the layout changes, and its figure stands unless it is plainly wrong. |
| 4.1.1 | Your share of operating costs includes the property's taxes, assessments and similar government fees, and any increases, such as a reassessment after the property is sold. It does not include owners' income, inheritance or estate taxes. If the law bars you from repaying the landlord for these taxes, your rent goes up so the landlord nets the same amount. |
| 4.1.2 | Your share of operating costs also includes the landlord's insurance costs: premiums, deductibles and other costs, including the insurance described in 11.1. |
| 4.1.3 | Your share of operating costs also covers repairs, replacements and upkeep of the building and common areas, including the roof, heating and air conditioning, and parking; certain improvements, spread over years with interest; services, utilities, legal and audit costs; and a management fee of 5% of the landlord's gross income from the project. If the project isn't full, the landlord can adjust costs that vary with occupancy so you pay a fair portion. Security is your job, not the landlord's. |
| 4.2 | In the last month of each year, or soon after, the landlord tells you in writing its estimate of next year's operating costs, and you pay your share monthly with base rent, in advance. If the landlord expects costs to be more than 5% off its estimate, it can revise the estimate in writing, and your monthly payments change for the rest of the year. |
| 4.3 | Within 120 days after each year ends, or as soon as practical, the landlord sends a statement of the actual operating costs. If you underpaid, you pay the difference within 20 days; if you overpaid, the landlord pays you back within 30 days, but only if you are not in default. A late statement does not excuse you from paying your share. |
| 4.4 | This is a net lease: base rent reaches the landlord free of costs, and you repay your share of the costs of owning, managing, repairing and running the building and project, unless the lease says otherwise. |
| 4.5 | To dispute a year-end statement, you must ask within 20 days of getting it and first pay the full disputed amount; then a certified accountant you choose, approved by the landlord, can audit the books. If you don't ask within 20 days, the statement is final. The landlord pays for the audit only if it shows you were overcharged by more than 10%; otherwise you pay. You must keep what the audit shows secret unless the landlord agrees. |
| 5 | This heading has no text of its own. The rules on late payments and bounced payments follow in 5.1 and 5.2. |
| 5.1 | If you pay anything late, you owe a late charge of $100.00 or 10% of the late amount, whichever is more, plus interest at 15% a year. You must pay these within 5 calendar days of the landlord's bill, and the landlord keeps all its other rights. |
| 5.2 | If your check or other payment bounces, you owe $100 on top of any late charge, and the landlord can require all future rent by direct deposit, cashier's check or certified funds. Your payments go first to late charges and attorney's fees, then interest, then rent and operating costs. Accepting these charges doesn't mean the landlord gives up its rights. |
| 6 | When you sign, you pay a $17,466.00 security deposit. If you break any lease term, the landlord can use some or all of it, and you must refill it within 10 days of being asked; if you break a building rule or let your insurance lapse, it can also keep $150.00 on top of its actual losses. The landlord returns what's left within a reasonable time after the lease ends, if you've met all your obligations, without interest. |
| 7 | This heading has no text of its own. Who repairs what follows in 7.1 (the landlord) and 7.2 (you). |
| 7.1 | The landlord keeps the roof structure, foundations, exterior walls, common areas and shared equipment like fire sprinklers in good repair, at your cost through operating costs; heating and air conditioning upkeep is also at your cost, or the landlord can make you buy an approved service contract. Report needed repairs in writing right away; you pay for damage you or your people cause. Repairs don't reduce your rent. You accept the space as-is, and security is your responsibility. |
| 7.2 | You arrange and pay for your own utilities and services, such as power, gas, phone, data and cleaning; if shared, you pay a fair share set by the landlord. At your own cost, you must keep the space clean, secure and in good repair, including windows, doors, walls, floors, dock equipment, plumbing and electrical, making the repairs the landlord decides are needed. You also pay taxes on your equipment and changes, and for damage you or your people cause. |
| 8 | This heading has no text of its own. The rules on changes to the space and contractors' claims follow in 8.1 and 8.2. |
| 8.1 | You can't make changes to the space, even attaching fixtures or equipment, without the landlord's written OK, which it can't unreasonably refuse for changes that meet the law and fit the building. You pay its review costs and give 10 business days' written notice before work starts; the landlord may do the work itself, paid upfront, plus overhead and profit. At the end, your changes become the landlord's, or it can make you remove them and restore the space at your cost. |
| 8.2 | You must not let a contractor or supplier file a claim (a lien) against the space or project for work done for you or your people. If one is filed, you must immediately get it removed or bonded around. |
| 9 | This heading has no text of its own. The rules on how you use the space and hazardous materials follow in 9.1 and 9.2. |
| 9.1 | You must use the space continuously, and only for office, warehouse and distribution of health products. You must not cause a nuisance or disturb other tenants. At your own cost, you must follow all current and future laws, recorded restrictions and landlord rules about using the space and common areas. |
| 9.2 | You can't make, bring in, use, store or dispose of hazardous materials anywhere in the project without the landlord's written OK. That includes flammable items, paints, pesticides, petroleum products and anything later found to be harmful. You may use normal legal amounts of materials usual for commercial office space, as long as it creates no risk of contamination or damage. |
| 10 | This heading has no text of its own. The rules on transferring the lease or subletting follow in 10.1 and 10.2. |
| 10.1 | Without the landlord's written OK, you can't assign the lease, sublet, let others use the space, merge, or (unless your stock is publicly traded) have control, 25% or more of ownership within 12 months, or nearly all your assets change hands. Ask at least 20 business days ahead with full details, and pay a $500 review fee plus the landlord's attorneys' fees and costs. A transfer without consent is void and a default; with consent, you still stay responsible. |
| 10.2 | Within 10 business days of your request to assign or sublet, the landlord can instead cancel the lease for that part of the space and rent it to anyone, owing you nothing; it can then also collect a share of unpaid leasing commissions, improvement costs and rent breaks tied to this lease. If it approves a sublease, any rent the subtenant pays above base rent goes to the landlord right away. |
| 11 | This heading has no text of its own. The rules on insurance, waived claims and covering the landlord's losses follow in 11.1 to 11.3. |
| 11.1 | You must carry the insurance listed in Exhibit B throughout the lease. If you don't, the landlord can charge $150.00 or its actual costs, whichever is higher, plus $150.00 each time it sends a notice you don't answer with proof within 30 days, and it can take these from your deposit. The landlord doesn't promise the required coverage is enough to protect you, and you must not do anything that raises the landlord's insurance rates. |
| 11.2 | Neither you nor the landlord can be held liable to the other, or to the other's insurer, for loss of or damage to property that the insurance required by this lease would cover, even if it was caused by carelessness. |
| 11.3 | You must pay for and defend the landlord and its people against all claims, losses and costs, including attorneys' fees, from use of the space by you or your people, your carelessness, or your breaking the lease, unless caused by the landlord's gross negligence or willful misconduct. You also give up claims against the landlord for injury, damage or business loss from your use of the space, acts of God, third parties, or things beyond its reasonable control. This survives the lease. |
| 12 | This heading has no text of its own. The rules on the landlord's lenders follow in 12.1 and 12.2. |
| 12.1 | Your lease ranks below the landlord's current and future mortgages and master leases on the project, unless the lender requires otherwise in writing. Within 15 days of the landlord's request, you must sign and return documents confirming this. |
| 12.2 | If the property is foreclosed or a master lease ends, you must accept the buyer or master landlord as your new landlord if asked, with no deductions from rent. A lender that becomes your landlord isn't responsible for the old landlord's past acts or failures. |
| 13 | You and your staff must follow the building rules in Exhibit E and the sign rules in Exhibits C and C-1, including later changes the landlord adopts. For each violation, the landlord can charge its actual cost to fix it plus $150.00, and can take this from your deposit. If you don't fix it within 10 days of written notice, or repeat the same violation within 12 months, the $150.00 can be charged for every day it continues. |
| 14 | If the government takes the whole project or space, the lease ends that day. If it takes a major part and leaves the space unusable for more than 180 days, you can end the lease by written notice within 30 days; after a partial taking, the landlord can also end it within 30 days. Otherwise, base rent drops in proportion to the unusable space. The landlord gets the whole award; you may claim separately only if that won't reduce it. |
| 15 | This heading has no text of its own. The rules on fire and other damage follow in 15.1 and 15.2. |
| 15.1 | If fire or another disaster damages the space or the project, the landlord must tell you, within 90 days of finding the damage, how long repairs will take. The landlord can end the lease if your space or a major part of the project is damaged and: repairs would take over 200 days, its lender takes the insurance money, insurance won't cover the full cost, or your rent break would exceed 33% of the remaining term. |
| 15.2 | Unless it ends the lease, the landlord must start repairing the space within a reasonable time, but it doesn't have to repair or replace your own changes, furniture, equipment or fixtures. The landlord isn't responsible for harm to your business from the damage, whatever caused it. Your base rent goes down only if the damage keeps you from using the space for your business and you don't use it, and only to that extent. |
| 16 | You and your people may use the project's shared parking for your vehicles, but no spaces are yours alone. You can't pass this right to anyone else without the landlord's approval, and you must follow any parking rules the landlord sets, now or later. |
| 17 | You break the lease if you: miss any payment on its due date; leave the space empty, even while paying; don't keep the required insurance or give proof of it; don't sign a requested lender document within 5 days of written notice; or don't fix any other broken term within 30 days of written notice. Bankruptcy or insolvency (yours or a guarantor's), or a guarantor defaulting or backing out, also counts. These notices replace any notice the law would require. |
| 18 | If you break the lease, the landlord can, with no notice, end it and charge you its losses, including broker and advertising costs and remodeling and deals for a new tenant, or keep the lease going and collect rent as it comes due. After 2 late payments in 12 months, it can require cashier's checks or electronic transfer and a deposit of twice the month's rent. It can also fix your default itself and bill you, with lawyers' fees and interest. |
| 19 | When the lease ends, you must return the keys and leave the space as you found it when you moved in, apart from normal wear and tear. You must remove any changes the landlord asks for, even approved ones, plus all your furniture, equipment, wiring, cabling and trash, and repair any damage, including filling holes and repainting. Anything you leave behind, the landlord can keep, sell or throw away without telling you. |
| 20 | If you stay after the lease ends, you become a month-to-month tenant on the same terms, but your base rent rises to 150% of your last monthly base rent. |
| 21 | This heading has no text of its own. The rules on moving you or tearing down the building follow in 21.1 and 21.2. |
| 21.1 | With at least 60 days' written notice, the landlord can move you to space it picks, in the project or a nearby building it or an affiliate owns. The new space may be up to 500 square feet larger than your about 3,632 square feet, or up to 15% larger or smaller. The landlord pays reasonable moving costs, comparable improvements and reprinted stationery; you must sign a new lease or amendment, with rent adjusted to the new size. |
| 21.2 | The landlord can end the lease if it decides to tear down 75% or more of your building. It must give you at least 180 days' notice and pay you what you spent on your fixtures (not removable trade fixtures) and improvements, minus depreciation over the lease term. Once it pays that, plus any prepaid rent and your deposit, it owes you nothing more. |
| 22 | The landlord can sell the property or its rights under the lease at any time, and is then free of its duties to you. If the landlord breaks the lease, you can collect only from its interest in the project, never from the landlord personally, and never for lost profits or harm to your business. A lender that takes over as landlord isn't responsible for what the old landlord did. |
| 23 | Whenever the landlord asks, you must sign and return, within 10 days and at no charge, a statement of facts about your lease of the kind lenders and buyers use. |
| 24 | Notices count only if written and sent by certified mail, a national courier, first-class mail, hand delivery, or email with a mailed copy, to the address in the Basic Lease Information (or to you at the space). Certified mail and courier count on the recorded delivery date; first-class mail 3 business days after mailing; email 3 business days after its mailed copy is sent; hand delivery on delivery, or when refused. |
| 25 | If the landlord accepts rent after you've broken the lease, or lets one breach go, it keeps its rights about that breach and any future one. If you pay only part of the rent, the landlord can take it and still collect the rest, even if your check or note says it's payment in full. |
| 26 | The landlord can inspect, repair or improve your space, including structural work. It can enter at reasonable hours (any time in an emergency) to do repairs, act under the lease, or show the space to buyers or lenders, and to possible new tenants in the last 6 months of the lease. |
| 27 | Changes to the lease count only in writing signed by you and the landlord, and the landlord waives a term only in a signed writing. This written lease replaces anything said or written before. The law where the project is located applies, whoever loses a lawsuit over the lease pays the winner's costs and lawyers' fees, and deadlines are strict. You give up your right to a jury trial and may not record the lease publicly. |
| 28 | You and the landlord each promise you used no real estate broker except any named in Exhibit F. If a broker one side dealt with claims a fee from the other, the side that dealt with that broker covers the other's costs. |
| 29 | You and your staff, agents and brokers must keep the lease terms and negotiations secret unless the landlord agrees in writing. You may share them with your accountants, lawyers and lenders if you tell them to keep them secret. If another party demands the same terms because you got them, that counts as your breach and a default under the lease. Any extra terms are in Exhibit F. |
| 31 | The lease can be signed in separate copies, and signatures sent by fax or email count as originals. Giving you the lease to review isn't an offer; it binds no one until both sides sign and deliver it. It ends with signature lines for Schnitzer Properties, LLC (landlord) and Healthy Extracts Inc. (tenant). |
| Exhibit A | A map showing your space, Suite 125. |
| Exhibit A-1 | A map of the whole project your space is part of. |
| Exhibit B | At your own cost, until the lease ends, you must carry: property insurance for the full replacement value of your belongings and improvements; liability insurance of at least $1,000,000 per occurrence and $2,000,000 total; workers' comp and $1,000,000 employer's liability; and $1,000,000 auto liability, all naming the landlord as an additional insured. Deductibles can't exceed $10,000, and the landlord can require more later. If you don't send proof on time, the landlord can buy it and bill you with interest. |
| Exhibit C | Signs are your responsibility and cost: you must use a licensed sign company the landlord approves, get written approval of a scaled drawing first, and get permits. You may show only your name, type of business, logo and hours at your main entrance, where the landlord says. You must maintain your sign (or the landlord will, at your cost, after 10 days' notice) and remove it when the lease ends. No flashing signs or signs on parked vehicles. |
| Exhibit C-1 | Detailed size and style rules for signs, which the landlord must approve before work starts. Without retail sales, you get one storefront sign with your company name in 11-inch capital foam letters, 1 inch thick, matching the building's trim color, with any logo no more than 50% of the sign. With retail sales, letter heights and sign sizes (36 to 75 square feet) depend on your suites and freeway frontage. Front door lettering must be white vinyl Helvetica. |
| Exhibit D | You get the space as-is, except that the landlord will have it professionally cleaned; any improvements it makes use its standard materials and are paid for by the landlord. Anything extra needs the landlord's written consent and is at your cost. You must name someone who can make binding decisions during construction, and you pay for delays and costs caused by your changes or by special materials that take long to arrive. |
| Exhibit E | Building rules you, your staff and visitors must follow. Among them: no smoking or vaping in or around the space; no outdoor storage, A-frame signs, auctions or sidewalk sales; no animals except service animals; no stored or RV vehicles, and disabled or improperly parked ones are towed within 24 hours at your cost. You must handle your own pest control and trash, keep fats, oils and grease out of drains, and report defects promptly or pay for the damage. |
| Exhibit F | Paragraph 32 names the only brokers: Jarrad Katz and Galit Kimerling-Moreau of MDL Group, who represented the landlord, and whom the landlord pays under a separate agreement. If any other broker one side dealt with claims a fee, that side covers the other's costs. |
| Exhibit H | A filled-in questionnaire about hazardous materials, in which you describe your use (office, warehouse and distribution of health products) and answer No to using hazardous materials, certified as true by your signer. |

## "What stands out" box (12/1, night)

**Approved by Zachary in chat on 12/1:** `labels.standsOutTitle` "What stands out in this lease", `labels.riskyTerms` "Risky terms", `labels.keyNumbers` "Key numbers" (in `content-round-two.json`).
