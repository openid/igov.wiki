# iGov Working Group Meeting - December 1, 2026

**Status:** Draft minutes

## Agenda

[Meeting agenda](https://github.com/openid/igov/wiki/2026%E2%80%9012%E2%80%9001%E2%80%90iGov%E2%80%90Agenda)

## Attendees

- Bjorn Hjelm (Chair)
- Tom Clancy (MITRE; facilitated the meeting)
- Stas Mironov
- Ashmita Chakraborty
- Tristan Smits

## Notes

### Opening, Note Well, and previous minutes

- (Tom) Called the meeting to order with Bjorn's agreement and brought up the Note Well. Invited review of the agenda and the November 17 minutes, including corrections to the discussion summary or action assignments.
- (Stas) Indicated that the agenda and previous action assignments were acceptable. No corrections were raised during this review.
- (Tom) Welcomed Tristan to the working group.

### /.well-known/ conference

- (Bjorn) Reported that the iGov presentation proposal for the February 4, 2027, /.well-known/ conference in London had been accepted. The proposed presentation would show how iGov is being used, with a slide per country, and provide an opportunity to engage with the UK government about collaboration.
- (Bjorn) Had asked about the slide deadline; the deadline was not confirmed during the meeting.
- (Tom) Offered to work with Bjorn on the presentation.

### Meeting schedule and 2027 cadence

- (Tom) Confirmed that the additional December meetings had been added. The remaining meetings for 2026 were December 8 and December 15.
- (Bjorn) Proposed moving from monthly meetings to every other week in 2027 to maintain continuity and make progress. Asked the group to reach a decision by December 15.
- (Stas) Considered an every-other-week schedule workable.
- (Tom) Supported trying the increased frequency, while noting that finding time for work between meetings was the greater constraint. The 2027 schedule remained undecided.

### Dutch public-sector initiatives and use cases

- (Tristan) Described the Dutch government's OAuth profile, derived from iGov, as a useful common target for discussions about token use within his organization. Emphasized that the organization was not yet compliant, but that the standard helped establish a shared direction.
- (Stas) Explained that most available Dutch examples would concern use cases and planned adoption rather than completed implementations. The Dutch group remained active, and he was assembling a more concrete contribution for presentation at the December 8 meeting.
- (Stas) Asked about contacts for other national profiles, including Italy and Australia. Outreach through Heiko had not produced current Australian profile contacts, although Heiko continued to follow the work and might provide comments.
- (Tom) Suggested returning attention to use cases after stabilizing the current OAuth changes, while allowing the wider group to review the revised profile.

### Agentic AI and cryptographic agility

- (Tom) Noted that agentic AI could affect protocol requirements and proposed discussing its relevance to iGov through the use-case work at the next meeting. The extent of iGov's involvement remained open.
- (Tom) Identified cryptographic agility as a priority after merging the Markdown work: cryptographic choices should be able to evolve without requiring changes to the rest of the protocol implementation.
- (Tom) Reported that an ML-KEM-related RFC and associated IANA identifiers were available to replace the draft references. Proposed revisiting the post-quantum text and cryptographic requirements across mTLS, DPoP, and `private_key_jwt`, as follow-up work associated with [Issue #101: Update post-quantum optionality](https://github.com/openid/igov/issues/101).

### PR #97: Markdown conversion and OAuth corrections

[PR #97: Create kramdown version of iGov OAuth 2.0 profile v10](https://github.com/openid/igov/pull/97) and [Issue #100: Sender-constraining consistency review](https://github.com/openid/igov/issues/100)

- (Tom) Explained that the XML-to-Markdown conversion had expanded into substantive corrections to DPoP, mTLS, PKCE, keys, and confirmation processing across the client, authorization-server, and protected-resource sections.
- (Stas) Reported that the review supported most of the corrections but had identified a mixture of remaining problems, newly introduced issues, and broader suggestions. Some comments belonged in separate issues rather than in the conversion PR.

#### Repository access and review comments

- (Stas) Reported difficulties creating PRs and resolving his own review comments, and asked for his GitHub permissions to be checked. Some comments had initially been placed against the HTML and were subsequently recreated against the Markdown source.
- (Bjorn) Requested Stas's GitHub handle and agreed to follow up on the repository permissions.

#### TLS guidance, audience handling, and formatting

- (Stas) Suggested referencing IANA cipher-suite recommendations rather than maintaining the same guidance within the profile. Also emphasized that requirements and recommendations needed to be sufficiently explicit to support testing.
- (Tom) Agreed that the registry-based approach aligned with the intended cryptographic-agility work and undertook to prepare the changes.
- (Stas) Raised newer JWT guidance addressing audience injection and proposed tightening the audience claim to a string rather than an array, drawing on the cited guidance and FAPI wording. Also identified whitespace problems affecting HTML rendering and supplied corrections in the Markdown review.
- (Tom) Noted that the updated JWT references and related wording might need consistent changes in multiple places, rather than a single local edit.

#### DPoP replay prevention and testability

- (Stas) Questioned whether the proposed mandatory replay-prevention requirements were too burdensome given the existing DPoP controls and short issued-at acceptance window. Discussed allowing alternative mechanisms and potentially treating authorization-server and resource-server requirements differently. Emphasized that this required a working-group decision rather than an editorial change.
- (Tom) Was open to considering the alternatives. The question remained open for further review, with possible resolution at the December 8 meeting.
- (Stas) Separately questioned how a validator-policy requirement could be documented and tested.
- (Tom) Explained that acceptance behavior could be checked against the implementation's stated token-acceptance time policy.
- (Stas) Accepted that explanation and indicated that the corresponding testability comment could be resolved.

#### DPoP key reuse and refresh behavior

- (Stas) Raised concerns that the wording on rejecting previously used keys could disrupt otherwise compatible implementations. Questioned the additional security benefit and was still developing a suggested revision.
- (Tom) Discussed the balance between security benefit and implementation burden, noting that agent-assisted exploitation could affect risk assessments. A less restrictive `SHOULD NOT` formulation was discussed, but no final wording was agreed.
- (Stas) Proposed clarifying DPoP key handling during refresh, including the circumstances in which a client may use a different key and how newly issued access tokens are bound to the key accompanying the request.
- (Tom) Agreed that the refresh clarification made sense.

### Other pull requests

- (Tom) Confirmed that the corrections in [PR #96: Typo corrections](https://github.com/openid/igov/pull/96) were included in the current Markdown update. PR #96 could therefore be closed as superseded once PR #97 was merged.
- (Tom) Confirmed that [PR #95: README update for OAuth 2.0 ID2 approval](https://github.com/openid/igov/pull/95) had been approved and merged. The README would continue to be updated as the work progressed.

### Issue #79: Algorithm restrictions, interoperability, and migration

[Issue #79: Algorithm restrictions and existing integrations](https://github.com/openid/igov/issues/79)

- (Tom) Reviewed the compatibility concern arising from widespread RS256 use. Noted that the group did not yet have a way to assess the actual deployment impact of excluding it.
- (Tom) Framed the problem as one of both security and sufficiently precise algorithm requirements. Argued that proposals to retain RSA support should identify the exact registered JOSE algorithms and interoperability requirements needed, rather than require iGov to define missing algorithm details within the profile.
- (Stas) Agreed with the need for precise requirements and asked whether iGov could also provide a migration path, as raised in Bjorn's issue comment.
- (Bjorn) Supported the direction of the discussion and noted that other working groups were addressing similar questions. No final RS256 compatibility or migration policy was agreed.
- (Tom) Referred to NIST post-quantum guidance when cautioning that increasing RSA key sizes was not a long-term migration strategy.
- (Bjorn) Proposed involving NIST cryptography expertise and agreed to contact NIST to identify an appropriate participant.

### Issue #99: Public-CA certificates and mTLS client authentication

[Issue #99: Deprecation of TLS client authentication on public CAs](https://github.com/openid/igov/issues/99)

- (Stas) Asked whether the concern had been discussed with other working groups and invited Tristan, who had originally raised it, to explain the Dutch profile's exposure.
- (Tristan) Explained that the Dutch profile's mTLS client-authentication approach depended on certificates issued with the client-authentication extended key usage (EKU). Changes to public-CA issuance could leave deployments without suitable certificates, with certificate validation then preventing their use for client authentication.
- (Tristan) Suggested explicit guidance on certificate sources that continue to support client authentication, including private-CA options. Also raised DPoP-based approaches as a possible alternative direction; no replacement for mTLS client authentication was agreed.
- (Stas) Clarified that the relevant Dutch text was in the editors' version, and was unsure whether it had been published. Considered the concern potentially relevant to other profiles and countries, not just the Dutch deployment context.
- (Tom) Proposed escalating the issue to the FAPI working group to obtain broader expertise.
- (Bjorn) Supported that approach and asked Tom to open a FAPI issue referencing iGov Issue #99.
- (Tom) Accepted the action to open the FAPI issue.
- (Bjorn) Asked Tom to notify him when the issue was opened so that he could bring it to Nat's attention.

### Priorities and next meeting

- (Tom) Emphasized completing and merging PR #97 before opening further substantial changes, to reduce the risk of conflicting edits. Would review Stas's comments and follow up on questions between meetings.
- (Stas) Recommended using GitHub for follow-up, where he could respond promptly. Would clean up the review, resolve comments as permissions allowed, and move out-of-scope topics into separate issues.
- (Tom) Confirmed the next meeting for Tuesday, December 8, 2026. The meeting concluded after confirming the follow-up work.

## Action Items

- (Bjorn) Follow up on Stas's GitHub repository permissions using the handle supplied during the meeting. **Assignee: Bjorn Hjelm.**
- (Stas) Prepare and present the Dutch public-sector use-case update at the December 8 meeting, distinguishing planned adoption from implemented deployments. **Assignee: Stas Mironov.**
- (Tom) Prepare proposed TLS guidance changes using the IANA-based approach discussed in the review. **Assignee: Tom Clancy.**
- (Tom) Review and address the outstanding PR #97 comments, coordinating with Stas on questions and the work needed before merge. **Assignee: Tom Clancy, with review support from Stas Mironov.**
- (Stas) Clean up the PR #97 review, resolve mistaken or superseded comments when permissions permit, and open separate issues for topics outside the PR's scope. **Assignee: Stas Mironov.**
- (Bjorn) Contact NIST to identify appropriate NIST cryptography/PQC participation in the algorithm and migration discussion. **Assignee: Bjorn Hjelm.**
- (Tom) Open a FAPI issue on the public-CA/client-authentication certificate concern, reference iGov Issue #99, and notify Bjorn. **Assignee: Tom Clancy.**
- (Bjorn) Bring the new FAPI issue to Nat's attention after Tom opens it. **Assignee: Bjorn Hjelm.**

### Continuing work and pending decisions

- (Tom) Work with Bjorn on the accepted /.well-known/ presentation. **Assignees: Bjorn Hjelm and Tom Clancy.** The slide deadline remained to be confirmed.
- (Stas) Revisit the unresolved DPoP replay-prevention requirements, with the aim of further discussion at the December 8 meeting. **Working-group decision pending; no separate individual action owner assigned.**
- (Bjorn) Decide the 2027 meeting cadence by December 15. **Assignee: Working group agenda.**
- (Tom) Close PR #96 as superseded after PR #97 is merged. **Assignee: Not explicitly assigned during the meeting.**
- (Tom) Return to the post-quantum and broader cryptographic-agility updates after the current Markdown work. **Assignee: Working group agenda.**