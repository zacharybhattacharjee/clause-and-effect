# Engine results

Each run is recorded here, so later changes can be compared with the first run. Numbers only, never lease text.

Dataset: Leivaditi, Rossi & Kanoulas (2020), DOI 10.21942/uva.19732993.v1, CC BY-NC 4.0. The build and held-back leases are listed in `tools/dataset-split.json`.

## First run (11/3, before any tuning)

Settings: heading trigger = 2 points, body trigger = 1 point, sorted at 2 or more points, "unsure" when the second-best type has 2 or more points and at least 75% of the best score. Single-word triggers count only in headings, except the 12 words in decision 6 of `ENGINE-PLAN.md`.

### Splitting the research-dataset leases into sections

A section counts as found when the engine finds a section with the same number the dataset labels.

| Leases | Labeled sections | Found | Share found | Everything the engine reported | Of those, real sections or sub-parts |
| --- | --- | --- | --- | --- | --- |
| Build (13) | 336 | 274 | 82% | 805 | 667 (83%) |
| Held back (7) | 228 | 119 | 52% | 358 | 317 (89%) |

### The GBREB standard form (sorting, with draft rows)

- **Splitting:** all 27 sections and the lettered parts 6A, 6B, 6C, 11A and 11B, with their full headings. Only the page footers were dropped.
- **Sorting:** 33 pieces (the 32 sections and lettered parts, plus the title area before section 1). 16 sorted, 3 unsure, 14 not sorted. Every sorted section went to the type you'd expect.
- **Unsure (all from the trigger "escalation"):** 6 (rent adjustment, between rent-base and operating-costs), 6A (rent-base and taxes), 6B (rent-base and operating-costs).
- **Not sorted:**
  - No clause type in the workbook: 1 parties, 2 premises, 8 use, 9 compliance with laws, 22 brokerage, 24 force majeure, 26 liability of owner, 27 other provisions.
  - Triggers that don't match the form's wording: 4 rent, 11, 11A and 11B maintenance, 23 condition of premises.
- **Versions found:**
  - utilities-metered (7)
  - casualty-landlord-may-terminate (18), matched by the general cue "fire or other casualty"
  - default-notice-and-cure (19)

## After tuning the splitter (11/3)

Tuned on the 13 build leases only. I didn't open the held-back leases. Their score was measured once, after tuning.

What changed in the splitter:
- A number with no space before the heading counts, such as "1.Premises.".
- "ARTICLE 5" on its own line starts a section, and the next line is its heading if it looks like one.
- A short heading that fills the whole line may be in sentence case, such as "7 Repairs and alterations".
- A street address such as "64 Sidney Street" isn't a section.
- An exhibit's name repeated at the top of its own pages doesn't start a new section.

The sorting settings didn't change.

| Leases | Labeled sections | Found | Share found | Everything reported | Of those, real sections or sub-parts |
| --- | --- | --- | --- | --- | --- |
| Build (13) | 336 | 335 | 100% | 875 | 739 (84%) |
| Held back (7) | 228 | 150 | 66% | 387 | 348 (90%) |
| GBREB form | 32 | 32 | 100% | 32 | 32 |

The gap between 100% and 66% is the honest picture: the splitter works well on layouts like the ones it was tuned on, and less well on new ones.

## Engine fixes, and workbook fixes tested in memory (11/3)

Engine changes:
- LESSOR and LESSEE are read as Landlord and Tenant when matching.
- On the GBREB form, a lettered part's text that starts beside its parent's heading goes to the part, and headings with no text of their own are dropped. The form now splits into 31 pieces: 32 sections and parts, minus 6 and 11, plus the title area.

The workbook fixes listed in `DRAFT-WORDING.md` were applied to a temporary copy of the library, not to the workbook:

| | Engine fixes only | Engine and workbook fixes |
| --- | --- | --- |
| GBREB form (31 pieces) | 16 sorted, 2 unsure, 13 not sorted | 28 sorted, 0 unsure, 3 not sorted |
| 13 build leases | 451 sorted, 29 unsure | 487 sorted, 34 unsure |

The held-back leases weren't run for this. They'll be scored once the fixes are in the workbook.

## Two more sorting rules (11/3)

Added after looking at the build leases only:
- A trigger phrase inside a longer matched phrase, from any type, doesn't count again.
- When two types are close but only the leading one appears in the heading, it wins.

Also in the proposed fixes: "use of the premises" was removed and "Use" added (headings only), and `insurance-increase` was added for GBREB section 10.

| | Today's library | With the proposed fixes |
| --- | --- | --- |
| GBREB form (31 pieces) | 18 sorted, 0 unsure, 13 not sorted | 27 sorted, 0 unsure, 4 not sorted |
| 13 build leases | 459 sorted, 21 unsure | 511 sorted, 21 unsure |

The earlier "28 sorted, 0 unsure, 3 not sorted" for the form was a counting mistake. The right numbers were 27 sorted and 4 not sorted.

