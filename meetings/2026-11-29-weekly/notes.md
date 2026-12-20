# LQAI Committee — Weekly Call (2026-11-29)

**PUBLIC VERSION — approved for publication.**

*Discussion and action items are summarized without identifying individual speakers or owners. Named ownership is maintained in the private record.*

| Field | Record |
|---|---|
| Date / platform | November 29, 2026 / Zoom |
| Time zone | Pacific (GMT−8), per Zoom meeting metadata (7:00 AM start; call ran approximately 13 minutes) |
| Attendees | Houfu Ang, Joel Kaufmann |
| Facilitator | Not recorded in source notes |
| Minutes-taker | Not recorded in source notes |
| Regrets | Not recorded in source notes |
| Attendee-list and content publication approval | Approved by Houfu Ang and Joel Kaufmann on 2026-11-30. |

## Key Outcomes

A short call. Version 0.9.2 is expected to be released the following day, with a few loose ends remaining. One open item for the release was taken up: the pull request carrying the draft mini-PRD for readable document formats (`.docx` and other document ingestion), which has been open for some time, is to be confirmed and merged into the project documentation. The main theme of the call was contributor engagement: with the period of high-volume contribution from one long-standing contributor at its tail end, and some offered work still outstanding, the committee agreed that finding and motivating contributors will be the central challenge for December and January, with the Labs area used as a conversation starter and an approachable entry point. On practice-management integration (issue #529), a read-only integration with Filevine or Clio through their official MCP servers was favoured as the practical starting point, and thoughts to that effect are to be posted on the issue.

## Decisions and Agreed Follow-Ups

No formal vote tally was recorded. Decisions and agreed directions:

- Confirm the open document-ingestion item and merge the pull request carrying the draft mini-PRD for readable document formats into the project documentation, the contributor who had been expected to handle it having indicated agreement with proceeding. Canonical: [lq-ai PR #793](https://github.com/LegalQuants/lq-ai/pull/793).
- Turn attention in December and January to motivating and recruiting contributors. After the 0.9.2 release, contributors who offered work that remains outstanding are to be asked whether they are still interested, with chasers sent as needed; the Labs area is to be used as a conversation starter and as an approachable entry point, with document ingestion among the suggested pieces of work. Increased activity on the project from within the committee is expected in December, including picking up some of the pending items.
- Favour a read-only practice-management integration with Filevine or Clio, each of which has an official MCP server, as the starting point for issue #529, rather than a general proposal to integrate with practice-management systems at large. Thoughts to that effect are to be posted on the issue. Canonical: [lq-ai issue #529](https://github.com/LegalQuants/lq-ai/issues/529); these minutes record the direction only.

These minutes are the canonical operational record for the contributor-engagement direction and the release follow-ups. No ADR was adopted at this call.

**Publication check — 2026-11-30:** Statuses of the referenced lq-ai artifacts were checked on GitHub on 2026-11-30 and are added here for cross-reference; the text above is unchanged from the circulated version. [lq-ai PR #793](https://github.com/LegalQuants/lq-ai/pull/793) was merged on 2026-11-30 (`1b24fa82`). [lq-ai issue #529](https://github.com/LegalQuants/lq-ai/issues/529) and [lq-ai issue #551](https://github.com/LegalQuants/lq-ai/issues/551) remained open. No 0.9.2 release was listed on the lq-ai releases page at the time of the check; the latest listed release was v0.9.1.

## Release 0.9.2 and Document Ingestion

Version 0.9.2 is expected to be out the following day, with a few loose ends still to be tied up. The one item discussed was the document-ingestion mini-PRD (PR #793), which had been discussed at earlier calls and has been open for a while. The view was that, although the underlying question is a complicated one, getting a concrete solution in place makes sense, and that the pull request should be confirmed and merged into the documentation.

## Contributor Engagement

It was noted that the project is at a stage where more effort is needed to get work done by more people. One contributor who had offered to take on an item had not completed it, no follow-up had been received, and the work to remove the unused Docling integration ([lq-ai issue #551](https://github.com/LegalQuants/lq-ai/issues/551)) was referenced in that connection. For a long time a single contributor carried a large share of the coding, reviewing and merging, and that phase is at its tail end; clearing that contributor's pull requests and setting the new direction with the interface was described as having refocused the project helpfully. The committee agreed that motivating more people to contribute will be the new challenge for December and January. The Labs area was suggested as one avenue: it offers approachable, interesting work (document ingestion was given as an example) and can serve as a conversation starter when approaching prospective contributors. Outreach of this kind was folded into the plans for the December holiday period.

## Practice-Management Integration (Issue #529)

The issue, which had been discussed at an earlier call, was revisited. It was observed that it is hard to discuss such integrations in the abstract and that some concrete work is needed. The suggestion of a read-only Filevine integration was seconded, and adding an MCP-based integration of that kind to LQAI was described as a valuable demonstration that does not look especially difficult. By contrast, a proposal to integrate with practice-management systems in general was expected to run into the kind of difficulty encountered with the Slack and Teams integrations: similar but differing features, and widely varying levels of AI and MCP support across systems. Clio and Filevine, each with an official MCP server, were identified as the easiest paths (with a note of uncertainty about the Clio offering). For large firms, practice-management integration was described as the decisive factor in making LQAI practically useful.

## Action Items

*IDs match the private record. Individual owners are not published. These are follow-ups, not verified completion.*

- [ ] **N29-01:** Confirm the document-ingestion item and merge PR #793 (draft mini-PRD for readable document formats) into the project documentation.
- [ ] **N29-02:** Release version 0.9.2 (expected the day after the call).
- [ ] **N29-03:** After the 0.9.2 release, contact contributors with outstanding offered work to ask whether they remain interested, and send chasers as needed.
- [ ] **N29-04:** Approach prospective contributors in December and January, using the Labs area as a conversation starter.
- [ ] **N29-05:** Post thoughts on issue #529 favouring a read-only Filevine or Clio integration via MCP as the starting point.
- [ ] **N29-06:** Increase activity on the project in December, including picking up some of the pending items.
- [ ] **N29-07:** Circulate November 29 minutes (internal and public) to the group (standing process item).

## Review, approval, and publication

*This record was circulated while lq-ai [PR #721](https://github.com/LegalQuants/lq-ai/pull/721) remained open (still open at the 2026-11-30 check), so the prior public-posting rule formally applies under the [transition clarification](../README.md#transition-clarification-2026-10-13). The seven-day internal review was opened in any event, consistent with the preceding records. Unlike those records, approval here was recorded six days before the internal deadline, on the approval of both of the call's attendees, as set out below.*

- **Draft prepared:** November 29, 2026.
- **Internal circulation:** 2026-11-29, 08:21 (Pacific Standard Time), LQAI Slack channel (internal and public versions).
- **Objection deadline:** 2026-12-06, 08:21 (Pacific; circulation + 7 days).
- **Approval date:** 2026-11-30
- **Approval basis and confirmation:** No objections had been raised on the circulation post as of 2026-11-30. Houfu Ang and Joel Kaufmann, the call's two attendees, approved the notes. Approval was recorded on that basis on 2026-11-30, before the 2026-12-06 internal objection deadline, rather than by the no-objection process at its expiry; committee members who did not attend may still raise corrections or objections, and a later objection is handled under the correction process in the [meetings README](../README.md#review-and-publication-process). Approval by all attendees confirmed by Joel Kaufmann.
- **Attendee-list publication review:** Approved by Houfu Ang and Joel Kaufmann; recorded by Joel Kaufmann on 2026-11-30.
- **GitHub publication (merged):** 2026-12-01 ([lq-ai-community PR #14](https://github.com/LegalQuants/lq-ai-community/pull/14))
- **Objection-window close (prior rule):** 2026-12-08 (merge date + 7 days).
- **Status:** Published 2026-12-01. The public objection window ran through 2026-12-08.

These notes summarize the Zoom transcript of the call; statements about release status, contributor activity, and the state of third-party integrations reflect participants' reports and were not independently verified. Corrections after publication are added as dated entries.
