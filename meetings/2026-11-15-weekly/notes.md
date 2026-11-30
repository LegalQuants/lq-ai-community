# LQAI Committee — Weekly Call (2026-11-15)

**PUBLIC VERSION — approved for publication.**

*Discussion and action items are summarized without identifying individual speakers or owners. Named ownership is maintained in the private record.*

| Field | Record |
|---|---|
| Date / platform | November 15, 2026 / Zoom |
| Time zone | Pacific (GMT−8), per Zoom meeting metadata (7:00 AM start; call ran approximately 38 minutes) |
| Attendees | Houfu Ang, Joel Kaufmann, Julian Bryant, Horatiu Druma |
| Facilitator | Not recorded in source notes |
| Minutes-taker | Not recorded in source notes |
| Regrets | Not recorded in source notes |
| Attendee-list and content publication approval | Attendee list and public notes confirmed by Houfu Ang and Julian Bryant at the 2026-11-22 call; Horatiu Druma raised no correction or objection; approval by all attendees recorded 2026-11-22, confirmed by Joel Kaufmann. |

## Key Outcomes

The November 8 record was reviewed and approved without objection; the de-identification of the public version was judged to have worked as intended. A short community video summarizing the project's recent progress, generated from the public notes and the LQAI repository, was well received in the community chat group, and a roughly quarterly cadence for such videos was agreed.

Version 0.9.2 is about fifteen days away and was reported to be on track; pull requests from outside contributors are to be cleared ahead of it, and next week's call will assess whether any items must be pushed. The main business of the call was a demonstration of the first stage of the new interface (the redesigned "skin" over the current application, set out in proposed ADR 0045) and an early, terminal-only demonstration of the new agent harness, which lets a user define a custom agent with a chosen model, skills, matter scope, tools, and instructions. The sequencing was confirmed: the interface is to be finalized first, after this week, and the harness is built on top of it; the Labs area will be reorganized alongside the interface work and will require its own ADR.

Three contribution items were discussed: the `.docx` ingestion work, which remains open for a community member to take up and will be re-advertised this week; a community member's Word plug-in ADR, which is to be re-read once more and, if no further issues are found, adopted so that implementation can begin, subject to the constraint that plug-in code stays within the plug-in; and the pending Slack/Teams `/lq` integration pull request, for which splitting the Slack portion from the harder-to-test Teams portion was proposed so that Slack can ship sooner, potentially in this month's release.

## Decisions and Agreed Follow-Ups

No formal vote tally was recorded. Agreed directions:

- Approve the November 8, 2026 meeting record for publication. The public version's handling of non-public material was confirmed to be satisfactory. Canonical: [2026-11-08 record](../2026-11-08-weekly/notes.md); these minutes record the approval.
- Produce the community progress video on a roughly quarterly cadence, aimed at members who follow the project without being involved in its day-to-day work. Canonical: these minutes (canonical operational record).
- Finalize the first stage of the new interface (colour and layout applied over the existing application, with dark mode to follow) after this week, then build the new agent harness on top of it; reorganize the Labs area as part of the interface work, with an ADR to define how Labs pages map to per-experiment or per-project showcases. Canonical: proposed ADR 0045 in lq-ai for the interface (pull request open at the time of the call; link not recorded in source notes); a forthcoming ADR for the Labs reorganization. These minutes are the canonical operational record of the sequencing.
- Keep the `.docx` ingestion work open for a community contributor; re-post the contribution request this week. The work is framed as a two-part PRD: first, research the available ingestion methods against decision criteria and choose one; second, implement the chosen method in LQAI. The research part is suited to a contributor without heavy coding. Canonical: these minutes (canonical operational record).
- Re-read the Word plug-in ADR submitted by a community contributor and, if no further issues are found, adopt it so that implementation can begin as soon as possible, on the condition that the plug-in's code remains self-contained and introduces no new code into the main application while the back end and the interface are changing. Canonical: the contributor's ADR in lq-ai (number and link not recorded in source notes); these minutes record the direction.
- Review the pending Slack/Teams `/lq` integration pull request (see the [2026-10-18 record](../2026-10-18-weekly/notes.md)) and consider splitting the Slack integration from the Teams integration so that Slack, which is easier to test, can be delivered first, potentially in this month's release. Canonical: the pending lq-ai pull request (number not recorded in source notes); these minutes record the direction.

