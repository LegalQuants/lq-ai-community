# LQAI Committee — Weekly Call (2026-11-22)

**PUBLIC VERSION — approved for publication.**

*Discussion and action items are summarized without identifying individual speakers or owners. Named ownership is maintained in the private record.*

| Field | Record |
|---|---|
| Date / platform | November 22, 2026 / Zoom |
| Time zone | Pacific (GMT−8), per Zoom meeting metadata (7:00 AM start; call ran approximately 18 minutes) |
| Attendees | Houfu Ang, Joel Kaufmann |
| Facilitator | Not recorded in source notes |
| Minutes-taker | Not recorded in source notes |
| Regrets | Not recorded in source notes |
| Attendee-list and content publication approval | Approved by Houfu Ang and Joel Kaufmann on 2026-11-29. |

## Key Outcomes

A short call. Two matters were taken up for version 0.9.2, both by way of architecture decision records (ADRs), and both were accepted at the call: the redesign of the interface shell, and a Word redline-contract integration proposed by an outside contributor. A change to the project's approval structure was also agreed: committee members are to be added as approvers on the GitHub project so that ADRs and mini-PRDs are approved by someone other than the person who proposed the work, rather than being self-approved. With the two ADRs accepted, the remaining 0.9.2 work is expected to be the merging of the pull requests already waiting on the shell redesign. The following month is to be devoted to moving the interface over completely and to progress on the new harness and `.docx` ingestion.

## Decisions and Agreed Follow-Ups

No formal vote tally was recorded. Decisions and agreed directions:

- Add committee members as approvers on the GitHub project, so that maintainer actions are approved by someone other than the proposer. ADRs and mini-PRDs are the vehicle for this review, on the basis that they concern direction rather than code and are therefore open to non-coding participation. No service-level commitment attaches to the review: there is no expectation that an ADR be approved within a set number of days. The structure is to be set up this week and adjusted in the coming weeks as needed.
- Accept the shell-redesign ADR, numbered ADR 0045 at the call. An open invitation for feedback had been run and no substantive comment was received; the design was taken as having had enough time for comment. The accepted palette is reduced to three colours, with the governance and error states made more distinguishable following earlier feedback. Acceptance releases the Stage 1 pull requests that move the code onto the new interface previewed over recent calls. A column issue observed during a demonstration the previous week is to be fixed before the public release. Canonical: ADR 0045 (pull-request link not recorded in source notes).
- Accept the Word redline-contract ADR submitted by an outside contributor, who revised it to follow the maintainers' guidance after it was raised at the previous call. The architectural boundary recorded for the integration is that Word owns the live document, selection and preview, while LQAI provides only the model and AI functionality, so that the AI side can be changed without affecting the Word side. The outside contributor is to lead the implementation; review, approval and application of edits happen locally in Word, and visual user-acceptance testing in Word on macOS is to follow. Canonical: the ADR and its tracking artifacts as referenced at the call — [lq-ai issue #697](https://github.com/LegalQuants/lq-ai/issues/697) and [lq-ai PR #314](https://github.com/LegalQuants/lq-ai/pull/314); the ADR pull-request number itself was not stated.
- Complete version 0.9.2 this month on the basis of the two accepted ADRs; next month, move the interface over completely and make progress on the new harness and `.docx` ingestion.

These minutes are the canonical operational record for the approval-structure change and the release plan. The two ADRs are canonical for the design and architecture decisions they record.

