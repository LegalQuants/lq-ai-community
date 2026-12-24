# LQAI Committee — Weekly Call (2026-12-13)

**PUBLIC VERSION — approved for publication.**

*Discussion and action items are summarized without identifying individual speakers or owners. Named ownership is maintained in the private record.*

| Field | Record |
|---|---|
| Date / platform | December 13, 2026 / Zoom |
| Time zone | Pacific Standard Time (UTC−8). The call began at 7:00 AM and lasted approximately 59 minutes. |
| Attendees | Joel Kaufmann, Houfu Ang, Jamie Tso, Julian Bryant |
| Facilitator | Not recorded in source notes |
| Minutes-taker | Not recorded in source notes |
| Regrets | Not recorded in source notes |
| Attendee-list and content publication approval | All attendees approved the public notes and attendee list. Joel Kaufmann confirmed approval on 2026-12-19. |

## Key Outcomes

The committee reviewed three demonstrations covering the Stage 2 interface redesign, the proposed agent harness and the Word add-in. All three members who voted chose to move Enhance to a menu and keep the prompt available for review before sending. The committee supported the direction of ADR 0047 and left formal approval to GitHub review.

The committee agreed to incorporate an outside contributor’s Word add-in work into LQAI, subject to testing on macOS and Windows before release. Two more committee members agreed to review architecture decision records (ADRs) and mini-PRDs (short product requirements documents) on GitHub.

## Decisions and Agreed Follow-Ups

### GitHub review group

Expand the review group for ADRs and mini-PRDs by two members, as proposed on [November 22](../2026-11-22-weekly/notes.md). Both agreed to serve. The next step is to add them to the GitHub group. Code review and maintainer responsibilities remain separate, and the project is still looking for a maintainer.

Where possible, discuss proposals at the weekly call before GitHub review so members can raise questions. There is no fixed turnaround time. Unresolved questions can move a proposal to the following month.

### Stage 2 interface

- **Attribution.** Replace “powered by Open Web UI” with “LQAI version built on Open Web UI” and include a link so users can see the LQAI version.
- **Playbooks.** Keep the “not legal advice” notice.
- **Enhance.** Move Enhance from the main button bar to a menu. Show users the rewritten draft prompt for review before sending. All three members voting chose option C. This was the only formal vote.
- **Skill notes.** Keep “save skill work.”
- **Appearance.** Keep Light, Dark and Match system. Remove the four older options.
- **Right-hand panel.** Follow the remaining mini-PRD recommendations in general. Defer the question of what happens to content when the panel closes until the proposed amendment to ADR 0045 is clarified.

