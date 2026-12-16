# iGov Working Group Meeting - December 15, 2026

**Status:** Draft minutes

## Agenda

[Meeting agenda](https://github.com/openid/igov/wiki/2026%E2%80%9012%E2%80%9015%E2%80%90iGov%E2%80%90Agenda)

## Attendees

- Bjorn Hjelm (Chair)
- Tom Clancy (MITRE, Editor)
- Stas Mironov (Logius)
- Patrick Farry (RXM)

## Notes

### Opening, Note Well, and introductions

- (Patrick) Introduced himself as a new participant from RXM, a cloud-native and AI consultancy and training company. Described his interests in policy, governance, and security, and confirmed that he had signed the participation agreement.
- (Bjorn) Welcomed Patrick and explained that issues and pull requests are maintained in GitHub, with agendas and minutes in the repository wiki. Reviewed the Note Well, including the Code of Conduct, Antitrust Policy, and IPR Agreement.
- (Tom) Indicated that no changes to the circulated agenda were needed.

### Events and /.well-known/ conference preparation

- (Bjorn) Reviewed the purpose of the iGov presentation at the February 2027 /.well-known/ conference in London: introduce the working group's activities, highlight deployments and use cases, and re-engage with the UK government.
- (Bjorn) Was still preparing the presentation. Would share it through an iGov Google Drive if available, or his own Drive, and invite Tom and Stas to collaborate.
- (Bjorn) Asked Stas to add the slides presented at the previous meeting to a Netherlands use-case section in the shared presentation.
- (Stas) Agreed to add the slides once invited. Had no further related-profile or use-case update for this meeting.
- (Bjorn) Highlighted the expanded events list in the agenda and invited additional conferences relevant to iGov or particular regions. Emphasized the value of conversations with other participants outside formal conference sessions.

### Cryptographic agility and NIST engagement

- (Tom) Recommended approaching cryptographic agility in practical implementation terms and aligning with related work, including IPSIE. The challenge was not only selecting specification wording, but understanding the dependencies and milestones involved in government organizations and citizens moving to improved and post-quantum cryptography.
- (Bjorn) Agreed that NIST had an important role, but had not yet sent the proposed outreach. Was considering whether to address Andy alone or also Bill Fisher and Ryan, who were providing feedback to other working groups.
- (Bjorn) Wanted a clearer request than simply inviting NIST to a meeting. Suggested that requesting guidance might better express what iGov needed.
- (Tom) Suggested first considering where NIST was already providing active input, rather than duplicating those conversations.
- (Bjorn) Identified coordination across Foundation working groups as an unresolved challenge and did not consider a Slack channel alone sufficient. Would give further thought to the contacts, request, and engagement approach.

### PR #97: Review, approval, and merge

[PR #97: Create kramdown version of iGov OAuth 2.0 profile v10](https://github.com/openid/igov/pull/97), with [Issue #100: Sender-constraining consistency review](https://github.com/openid/igov/issues/100).

#### Review status and follow-up work

- (Tom) Had worked through the remaining review comments before the meeting. Some suggestions had been applied directly, others addressed through broader rewrites, and topics requiring further work captured in separate issues. Walked through the comment dispositions with Stas.
- (Stas) Had seen the resolution notifications but had not reviewed all of the latest edits before the call. Confirmed during the walkthrough that several older comments had already been addressed or could be disregarded.
- (Tom) Cautioned that the size and duration of the PR made it possible that agreed changes had been missed or overwritten by later edits. Recommended reviewing the merged document again rather than assuming every earlier agreement had been preserved.
- (Stas) Clarified that GitHub marking a comment as outdated can simply reflect a subsequent edit, rather than a merge conflict.
- (Bjorn) Emphasized the need to merge completed work so that subsequent PRs would not continue to be written against an older version of the document.

#### Technical points reviewed

- (Tom) Reviewed the handling of clients registering both sender-constraining methods. Had expanded the suggested wording to keep client authentication separate from sender constraining, including the combination of mTLS client authentication with DPoP sender-constrained tokens.
- (Stas) Was interested in seeing how those combinations would work in actual deployments.
- (Tom) Reported applying audience-injection-related changes, including clarifying where the audience-claim text permits a non-empty string or a non-empty array. Broader follow-up was captured in [Issue #105: Include RFC 10070 in profile](https://github.com/openid/igov/issues/105).
- (Stas) Recalled the previous agreement that documenting the applicable rules was appropriate where an implementation has such rules. Tom agreed that the wording associated with that review comment could remain as written.
- (Tom) Confirmed that another review topic had been moved to [Issue #103: jwks uri](https://github.com/openid/igov/issues/103).
- (Tom) Described further DPoP replay-resistance work as a broader question of the assurance obtained from individual controls relative to implementation effort and computational cost. Had captured the earlier discussion and Stas's concerns for continued work after the merge.
- (Tom) Was open to adopting FAPI approaches where appropriate, but wanted the cryptographic-agility work to account for government environments in which clients and servers change at different rates. This remained follow-up work rather than a reason to keep the entire PR open.

#### Approval and repository cleanup

- (Stas) Supported merging PR #97 and submitted his approval during the meeting.
- (Bjorn) Submitted his approval and confirmed that the PR could be merged.
- (Tom) Merged PR #97 during the meeting. Closed [PR #96: Typo corrections](https://github.com/openid/igov/pull/96) as superseded because its corrections were included in PR #97, and closed [Issue #100](https://github.com/openid/igov/issues/100) as completed.
- (Tom) Subsequently closed [Issue #92: Typos](https://github.com/openid/igov/issues/92), whose changes were also included in PR #97.
- (Stas) Confirmed that the repository-permissions problem had been resolved and that he could create issues and comments.

### Issue #99: Public-CA client-authentication certificates and FAPI follow-up

[Issue #99: Deprecation of TLS client authentication on public CAs](https://github.com/openid/igov/issues/99) and [FAPI Issue #892: Chrome Root Program clientAuth EKU transition](https://github.com/openid/fapi/issues/892).

- (Tom) Reported that the issue had been cross-posted to FAPI, but had not yet attracted a response there.
- (Tom) Explained the framing of the submission: the Chrome Root Program change was not a deprecation of mTLS or RFC 8705, but could complicate certificate availability and renewal for implementations. iGov's concern arose while planning mTLS client authentication, rather than from a claim of widespread deployment failures.
- (Tom) Suggested that FAPI deployments should check how their certificates are issued and plan for any required changes. The aim was to obtain practical guidance for both existing deployments and new implementations facing the same transition.
- (Bjorn) Agreed to email Nat that day to request discussion on the FAPI agenda and to raise the issue at the FAPI call on December 16.
- (Bjorn) Recommended recording working-group discussion and commitments as comments on the relevant GitHub issues, both for continuity and to simplify preparation of meeting notes.
- (Tom) Recorded in Issue #99 that Bjorn would bring the topic to FAPI that week.
- (Tom) Invited Stas or Tristan to supplement the FAPI discussion with the Dutch perspective.
- (Stas) Offered to prepare a short summary of the Dutch discussion, noting that Tristan had already condensed much of it when attending an earlier iGov meeting.

### Algorithm restrictions and post-quantum transition

[Issue #79: Algorithm restrictions and existing integrations](https://github.com/openid/igov/issues/79) and [Issue #101: Update post-quantum optionality](https://github.com/openid/igov/issues/101).

- (Tom) Recalled that Issue #79 concerned the impact of excluding RS256 on existing integrations. Raised reports of concerns about P-256 and provider deprecation as evidence that the wider algorithm discussion was continuing to change.
- (Bjorn) Described the P-256 discussion as spanning multiple organizations and customer conversations, with considerable uncertainty and confusion. Favored keeping the issue open and coordinating across working groups rather than trying to resolve the wider question in this meeting.
- (Bjorn) Considered the broader migration challenge increasingly important relative to the earlier backward-compatibility concern. Reported that DCP was considering P-384, and contrasted immediate cutover approaches with work elsewhere on transition mechanisms.
- (Tom) Summarized the need to understand iGov's role in the broader transition to post-quantum cryptography and identify the most appropriate external work to follow. No new algorithm selection or migration policy was agreed during this discussion.

### Issue #98: Begin the OpenID Connect profile update

[Issue #98: Update OpenID Connect profile](https://github.com/openid/igov/issues/98).

- (Tom) Asked whether the next priority should be another OAuth cleanup pass or beginning the OpenID Connect update, given that important OAuth issues remained and the cryptographic work required broader coordination.
- (Bjorn) Recommended starting the OpenID Connect profile update. Linked the need to the Foundation's SAML-to-OIDC migration discussions, which he described as being driven in part by PQC readiness.
- (Bjorn) Confirmed agreement to begin revising the OpenID Connect profile and asked Tom to record that agreement in Issue #98.
- (Bjorn) Agreed to email the iGov mailing list to highlight the work and invite contributions and participation.
- (Tom) Recorded the agreement and the mailing-list outreach action in Issue #98.

### Continuing OAuth review and work between meetings

- (Tom) Would continue reviewing outstanding issues and the merged OAuth text, including possible gaps in changes previously made by Kelley. Would identify missing work and issues that appeared ready for closure.
- (Bjorn) Asked how proposed changes and requests for action would be brought to participants' attention between meetings. Recommended using PRs with named reviewers for changes that were ready for review.
- (Tom) Would create PRs for straightforward changes and bring proposed issue closures to the next working-group discussion where review was needed.

### 2027 meeting schedule and adjournment

- (Bjorn) Confirmed support for increasing the meeting frequency, initially described as twice monthly. Stas indicated that the increased frequency was acceptable.
- (Tom) Asked whether the recurrence would be every two weeks or fixed weeks of the month.
- (Bjorn) Favored an every-other-week pattern and explained that the group could select its schedule, while avoiding conflicts with other working groups. Reported no conflicting working-group meeting in the existing Tuesday time slot.
- (Bjorn) Confirmed the next meetings for Tuesday, January 5, 2027, and Tuesday, January 19, 2027. Would ask Mike to update the calendar to reflect the increased frequency.
- (Bjorn) Thanked participants, encouraged Patrick's continued involvement, and closed the meeting with holiday wishes.

## Action Items

### Follow-up actions

- (Bjorn) Prepare and share the /.well-known/ presentation, and invite Tom and Stas to collaborate. **Assignee: Bjorn Hjelm.**
- (Stas) Add the Dutch use-case slides to the shared conference presentation once access is available. **Assignee: Stas Mironov.**
- (Bjorn) Continue refining the NIST engagement approach, including the appropriate contacts, the specific guidance to request, and coordination with existing working-group discussions. **Assignee: Bjorn Hjelm.**
- (Bjorn) Email Nat to request discussion of FAPI Issue #892 and raise the client-authentication certificate concern at the FAPI call. **Assignee: Bjorn Hjelm. Target: Email on December 15; FAPI discussion on December 16, 2026.**
- (Stas) Prepare a short summary of the Dutch discussion to support the FAPI follow-up on the certificate issue. **Assignee: Stas Mironov.**
- (Bjorn) Announce the OpenID Connect profile revision on the iGov mailing list and invite contributors and participants. **Assignee: Bjorn Hjelm.**
- (Tom) Review the merged OAuth text and outstanding issues for missing or overwritten changes, including earlier work by Kelley; prepare focused PRs and bring proposed issue closures back to the working group as needed. **Assignee: Tom Clancy.**
- (Bjorn) Ask Mike to update the meeting calendar for the increased frequency, beginning with January 5 and January 19, 2027, and reflect the preferred every-other-week pattern. **Assignee: Bjorn Hjelm.**

### Completed during the meeting

- (Tom) Record Bjorn's planned FAPI follow-up in iGov Issue #99. **Assignee: Tom Clancy. Status: Completed.**
- (Tom) Record the agreement to begin the OpenID Connect profile revision and Bjorn's contributor-outreach action in Issue #98. **Assignee: Tom Clancy. Status: Completed.**