The Egleston lease is never run here. Zachary runs it on his own computer, on the check page.

## Workbook fixes applied to the workbook (11/3)

The fixes from `DRAFT-WORDING.md` and the five new clause types are now in `library/clause-library.xlsx`, as Draft rows. `library/proposed-fixes.json` was removed. The library has 37 clause types.

| | Sorted | Unsure | Not sorted |
| --- | --- | --- | --- |
| GBREB form (31 pieces) | 27 | 0 | 4 |
| 13 build leases | 511 | 21 | 663 |

These match the in-memory test above. Flags on the GBREB form: 13 (transfer-tenant-stays-liable), 14 (subordination-only) and 18 (casualty-landlord-may-terminate).

## Zachary's tiers entered (11/3)

For round 2 only, Zachary set the tiers and had Claude enter them in the real Tier column and "Tier override". Statuses are unchanged (all Draft). The default clause and all six default versions are tier 1, per his correction. On the GBREB form:

| Group | Sections |
| --- | --- |
| Highest stakes | 6A, 6B, 10, 14, 16, 18, 19, 23 |
| Costs money | 4, 5, 6C, 7, 11A, 11B, 13, 17, 21, 24, 25, 26 |
| Rules and paperwork | 3, 8, 9, 12, 15, 20, 22 |
| Couldn't sort | title area, 1, 2, 27 |

Still blank: clause types assignment-subletting, relocation, subordination-estoppel and riders-amendments; versions relocation-landlord-pays, relocation-limited, relocation-move-when-ready and utilities-metered.

## Step 16a: plurals and whole attachments (11/30)

Two engine changes, checked against a saved copy of the engine from before them. Counts use draft rows, as above.

1. **Plural and singular forms.** A key word now also matches with each word in its plural or singular form: "estoppel certificate" finds "Estoppel Certificates", "Operating Expenses" finds "Operating Expense", "utilities" finds "utility". Only plain words of 3 or more letters change, so "as is" stays as is. Two of a clause type's key words that find the very same words, such as "operating cost" and "Operating Costs", count once. "-ing" forms aren't matched, because "sign" would find "signing" and "use" would find "using". Those go into the workbook as key words instead (16b).
2. **Exhibits and schedules stay whole.** Numbered items inside an exhibit or schedule, such as sign rules or building rules, are part of it, not new sections. A short title line just after "EXHIBIT C", such as "SIGN CRITERIA", becomes its heading. Riders, addenda and amendments still split into sections, because they hold real lease terms. An exhibit ends early when the lease starts again: "ARTICLE" on its own line, a heading already seen earlier in the lease (lease 933 puts an exhibit between its table of contents and its articles), or an amendment title such as "FIRST AMENDMENT TO LEASE".

| | Pieces | Sorted | Unsure | Not sorted |
| --- | --- | --- | --- | --- |
| GBREB form, before | 31 | 27 | 0 | 4 |
| GBREB form, after | 31 | 27 | 0 | 4 |
| 13 build leases, before | 1,195 | 510 | 21 | 664 |
| 13 build leases, after | 1,144 | 573 | 17 | 554 |
| Sample lease (Healthy Extracts), before | 108 | 59 | 2 | 47 |
| Sample lease, after | 67 | 46 | 2 | 19 |

- The GBREB form is unchanged, piece for piece.
- No piece that was sorted before became not sorted. One became unsure: lease 641's "Repairs and alterations", which really is about both.
- 51 fewer pieces: numbered steps inside exhibits (work letters, sign rules, insurance lists) are now part of their exhibit.
- Known misfits, for 16b: "Successors and Assigns" (lease 933) and the sample's "Landlord Transfers and Liability" now sort as subletting, because "assign" and "transfer" find their plurals.
- **Main page view of the sample (approved rows only):** 67 pieces, 40 sorted, 1 unsure, 26 not sorted, 3 with an ask. Before: 108 pieces, 45 sorted, 1 unsure, 62 not sorted, 2 with an ask.

The research leases' held-back 7 and the 14 other SEC build leases weren't run in 16a. The SEC leases run in 16b, once, with the workbook changes. The held-back leases run once, at the end.

## Step 16b: key words, new clause types, and the held-back score (11/30)

**Workbook changes (all drafts):** five new clause types (`premises`, `parking`, `hazardous-materials`, `building-rules`, `general-terms`) and a new "Proposed trigger phrases" column on the Clause types sheet. The page uses proposed phrases only with `?preview=1`. Both are listed in `DRAFT-WORDING.md`. The key words came from the headings left unsorted in the 13 research build leases, the 14 SEC build leases and the sample lease, and were tested in memory before going into the workbook.