These minutes are the canonical operational record for these items. Design and architecture decisions arising from the interface, harness, Labs, and Word plug-in work will be canonical in their ADRs.

## Project Update

Version 0.9.2 is roughly fifteen days out and was reported to be on track. Outside contributors' pull requests are to be cleared before the release, and next week's call will check whether anything needs to be pushed to a later release. The November 8 public record was approved; it was noted that the agent used to prepare the public version correctly kept non-public material out.

A short video presenting the project's progress, produced by pointing an AI agent at the public notes and the LQAI repository, was shared in the community chat group and received a positive response, including specific interest in the Labs area. It was agreed that producing such a video roughly every quarter is a good way to keep members who are not in the weeds informed and to encourage participation.

## New Interface (Stage One)

The new interface was demonstrated side by side with the current one. The redesign is being delivered in two stages: the first ports the new colours and layout onto the existing application without changing the pages themselves; the second will make deeper changes under the hood and reorganize page content, and will also inform whether the project continues to rely on its current chat front end. The first stage introduces a left sidebar with Home, Tabular, Labs, and Customize (including the Notifications feature added one or two releases ago); all existing functionality, including chat and the admin area, carries over. A quick live test against a local model with dummy data (adjusting a gifts-and-hospitality threshold) behaved as expected.

One bug was identified during the demonstration: the chat panel does not appear at the default window size and only becomes visible when the window is enlarged. It was noted for fixing. There is no dark mode yet; it will follow.

The design is recorded in proposed ADR 0045, which replaces the broader palette of ADR 0043 with two meaning-carrying accent colours (orange and red), a system typeface (recalled on the call as Inter), and dark mode. In response to a question about what was learned in translating the design into an implementation, it was explained that the first stage deliberately changes only colour and layout, that some areas (for example the presentation of skills, which should read as a list rather than blocks) still need reorganization in the second stage, and that the two-stage approach was chosen to avoid changing everything at once. The reasons for the split are partly tied to the current chat front-end dependency and were to be checked. The organization of the new layout was described as making much more sense than the current one.

## New Agent Harness (Early Demonstration)

The new harness was demonstrated from the terminal; it has no user interface yet. Its purpose is to let a user define their own agent. An agent definition (currently a YAML file) specifies the agent's name and title, a description, the model (local or a specific hosted model), a list of skills to attach (for example an NDA snapshot or NDA reviewer skill, or regulatory research), access to matters within LQAI (for example public or private matters only), tools (currently chat, memory, and reading Word documents), and an instruction or system prompt. A turn-by-turn record showed the LQAI API loading the agent file, sending the system prompt and an NDA to the model, the model making a tool call to load the NDA snapshot skill, and the model then replying in accordance with the skill's instructions.

A draft builder screen was shown, together with the intended chat behaviour: a default agent named LQAI, with the ability to select and switch to a different custom agent (for example an NDA comparison agent) within a conversation. The long-term intention is an in-application builder where skills and parameters can be selected from a list rather than edited in YAML. The agent-selection design was described as compelling.

The rationale offered is that, if Labs is to host other members' experiments, LQAI needs agents flexible enough to support them. Jev, the Typesafe agent, was given as the example target experiment (an NDA reviewer); there is currently no Jev integration or decision model in LQAI, and these remain to be built. Other target experiments are welcome. The harness remains at an early stage, and no further comments were raised.

## `.docx` Ingestion

The `.docx` ingestion issue had been raised through the community as a candidate task for a contributor. Document ingestion and routing was described as a hard problem; one idea mentioned from an outside conversation was to use Jev, the Typesafe agent, as a router across different document-to-markdown ingestion pathways.

The proposed PRD has two parts: research the various ingestion methods and settle on decision criteria and a choice, then implement the chosen method in LQAI. The research part was described as a good contribution opportunity that does not require much coding, and it has deliberately been left open so that a community member can own it. The request will be pushed out again this week. An offer was made to bring over existing ingestion code from other repositories, while agreeing that the structured research approach makes sense for a contributor task. The feature was described as important: any law-related user who finds that LQAI cannot read Word documents will be disappointed.

## Word Plug-In

