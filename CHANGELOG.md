# Changelog

Newest first. One entry per change made in GHL. Note the workflow, what changed, and anything still open.

## 2026-12-04 (LSB: Luis's project cards removed)

- **[ORD.01]** (version 195 → 197): deleted `Create Task | Projects | LSB CSR - Luis (Onboarding)` and `LSB CSR - Luis (Renewal)`. LSB has no onboarding form or call ([ONB.LSB.01] tells the client there is nothing to do), so Luis's card had nothing to track and Gabriel's card was waiting on a handoff that never came. Each LSB Tech card now leads straight to `Add to Workflow | CS.LSB`; verified by API.
- **[ORD.01] LSB Tech Onboarding and Renewal:** pasted by hand. STATUS starts with "To Do: start right away" instead of "Scheduled: waiting on Luis's handoff / check-in"; NAP is checked against the live GBP, and Gabriel @mentions Luis in a contact note only if something looks off. Banners, chips and spacing intact; live text matches the repo.
- **Renewal coverage without the CSR SET card:** the previous term's review cards are still closed out by whoever confirms the renewal order (and Luis's new [ACR] LSB CSR renewal card reminds him); new-term NAP changes are confirmed on that card's first review.
- **[CS.LSB]** (version 31 → 32, republished): CSR Renewal review card banner no longer says "The renewal check-in already happened on your project card"; it now says the first review below is the renewal check-in with the client. Only that sentence changed; all other steps and edges intact.
- **Open LSB review cards with old spacers:** all 10 [ACR] LSB cards created Nov 4 to Nov 23 (before the Nov 30 [CS.LSB] spacing fix) fixed by task API: empty spacer paragraphs removed, one `<br>` gap per the spacing rule, text, strikethroughs, links, status and due dates unchanged. Banner colors are lost on these 10 (task API strips styles; a highlight mark is stripped too). New cards from the templates keep their banners.
- **Closed:** the 1 LSB CSR SET card created before this change, with a comment (CSR cards don't fire [CS.01]).
- **Not changed:** two of those review cards still list the old statuses (Need Attention, Renewed Services); one renewal CSR card still says the check-in happened on the project card (true for that term).

## 2026-11-29 (client launch messages)

- **Launch text + email to the client** when the build is done, from Luis, for all 9 recurring products (new orders only) and the two one-time setups. Copy and rules in `messages/launch-messages.md`.
- **[CS.CODE] x9:** added `SMS | Launch | CODE Live` and `Email | Launch | CODE Live` on the new-order branch, right after the build-complete tag is removed and before the review cards are created. Luis's CSR onboarding review card now opens with "FIRST REVIEW: LAUNCH FOLLOW-UP". Renewal branch, [SYS.17] hooks and Slack alerts unchanged. Tested end to end on the test contact through [CS.LSAM] (text and email received). Versions: GBPM 36, LSAM 31, LSB 27, PLAT 30, GADS 34, MADS 32, SOCG 22, SOCM 26, REV 21.
- **New [CS.LAUNCH.01] One-Time Setup Launch Message - LSAS / GBPS** (`5e747102-e584-4e3e-acba-8f95d9b1d0d1`): triggers on "LSAS Tech |" / "GBPS Tech |" project cards set to Completed; sends the setup-complete text and email with a soft offer of ongoing management.
- **[CS.01]** (version 43): Luis's "project complete" email now says the launch text and email went out automatically and to follow up on the review card.
- **[ORD.01] LSAM Tech (Onboarding)** (version 194): WHEN DONE no longer tells Gabriel to move his [ACR] LSAM Tech card from Scheduled to Active Monitoring ([CS.LSAM] creates it in Active Monitoring); now matches the other Tech cards. Workflow AI turned this card's custom-value chips into plain tokens; checked on live LSAM CSR cards that plain tokens still fill in, so no re-paste needed.
- **[ORD.01]** (version 193): the 11 onboarding build cards (9 recurring Tech / Content / Build, LSAS Tech, GBPS Tech) say in WHEN DONE that completing the card sends the client the launch message. Applied by Workflow AI; all 47 cards verified against the repo, nothing else changed.

## 2026-11-25 (WEB cards; card pass complete)

- **[ORD.01] WEB cards** (Landing Page, Essentials, Pro, Premium for Tech and CSR, plus WEBD Domain): text matched the repo on all nine; live had 6 to 7 empty spacer paragraphs each. Final spacing applied by Workflow AI in three runs (version 189 → 192). Reviewed by API: only the nine WEB Create Task actions changed; banners intact, no empty paragraphs, all nine match the repo. WEB is setup only (no review workflow).
- **Card pass complete:** every [ORD.01] project card and every [CS.CODE] review card now follows the final spacing rule and the renewal close-out rule, and the repo matches live.

## 2026-11-25 (REV cards, SOCM CSR cards applied)

- **[CS.REV]** (version 16 → 17): repo files were stale (Oct 28); rebuilt both review cards from the live text with the final spacing rule, renewal card now carries the close-out rule instead of "you don't need to touch it". Pushed by API; all other steps and edges intact. Every [CS.CODE] review workflow is now on the final spacing and close-out rules.
- **[ORD.01] REV cards:** final spacing applied by Workflow AI. REV Build Renewal: "leave it running until this card is done" replaced with the close-out rule. Prospect-report lines kept on REV (no [SYS.17] subtask for REV); onboarding appointment kept ([CAL.09]). Both verified against the repo.
- **[ORD.01] SOCM CSR Onboarding and Renewal:** Workflow AI failed twice, so both were pasted by hand in source view (version 189). Text matches the repo; the editor added `margin:0` styles to the paragraphs on paste, which is harmless. SOCM is done.

## 2026-11-25 (SOCG and SOCM project and review cards)

- **[CS.SOCG]** (version 17 → 18) and **[CS.SOCM]** (version 21 → 22): repo files were stale (Oct 28); rebuilt all eight review cards from the live text with the final spacing rule, renewal cards now carry the close-out rule instead of "you don't need to touch them". Pushed by API; all other steps and edges intact.
- **[ORD.01] SOCG cards:** final spacing applied by Workflow AI (version 184). SOCG Tech Renewal ("Jared sets the previous term's SOCG Tech review card to Renewed Services") and SOCG CSR Renewal ("Close out the previous term's review card there") now use the close-out rule. All four verified against the repo.
- **[ORD.01] SOCM cards:** three had been edited live since the repo was written (agreement line and form-resend wording on CSR Onboarding, "refresh without pausing" on Content Renewal, CSR Renewal banner); the repo now follows the live wording. SOCM CSR Renewal: removed "the current review cards stay active until she's done" and added the close-out line. SOCM Content Renewal was assigned to Gabriel; reassigned to Hannah (version 185). Content cards applied by Workflow AI (version 186) and verified. **SOCM CSR Onboarding and Renewal are updated in the repo but not yet applied live** (Workflow AI run pending).

## 2026-11-24 (PLAT cards, LSB onboarding, prospect-report cleanup)

- **[ORD.01] PLAT cards:** text matched the repo on all four; live had 5 to 6 empty spacer paragraphs each. Final spacing applied by Workflow AI. PLAT keeps its onboarding appointment (LSA path).
- **[CS.PLAT]** (version 22): repo files were stale (Oct 28); rebuilt all four from the live text with the final spacing rule and the close-out rule on the renewal cards. Pushed by API (v23), then the CSR "Prospect report: if the last was 90+ days ago" line removed from both CSR cards (v26). All 15 steps (including the three [SYS.17] hooks) and 14 edges intact.
- **Prospect reports are a [SYS.17] subtask now**, so the "📊 PROSPECT REPORT" section is removed from the GBPM, LSB and PLAT CSR Renewal project cards (handoff renumbered). REV cards keep their prospect-report line (REV has no [SYS.17] subtask).
- **LSB onboarding:** no appointment and no onboarding form (Jared, Nov 24). LSB CSR Onboarding is now Agreement, Business Details, Handoff; NAP is checked against the live GBP and changed only if wrong or the client asks. LSB Tech Onboarding: NAP matches the live GBP unless Luis's handoff note says otherwise. [ONB.LSB.01] already sends no form and no booking link.
- All applied in [ORD.01] by Workflow AI (version 178 → 183, published). Reviewed by API after each run: only the intended Create Task actions changed; no other action, trigger, edge or setting; banners intact, no empty paragraphs. All 11 cards (PLAT x4, LSB x4, GBPM CSR Renewal, plus the unchanged LSB Tech Renewal) match the repo. PLAT and LSB are done.

## 2026-11-24 (LSB project and review cards)

- **[ORD.01] LSB cards:** text matched the repo on all four; live had 5 to 6 empty spacer paragraphs each. Applied by Workflow AI (version 177 → 178, published), spacing only. Reviewed by API: only the four LSB Create Task actions changed; banners intact, no empty paragraphs. Live HTML matches the repo. LSB keeps its onboarding appointment (only GBPM dropped it).
- **[CS.LSB]** (version 22): repo files were stale (Oct 28); rebuilt all four from the live text with the final spacing rule, renewal cards now carry the close-out rule instead of "you don't need to touch them". Pushed by API (v23): only the four descriptions changed; all 15 steps (including the three [SYS.17] prospect-report hooks) and 14 edges intact. LSB is done.

## 2026-11-24 (GBPM project and review cards)

- **[ORD.01] GBPM cards:** text matched the repo on all four; live had 5 to 6 empty spacer paragraphs each.
- Applied the approved no-appointment change (from `pending/gbpm-onboarding-no-appointment.md`, now removed): CSR Onboarding drops the appointment section and is renumbered (Agreement, Onboarding Form, Access & Details, Handoff to Gabriel, Reputation, Google Social); NAP rule is "the live GBP wins"; handoff note includes any NAP or listing changes. Tech Onboarding: claim/create from the onboarding form NAP, business name matches the GBP, Local SEO Booster listings match the GBP unless the client asked otherwise.
- All four applied in [ORD.01] by Workflow AI (version 176 → 177, published). Renewal cards got spacing only (text unchanged). Reviewed by API: only the four GBPM Create Task actions changed; no other action, trigger, edge or setting; banners intact, no empty paragraphs. Live HTML matches the repo.
- **[CS.GBPM]** (version 31): repo files were stale (Oct 28 status list, Renewed Services close-out); rebuilt all four from the live text with the final spacing rule, renewal cards now carry the close-out rule. Pushed by API (v32): only the four descriptions changed; all 15 steps (including the three [SYS.17] prospect-report hooks) and 14 edges intact. GBPM is done.

## 2026-11-24 (GBPS project cards)

- **[ORD.01] GBPS cards checked against live.** Text matched the repo word for word on both; live had 6 empty spacer paragraphs each.
- Both applied in [ORD.01] by Workflow AI (version 175 → 176, published). Reviewed by API: only the two GBPS Create Task actions changed; no other action, trigger, edge or setting; banners intact, no empty paragraphs, full text through the footer. Live HTML matches the repo. GBPS is setup only (no review cards), so GBPS is done.

## 2026-11-24 (MADS project cards)

- **[ORD.01] MADS cards checked against live.** Text matched the repo word for word on all four (close-out wording and the Ad Creatives subtask already in); live still had the Nov 23 spacing (6 to 7 empty paragraphs and margin styles each).
- All four applied in [ORD.01] by Workflow AI (version 174 → 175, published). Reviewed by API: only the four MADS Create Task actions changed; no other action, trigger, edge or setting; banners intact, no empty paragraphs or margin styles, full text through the footer. Live HTML matches the repo. MADS is done (project and review cards).

## 2026-11-24 (GADS project cards; CS.GADS and CS.LSAM review cards)

- **[ORD.01] GADS cards checked against live.** The live GADS Tech Renewal template was cut off after the first line of section 1 (no renewal cards had been created from it yet). The other three matched the repo but carried 6 empty spacer paragraphs each.
- `cards/ord01/gads-tech-renewal.html`: "Jared sets the previous term's GADS Tech review card to Renewed Services" replaced with the renewal close-out rule.
- All four GADS cards applied in [ORD.01] by Workflow AI (version 173 → 174, published). Reviewed by API: only the four GADS Create Task actions changed; no other action, trigger, edge or setting; banners intact, no empty paragraphs, full text through the footer. Live HTML matches the repo.
- **[CS.GADS]** (version 28): live text matched the repo word for word but still had empty spacer paragraphs and margin styles. Pushed the four repo cards by API (Draft → read v29 → update → publish, v30); only the four descriptions changed, all 13 steps and 11 edges intact, banners and custom-value chips kept.
- **[CS.LSAM]** (version 25): the repo files were stale (Oct 28: old status list, prospect report line removed from LSAM since, Renewed Services close-out). Rebuilt all four from the live text with the final spacing rule; renewal cards now carry the close-out rule instead of "you don't need to touch them". Migration variants unchanged.
- **[CS.LSAM]** pushed by API (Draft → read v26 → update → publish, v27): only the four descriptions changed; all 13 steps and 11 edges intact.
- **[CS.MADS]** (version 27): live text matched the repo word for word but had empty spacer paragraphs and margin styles. Pushed the four repo cards by API (v28): only the four descriptions changed; all 14 steps (including the [SYS.17] Ad Creatives hook) and 12 edges intact.

## 2026-11-24 (LSAS project cards)

- **[ORD.01] LSAS cards checked against live.** Text matched the repo word for word on both; live still had 6 empty spacer paragraphs each.
- `cards/ord01/lsas-tech.html`: added the missing gap before the "Created by" footer.
- Both cards applied in [ORD.01] by Workflow AI (version 171 → 173, published). Reviewed by API: only the two LSAS Create Task actions changed; no other action, trigger, edge or setting; banners intact, no empty paragraphs, no leading `<br>`. Live HTML matches the repo (custom values as plain tokens).
- LSAS has no review cards (setup only, no ACR).

## 2026-11-24 (close-out wording applied in [ORD.01])

- Workflow AI edited the GBPM, LSAM, LSB and PLAT CSR Renewal actions in [ORD.01] (version 170 → 171, published). Reviewed by API: only that one sentence changed in each; no other action, trigger, edge or setting changed; banner colors kept. Live text now matches the repo on all four.
- **Open:** GBPM, LSB and PLAT CSR Renewal still carry 5 empty spacer paragraphs live (pre-existing). Fix with the spacing rule when each product comes up.

## 2026-11-24 (renewal close-out wording, CSR renewal cards)

- `cards/ord01/` GBPM, LSAM, LSB and PLAT CSR Renewal cards: "leave them running until Gabriel finishes the audit" replaced with the renewal close-out rule (mark the previous term's review cards Completed with the comment "Renewed into [Order ID]").
- **Open:** not yet applied in [ORD.01]. Apply per product (paste or Workflow AI), then check the live text and update the Status column.

## 2026-11-24 (LSAM project cards)

- **[ORD.01] LSAM cards checked against live (version 170).** All four match the repo word for word with banners intact and clean spacing. Tech cards (Onboarding, Renewal) pasted by hand. CSR cards (Onboarding, Renewal) applied by Workflow AI: text and banners kept, but the six custom-value chips became plain `{{…}}` tokens. Jared confirmed the values still fill in on live cards.
- **Open:** LSAM CSR renewal still says to leave the previous term's review cards running (conflicts with the close-out rule; same line in GBPM, LSB, PLAT).

## 2026-11-24 (spacing rule, banners)

- Tested `<p><br></p>` and `<p>&nbsp;</p>`: both render as ~3 blank lines. Banners now get no `<br>` and no gap after them (Jared's call). All cards updated; checker fails on a banner ending with `<br>`.

## 2026-11-24 (spacing rule, tested)

- **Tested on the Presley Roth MADS Tech card.** A leading `<br>` renders as two blank lines; a trailing `<br>` (end of the paragraph before the gap) or `<br><br>` inside one paragraph renders as exactly one. README table updated; all card files converted to trailing `<br>`; checker now also fails on leading `<br>`.
- Updating an existing card via the task API strips all styles, banner colors included (Presley Roth MADS Tech lost its banners).

## 2026-11-24 (spacing rule)

- **Spacing rule rewritten.** Root cause of the oversized gaps: empty `<p></p>` spacer paragraphs, which GHL renders as 3 to 4 blank lines, while GHL strips the `margin:0px` styles on save. New rule in README: no empty paragraphs ever; one blank line = a leading `<br>` in the next paragraph.
- All 96 card files converted (empty paragraphs removed, margin styles removed, leading `<br>` added).
- Added `scripts/check_cards.py`: fails on any empty paragraph. Run before every commit or push.
- **Open:** test on one live card, then re-push [CS.MADS] and [CS.GADS] and re-paste the four ORD.01 MADS cards, which still contain spacers.

## 2026-11-23 (GADS)

- **GADS checked against live.** ORD.01 GADS Tech/CSR (onboarding) match the repo; no live GADS renewal card exists yet to compare. [CS.GADS] review cards had already moved past the Oct 28 doc (final status list, Blocked/Delayed instead of Need Attention).
- **[CS.GADS]**: all four review cards converted to house format; both renewal cards now carry the close-out rule. Pushed by API and republished. Source: `cards/cs-gads/`.
- GADS migration variants still carry the old status list (Need Attention); not in any workflow.

## 2026-11-23 (repo)

- Repo moved to the Complete360 organization (`Complete360/complete360-crm`) with a fresh history.
- **All cards seeded.** 43 ✅ [SET] cards from [ORD.01] and 41 🔁 [ACR] cards (including migration variants) from the eight other [CS.CODE] workflows, extracted from the Oct 27/28 card docs. Only the MADS cards are verified against live; every other file is marked "not yet checked" in `cards/README.md`.

## 2026-11-23

### Meta Ads (MADS): creatives moved to a subtask

**Why:** Hannah's "Ad Creatives Request" task from [ONB.MADS.02] used the old task action, which has no list setting, so it landed in General Tasks/ACR instead of Projects.

- **[SYS.17] Subtask Builder → v1.5** (`code/sys17-subtask-builder.js`). Added template `SET MADS Tech` → **Ad Creatives** subtask, assigned to Hannah, status Scheduled (`doing`), due 3 days out, on new **and** renewal cards. Templates can now set `status` and `assignee`. Merged into a v1.4 someone else had published the same day (Quarterly on renewals, closed-card skip, alert card to Jared).
- **[CS.MADS]**: added `Add to Workflow | SYS.17 | Ad Creatives (SET MADS Tech)` on the Opportunity Found branch, before the Wait.
- **[CS.MADS]**: both renewal ACR cards now say whoever confirmed the renewal order marks the previous term's ACR cards Completed ("Renewed into [Order ID]"); if one is still open, do it now. Replaced "you don't need to touch them".
- **[ONB.MADS.02] Form Completed**: deleted the old "Meta Ad Creatives Request" (Hannah) and "Step 1 | Meta Ad Signup" (Gabriel) task actions. Hannah's email now says the form is in and to start the Ad Creatives subtask. Note is green and names [ONB.MADS.02]. **Remove-from-workflow now targets [ONB.MADS.01]**; it used to remove contacts from [ONB.GADS.01] (AdCenter leftover).
- **Backfill:** Ad Creatives subtasks added under the 5 open MADS Tech cards that predated the hook (3 with forms already in → To Do; 1 new order and 1 renewal → Scheduled). The 3 open old "Ad Creatives Request" tasks in General Tasks set to Cancelled with a pointer comment. Completed historical ones left as is. Clients already live were skipped.
- **[CS.MADS]**: all four ACR card bodies converted to house format (margin style on every paragraph, `<br>`, data-cv-variable spans). Wording unchanged. Source: `cards/cs-mads/`.
- **[ORD.01] card bodies (pasted by Jared):** `cards/ord01/mads-*.html`. MADS Tech: Scheduled line and section 4 point at Hannah's subtask. MADS CSR: handoff goes to Gabriel & Hannah. Both renewal cards carry the close-out rule.

**Open**
- Other [CS.CODE] renewal ACR cards (GBPM, LSAM, LSB, PLAT, SOCG, SOCM, REV) likely still say "you don't need to touch them". Update to the close-out rule.
- Projects list shows `active_monitoring` as "Needs Attention". Status design says Active Monitoring.
- Google Ads (GADS) review is next.