**Engine changes:**
- **Two trigger markers.** "=Rent" counts only when the whole heading is "Rent", so "Additional Rent" doesn't count. "^Governing Law" counts only in headings, never in a section's text. Without "^", boilerplate phrases like "successors and assigns" in long sections made 10 more pieces unsure on the SEC leases.
- **Proposed trigger phrases** are added to a type's trigger phrases in preview only.
- **Two exhibit fixes, found by the held-back leases.** A table of contents may end headings with page numbers ("TERM 19"), so headings are compared without them (lease 578's body had been swallowed by an exhibit). And an exhibit stays whole only after the lease's first numbered section, so an exhibit list at the top of a table of contents doesn't swallow the lease (the DURECT SEC lease went from 121 pieces to 17 before this fix, and is back to 113 after). These are general splitting bugs, not key words tuned to those leases, but they were found by looking at held-back results, so the held-back score is no longer completely untouched.

**Results, with draft rows (`?preview=1`).** "Before" is the engine and library as they were this morning, before Step 16.

| | Pieces | Sorted | Unsure | Not sorted |
| --- | --- | --- | --- | --- |
| GBREB form, before | 31 | 27 | 0 | 4 |
| GBREB form, after | 31 | 30 | 0 | 1 |
| 13 research build leases, before | 1,195 | 510 (43%) | 21 | 664 (56%) |
| 13 research build leases, after | 1,144 | 783 (68%) | 22 | 339 (30%) |
| 7 research held-back leases, before | 531 | 214 (40%) | 5 | 312 (59%) |
| 7 research held-back leases, after | 523 | 330 (63%) | 9 | 184 (35%) |
| Sample lease (Healthy Extracts), before | 108 | 59 | 2 | 47 |
| Sample lease, after | 67 | 64 | 3 | 0 |

- No piece that was sorted before became not sorted, in any lease.
- The GBREB form's three newly sorted pieces: 1 PARTIES and 27 OTHER PROVISIONS (other standard terms), and 2 PREMISES (the space you're renting).
- New "unsure" pieces almost all have headings that name two topics, such as "Surrender; Holding Over" or "Rules and Regulations and Signage". The page shows both.

**SEC leases** (run in the app's built-in browser, on the SEC's site, with a copy of the engine's sorting rules). Both sides use today's engine, so this measures the workbook changes only.

| | Sorted | Unsure | Not sorted |
| --- | --- | --- | --- |
| 14 SEC build leases, library before | 626 | 36 | 722 |
| 14 SEC build leases, library after | 873 | 40 | 471 |
| 5 SEC held-back leases, library before | 204 | 12 | 261 |
| 5 SEC held-back leases, library after | 274 | 17 | 186 |

**Main page today (approved rows only):** no change from 16a until Zachary approves rows. The sample lease shows 41 sorted, 1 unsure, 25 not sorted.

## Step 16c: Zachary's approvals (11/30)

Approved in chat: the five new clause types (tiers 3, 3, 1, 3, 3), all proposed trigger phrases, and the signage, landlord-termination, holdover and damages types. Relocation stays a draft. Clause types live: 35 of 43 (was 26).

**Main page view (approved rows only):**

| | Pieces | Sorted | Unsure | Not sorted |
| --- | --- | --- | --- | --- |
| Sample lease, before Step 16 | 108 | 45 | 1 | 62 |
| Sample lease, now | 67 | 64 | 2 | 1 |
| 13 research build leases, before Step 16 | 1,195 | 481 | 16 | 698 |
| 13 research build leases, now | 1,144 | 758 | 16 | 370 |
| GBREB form, now | 31 | 30 | 0 | 1 |

The sample's last unsorted piece is 21.1 Substitution (relocation, still a draft).

## Step 17: fire and government taking split (12/1)

Main page view (approved rows only), compared with Step 16c: the GBREB form is unchanged (30 sorted, 0 unsure, 1 not sorted; section 18 keeps both fire versions). Research build leases: 762 sorted, 15 unsure, 367 not sorted (was 758, 16, 370). No piece that was sorted stopped being sorted. The sample lease is unchanged in its counts (64, 2, 1). It now has 2 sections with an ask, not 3, because the fire ask no longer shows on section 14, Condemnation.

## Step 18: final approvals (12/1)

Live rows: 37 of 44 clause types, 21 of 51 versions, 8 of 25 asks. Main page view: the sample lease has 65 sorted, 2 unsure, 0 not sorted, and 6 asks. The GBREB form's sorting and advice are unchanged. Research build leases: 764 sorted, 15 unsure, 365 not sorted. Nothing that was sorted stopped being sorted.

## Step 19: fact lines (12/1)

Advice lines found, compared with the live engine, using the same library: no change in any section of the GBREB form, the 20 research leases (build and held-back) or the sample lease. Fact lines found (approved rows only): sample lease 6 of 6 (3,632 sq ft; 1.947%; $100.00; $17,466.00; 150%; $1,000,000). GBREB form: late fee 1.5%. 13 of the 20 research leases get at least one fact, such as space size, deposit, cost share, late fee, insurance minimum or holdover rent.