A community member has been working on the Word plug-in since July and has an ADR up. The ADR's contents have been discussed briefly asynchronously. The constraint being enforced is that, because the back end and the interface are both changing, the plug-in's code must stay inside the plug-in and not introduce new code into the main application. The ADR is to be read once more for any further issues, with the aim of adopting it and letting the contributor start work as soon as possible. Testing on Word for Mac was raised as an open question.

## Slack and Teams Integration

The pending pull request adding an `/lq` command for Slack and Teams (see the [2026-10-18 record](../2026-10-18-weekly/notes.md)) was raised. The view was expressed that delivering both at once seems difficult and that the Slack integration would be considerably easier than Teams; bifurcating the two features was suggested so that the Slack portion, including an LQAI bot in the community's Slack channel, can be delivered sooner. It was agreed that Slack is easier to test than Teams, which has been the concern with the pull request. The pull request is to be reviewed soon and considered for this month's release, with the difficulty assessed in the course of review.

## Other Business

An agenda item on core-versus-Labs maintainer capacity was listed for discussion if time permitted; it was not taken up at this call.

## Action Items

*IDs match the private record. Individual owners are not published. These are follow-ups, not verified completion.*

- [ ] **N15-01:** Fix the new-interface bug in which the chat panel is not visible at the default window size.
- [ ] **N15-02:** Finalize the first stage of the new interface after this week, then begin building the new agent harness on top of it; dark mode to follow.
- [ ] **N15-03:** Prepare an ADR for the reorganization of the Labs area, defining how its pages map to per-experiment or per-project showcases.
- [ ] **N15-04:** Re-post the `.docx` ingestion contribution request to the community this week.
- [ ] **N15-05:** Re-read the Word plug-in ADR once more and, if no further issues are found, adopt it so that the contributor can begin implementation; confirm that the plug-in introduces no new code into the main application.
- [ ] **N15-06:** Review the Slack/Teams `/lq` integration pull request; assess splitting Slack from Teams so that Slack can be delivered first, and consider it for this month's release (0.9.2).
- [ ] **N15-07:** Clear outside contributors' pull requests ahead of 0.9.2 and assess at next week's call whether any items must be pushed.
- [ ] **N15-08:** Produce the next community progress video on a roughly quarterly cadence.
- [ ] **N15-09:** (Offered) Look at carrying over existing `.docx` ingestion code from other repositories in support of the ingestion work.
- [ ] **N15-10:** Circulate November 15 minutes (internal and public) to the group (standing process item).

## Review, approval, and publication

*This record was circulated while lq-ai [PR #721](https://github.com/LegalQuants/lq-ai/pull/721) remained open (still open at the 2026-11-22 check), so the prior public-posting rule formally applies under the [transition clarification](../README.md#transition-clarification-2026-10-13). The seven-day internal review was opened in any event, consistent with the preceding records; as with the November 8 record, this one was confirmed by its attendees at the following weekly call, held on the day of the internal deadline and before its expiry, as set out below.*

- **Draft prepared:** November 15, 2026.
- **Internal circulation:** 2026-11-15, 08:38 (Pacific Standard Time), LQAI Slack channel (internal and public versions).
- **Objection deadline:** 2026-11-22, 08:38 (Pacific; circulation + 7 days).
- **Approval date:** 2026-11-22
- **Approval basis and confirmation:** No objections were raised on the circulation post during the review window, and the notes were taken up at the 2026-11-22 call. Houfu Ang and Julian Bryant confirmed the notes; Horatiu Druma raised no correction or objection, which is treated as assent under the no-objection process. Approval was recorded on that basis on 2026-11-22, shortly before the 08:38 internal objection deadline, rather than solely by the no-objection process at its expiry; a later objection is handled under the correction process in the [meetings README](../README.md#review-and-publication-process). Approval by all attendees confirmed by Joel Kaufmann.
- **Attendee-list publication review:** Confirmed by Houfu Ang and Julian Bryant at the 2026-11-22 call; no objection from Horatiu Druma; recorded by Joel Kaufmann on 2026-11-22.
- **GitHub publication (merged):** 2026-11-29 (lq-ai-community PR #12)
- **Objection-window close (prior rule):** 2026-12-06 (merge date + 7 days).
- **Status:** Published 2026-11-29; public objection window runs through 2026-12-06.

These notes summarize the Zoom transcript of the call; statements about release status, timing, and the state of contributions reflect participants' reports and were not independently verified. Corrections after publication are added as dated entries.