The [Stage 2 mini-PRD](https://github.com/LegalQuants/lq-ai/pull/873) and [proposed amendment to ADR 0045](https://github.com/LegalQuants/lq-ai/pull/874) are now part of the [consolidated interface review](https://github.com/LegalQuants/lq-ai/pull/877).

### Agent files in chat

The committee supported the direction of [proposed ADR 0047](https://github.com/LegalQuants/lq-ai/pull/876). The committee was asked to approve the agent file format. Formal approval will go through GitHub once the expanded review group is in place.

Under the proposal, one readable YAML file defines each agent. The harness creates an instance of the agent for each new conversation. Users can read LQAI’s system prompt in the repository. The model chooses which skills to load and which knowledge to search. An audit record for each turn captures the prompt, the skill used and estimated spend. Each edit to an agent file creates a new version.

The proposal shifts the product requirements from skills to agents and would supersede the plan-and-execute approach in ADR 0038. The feature would launch as experimental and off by default. Ordinary chat would remain available until agents are ready to take over.

### Word add-in direction

The committee agreed to build on the outside contributor’s work as the most advanced option available. It agreed on three answers to the contributor’s questions.

1. **Redlining.** Use the Word task pane.
2. **Version 1.0.** Let lawyers preview edits and apply approved edits as tracked changes. Include input from skills only if testing succeeds. Otherwise, defer it.
3. **Conversation history.** Keep history inside Word, separate from the main application, while the team works through data use, privacy and confidentiality questions.

Review the three pull requests submitted the day before the call and test the add-in in Word on both macOS and Windows before release. The two versions of Word differ materially. The work builds on the [Word redline contract](https://github.com/LegalQuants/lq-ai/pull/791) accepted on [November 22](../2026-11-22-weekly/notes.md) and covers the [redline library and Word adapter](https://github.com/LegalQuants/lq-ai/pull/878), [document-edits endpoint](https://github.com/LegalQuants/lq-ai/pull/879) and [Word chat integration](https://github.com/LegalQuants/lq-ai/pull/880).

These minutes are the canonical operational record for the review group expansion, the Stage 2 decisions and the Word add-in direction. No ADR was accepted at this call. ADR 0047 and the amendment to ADR 0045 will govern their respective design decisions if accepted.

**Publication check — 2026-12-19.** Committee review moved from PRs #873 and #874, both closed without merge, to PR #877. PRs #877 and #876 remained open. Word add-in PRs #878 (`81d5db7e`) and #879 (`fda3d078`) had merged. PR #880 remained open. These statuses were checked after the call.

## Review Group for ADRs and Mini-PRDs

The committee distinguished code review, which remains a maintainer responsibility, from review of the architecture and product documents discussed at weekly calls. The expanded group will include the committee members present. One new reviewer had been asked two weeks earlier and the other at the call. The group administrators agreed to add both members. Separately, three open issues will be assigned to the committee member who recently commented on them.

## Stage 2 Interface Redesign

Stage 1 changed the layout and added dark mode. Stage 2 covers every screen outside Labs. A side-by-side preview showed the chat view reduced from three rows to two. A collapsible right-hand panel displays more detail and can be hidden to focus on the content.

The earlier navigation opened up to four columns from left to right, leaving little space for each. The redesign uses rows across screens, with three-dot menus controlling how much information appears at once. Members saw potential for a more customizable Labs area. The presentation deck will be shared with the committee.

**Attribution and Playbooks.** The existing attribution showed the Open Web UI version but omitted the LQAI version. Members agreed on the revised wording and link without objection.

Members noted that anyone can run the publicly available application and that a playbook offers a starting position based on market practice. Readers might mistake it for advice. The committee kept the two-line notice in Playbooks. The question of why other screens lack a similar notice remains open. Members considered a banner on every screen too intrusive.

**Enhance.** The first live demonstration showed how Enhance expanded a short instruction into a fuller prompt that specified a role. Some members favoured removing the button to simplify the interface and questioned the continuing need for prompt enhancement. Others noted that its value depends on the model and that LQAI supports a range of models. A toggle was also suggested.

Members noted that several commercial legal AI products still offer prompt enhancement and that general-purpose assistants increasingly suggest follow-up prompts. Of the three options presented, all three voters chose the menu entry.

**Other settings.** “Save skill work” saves notes each time a skill runs and offered more functionality than members expected. The purpose of the four older appearance options was unclear. On the right-hand panel, members provisionally favoured the recommended option but asked for clarification of what closing the panel does to its contents. The question will return as a separate item.

## ADR 0047 — Agent Files in Chat

The committee saw the harness in the interface for the first time after an earlier console demonstration. A single YAML file specifies the agent’s name, title, description, model, skills, knowledge, optional matter, tools and starting prompt. Model tiers such as “local” or “smart” were envisaged but had yet to take effect.

In a multi-turn demonstration, an NDA comparison agent loaded the NDA snapshot skill when asked to compare two agreements. It answered a simple question directly without loading a skill. The model chose which skills and tools to use. Future tools could connect to a Jev (Typesafe) server, other MCP servers or APIs.

The team built the harness from scratch. Members discussed how attaching different skills to individual agents could help users customize LQAI. The team envisages a drag-and-drop editor for the final version. Without a system prompt, the application identified itself as the underlying model when asked who it was. The proposal makes the system prompt readable in the repository in keeping with the project’s commitment to transparency.

Open questions and unfinished work included pseudonymization, access to the conversation and Labs, shared knowledge bases across matters, sidebar placement and release timing. Members confirmed that sub-agents should have shell access and their own LQAI workspaces so that a wiki plugin, for example, has somewhere to save its wiki.

## Word Add-in

The committee thanked the outside contributor for the quality of the work and for following the project’s ADR process over an extended period. The contributor attended the LegalQuants meetup in San Francisco and contributed through GitHub without being a LegalQuants member. Membership is not a condition of contributing.

A short demonstration using the contributor’s code showed an instruction in the task pane producing a proposed redline. Selecting Apply inserted the edits as tracked changes. Redlining worked in the demonstration and was the only function tested so far.

A community member who drafted a separate PRD for Word editing had suggested using the contributor’s proposal instead. The contributor also maintains a separate Word add-in, and a link was to be shared.

Testing on macOS was in hand, and a volunteer offered to test on Windows, which many law firms use on their laptops. Work could begin in December. The committee planned to review the requests in detail and reply to the contributor that day.

## Action Items

*IDs match the private record. Individual owners are not published. These are follow-ups, not verified completion.*

- [ ] **D13-01:** Add the two further committee members to the GitHub review group for ADRs and mini-PRDs.
- [ ] **D13-02:** Assign the three open issues recently commented on by a committee member to that member.
- [ ] **D13-03:** Share the Stage 2 presentation deck with the committee.
- [ ] **D13-04:** Carry the Stage 2 decisions into the mini-PRD and implementation: attribution text; "not legal advice" notice retained; Enhance moved to a menu entry; "save skill work" retained; four older appearance options removed.
- [ ] **D13-05:** Clarify the right-hand-panel closing question in the ADR 0045 amendment and bring it back as a smaller item.
- [ ] **D13-06:** Highlight ADR 47 on GitHub for review and formal approval through the committee review group once it is in place.
- [ ] **D13-07:** Reply to the outside contributor the same day with the agreed answers to the three questions, post the recommendations, and review the submitted pull requests.
- [ ] **D13-08:** Test the Word add-in in Word on macOS and on Windows before release.
- [ ] **D13-09:** Invite the outside contributor to join the group.
- [ ] **D13-10:** Share the link to the contributor's own Word add-in.
- [ ] **D13-11:** Circulate December 13 minutes (internal and public) to the group (standing process item).

## Review, approval, and publication

The prior public-posting rule applies under the [transition clarification](../README.md#transition-clarification-2026-10-13). [lq-ai PR #721](https://github.com/LegalQuants/lq-ai/pull/721) remained open on 2026-12-19. The committee also opened a seven-day internal review.

- **Draft prepared:** December 13, 2026.
- **Internal circulation:** 2026-12-13 at 08:57:55 Pacific Standard Time in the LQAI Slack channel (internal and public versions).
- **Objection deadline:** 2026-12-20 at 08:57:55 Pacific Standard Time, seven days after circulation.
- **Approval date:** 2026-12-19 (confirmation recorded).
- **Approval basis and confirmation:** Joel Kaufmann confirmed that all attendees approved the public notes before the scheduled internal deadline. Committee members may still raise corrections or objections under the [review process](../README.md#review-and-publication-process).
- **Attendee-list publication review:** All attendees approved the list as part of the public notes, as confirmed by Joel Kaufmann on 2026-12-19.
- **GitHub publication (merged):** Pending merge
- **Objection-window close (prior rule):** Merge date + 7 days.
- **Status:** Approved for publication. The public objection window runs for seven days after merge.

These notes summarize the Zoom transcript. Statements about the interface, agent harness, add-in and third-party products reflect participants’ reports and demonstrations and were not independently verified. Corrections after publication are added as dated entries.

## ADR 0047 correction

**Correction (2026-12-24):** At its December 13, 2026 meeting, the committee accepted [ADR 0047 — Agent files in chat](https://github.com/LegalQuants/lq-ai/pull/876) by agreement, without a formal vote. Enhance was the only matter put to a formal vote.

This corrects the statements in “Key Outcomes” and “Agent files in chat” that the committee deferred approval to GitHub, and the statement following “Word add-in direction” that the committee accepted no ADR at the meeting.

For action item D13-06, the remaining task was to bring ADR 0047 to the GitHub review group. The reference to “formal approval” was incorrect. The committee had already accepted the ADR.

See the [corresponding decision-log correction](../../decisions/README.md#adr-0047-correction).