**Publication check — 2026-11-29:** The canonical artifacts for the two accepted items were identified in lq-ai after the call and are added here for cross-reference; the text above is unchanged from the circulated version. ADR 0045 was recorded through [lq-ai PR #804](https://github.com/LegalQuants/lq-ai/pull/804), merged 2026-11-24; its status reads Accepted (2026-11-22). The Word redline item, referred to as an ADR at the call, is filed in lq-ai as a proposal note (`docs/proposals/word-redline-library.md`) through [lq-ai PR #791](https://github.com/LegalQuants/lq-ai/pull/791), merged 2026-11-25. That note records committee approval of the contract direction on 2026-11-22 and states that this is not acceptance of an implementation: the canonical Word lane under ADR 0032, the editing engine, and the LQAI execution entry point remain separate decisions. Statuses are as checked on GitHub on 2026-11-29.

## Project Update

Work on 0.9.2 paused briefly while travel interrupted it, and this month is not expected to be as full as the last few. A page recently published by a community member describing the structure of LQAI was noted; it lists the committee's members, and the listing was welcomed. In-person contact between members in the wider LegalQuants community during the week was reported, with encouragement expressed there about the direction the project is taking, including the move to the interface proposal.

## Approval Structure

The proposal was framed as a slow, incremental build toward the governance structure the project has long wanted. To date, maintainer actions have been approved by the same person who carried them out; routing ADRs and mini-PRDs through committee approvers reduces that. It was observed that these documents are less technical than the code they govern and are mainly about direction, so the structure also opens a pathway to participation for members who are hesitant to step in because they do not code. The view was expressed that a clear structure helps steer priorities even where the priorities are already known, and that it should build momentum. It was made explicit that approvers are not bound to any turnaround time and that professional and court-imposed deadlines come first; greater involvement from members is anticipated in December.

## Shell Redesign (ADR 0045)

The redesign has been previewed on several earlier calls. Beyond the colour and typography decisions, the ADR describes the staged pull requests: a Stage 1 set waits on acceptance of the ADR and then moves the actual code onto the new interface. The absence of substantive feedback after the open invitation was read as a positive signal, alongside positive reactions to the preview video and to the Labs idea; the redesign is expected to resolve much of the interface feedback received earlier from members and was described as a substantial upgrade. The relevant pull request is to be highlighted and assigned for approval; once accepted, integration of the code proceeds and the long list of waiting pull requests begins to merge.

## Word Redline-Contract Integration

The item was described as notable because it comes from an outside contributor who has followed the Word add-in work for some time and who adjusted the ADR closely to the guidance given. The main architectural concern raised was boundaries: the separation between Word (live document, selection, preview) and LQAI (model and AI) is intended to keep the two sides independently changeable. The outside contributor is to own the implementation lane. The contributor's part is treated as informational for the committee, in the same way as the `.docx` ingestion work, which a community member is to be asked to take up. Acceptance testing will be done live in Word on a Mac, and additional help with testing was offered.

## Action Items

*IDs match the private record. Individual owners are not published. These are follow-ups, not verified completion.*

- [ ] **N22-01:** Set up the committee approval structure on the GitHub project this week, adding committee members as approvers for ADRs and mini-PRDs; a second committee member not present at the call is to be asked.
- [ ] **N22-02:** Highlight the pull requests carrying the two ADRs and assign a committee member for approval.
- [ ] **N22-03:** Review and approve the shell-redesign ADR (ADR 0045) and the Word redline-contract ADR on GitHub.
- [ ] **N22-04:** Fix the column issue observed in last week's demonstration before the shell redesign is released publicly.
- [ ] **N22-05:** After acceptance of ADR 0045, integrate the shell-redesign code and begin merging the waiting Stage 1 pull requests.
- [ ] **N22-06:** Lead the implementation of the Word redline-contract integration (outside contributor).
- [ ] **N22-07:** Carry out visual user-acceptance testing of the Word integration in Word on macOS, with additional testing help as offered.
- [ ] **N22-08:** Ask a community member to take up the `.docx` ingestion work.
- [ ] **N22-09:** Circulate November 22 minutes (internal and public) to the group (standing process item).

## Review, approval, and publication

*This record was circulated while lq-ai [PR #721](https://github.com/LegalQuants/lq-ai/pull/721) remained open (still open at the 2026-11-29 check), so the prior public-posting rule formally applies under the [transition clarification](../README.md#transition-clarification-2026-10-13). The seven-day internal review was opened in any event, consistent with the preceding records; as with the November 15 record, approval was recorded on the day of the internal deadline and before its expiry, as set out below.*

- **Draft prepared:** November 22, 2026.
- **Internal circulation:** 2026-11-22, 09:20 (Pacific Standard Time), LQAI Slack channel (internal and public versions).
- **Objection deadline:** 2026-11-29, 09:20 (Pacific; circulation + 7 days).
- **Approval date:** 2026-11-29
- **Approval basis and confirmation:** No objections had been raised on the circulation post as of 2026-11-29. Houfu Ang and Joel Kaufmann, the call's two attendees, approved the notes on 2026-11-29. Approval was recorded on that basis on 2026-11-29, shortly before the 09:20 internal objection deadline, rather than solely by the no-objection process at its expiry; a later objection is handled under the correction process in the [meetings README](../README.md#review-and-publication-process). Approval by all attendees confirmed by Joel Kaufmann.
- **Attendee-list publication review:** Approved by Houfu Ang and Joel Kaufmann; recorded by Joel Kaufmann on 2026-11-29.
- **GitHub publication (merged):** 2026-11-29 (lq-ai-community PR #13)
- **Objection-window close (prior rule):** 2026-12-06 (merge date + 7 days).
- **Status:** Published 2026-11-29; public objection window runs through 2026-12-06.

These notes summarize the Zoom transcript of the call; statements about feedback received, contributor activity, and timing reflect participants' reports and were not independently verified. Corrections after publication are added as dated entries.
