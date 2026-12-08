# iGov Working Group Meeting - December 8, 2026

**Status:** Draft minutes

## Agenda

[Meeting agenda](https://github.com/openid/igov/wiki/2026%E2%80%9012%E2%80%9008%E2%80%90iGov%E2%80%90Agenda)

## Attendees

- Bjorn Hjelm (Yubico, Chair)
- Tom Clancy (MITRE)
- Stas Mironov (Logius)
- Ashmita Chakraborty (Independent)

## Notes

### Opening and agenda

- (Bjorn) Opened the meeting, referred participants to the Note Well, and invited additions to the agenda. No additional topics were raised.

### /.well-known/ conference preparation

- (Bjorn) Would prepare an initial presentation draft for the February 4, 2027, /.well-known/ conference in London, place it on Google Drive, and share it for collaborative editing later that day.
- (Stas) Had prepared draft slides on Dutch public-sector use cases and presented them during the meeting. Confirmed plans to attend the conference.
- (Bjorn) Suggested that Stas could present the Dutch material on stage. Stas was open to participating but considered the slides to need further development.
- (Bjorn) Explained that the presentation's objective was to increase awareness of and interest in iGov. The original plan emphasized existing deployments, but prospective use cases could also work, depending on the available material and its value to the audience.
- (Tom) Identified a need to involve Giuseppe in the presentation discussion to contribute an existing-deployment perspective. Bjorn agreed.

### Dutch public-sector use cases

- (Stas) Presented four initiatives at different stages of adoption. Emphasized that the slides were draft interpretations based on discussions with the organizations and in Dutch profile meetings, rather than confirmed implementation descriptions.

#### Police modernization

- (Stas) Described the police's interest in using the Dutch profile as a target while moving toward a more token-based architecture. The work involved identity-provider and gateway considerations; profile implementation was not yet in place.
- (Tom) Asked about the current identity solution and plans to adopt both OpenID Connect and OAuth.
- (Stas) Confirmed interest in both protocols but was uncertain about the current product configuration. Suggested that Tristan could provide more detail and might contribute to the London presentation if able to attend.

#### Business portal and API connectivity

- (Stas) Described plans for a business counterpart to the existing citizen government portal. One intended use of the Dutch OAuth profile was to connect business software, such as accounting applications, to backend messaging services using access tokens.
- (Stas) Reported that the portal was still in the architecture phase, with implementation activity potentially emerging later in 2027 or in 2028.
- (Stas) Also described a separate Dutch standard for government API connections using mTLS and the authorization code flow, outside the Dutch OAuth profile. Both the portal and police discussions had raised interest in using standard OAuth mechanisms instead of a locally defined variant, potentially requiring token exchange.

#### Citizen-controlled data sharing

- (Stas) Introduced an early-stage initiative referred to as GBO, focused on data minimization and citizen-controlled access to information. An example was allowing a mortgage lender to obtain selected information through an OpenID Connect flow with consent, instead of scraping government portals.
- (Stas) Described possible connections to wallet infrastructure and small services that bridge citizens and data sources, including municipal and European datasets. Examples included sharing diploma information, enabling cross-border government services, and supplying information to mortgage providers. The role of delegation depended on the particular use case.
- (Stas) Had previously engaged with the initiative mainly about GraphQL and had now been asked about OAuth. Planned a further discussion before Christmas to learn more.

#### Dutch wallet

- (Stas) Described the Dutch wallet work in the broader European interoperability effort. Unlike the other examples, implementation was already underway, although the work centered on verifiable credentials rather than direct adoption of the OAuth profile.
- (Stas) Was considering the relationship between the High Assurance Interoperability Profile, additional European requirements, and the Dutch profile, but had not yet completed a detailed assessment.

### Translating use cases into profile requirements

- (Bjorn) Suggested that the data-sharing examples could reuse the eKYC/Identity Assurance work for sharing identity attributes. Also identified verifiable credentials and selective-disclosure tokens as alternative approaches.
- (Stas) Indicated that selective-disclosure tokens were among the approaches being considered.
- (Bjorn) Asked whether government use cases might require a profile for credential presentation and issuance, or whether existing DCP work was sufficient. Cited payment-related work in FIDO as an example of use-case-specific requirements, while emphasizing that a need for a government profile had not yet been established.
- (Tom) Contrasted the US focus on state driver's licenses with the dedicated European wallet specification effort and asked what additional requirements an iGov profile would contribute beyond existing specifications.
- (Tom) Proposed translating business use cases into architectural dimensions that could drive profile requirements: public versus confidential clients, mobile applications and single-page applications, server-side data aggregation, and key-protection capabilities. Used the contrast between mortgage-data aggregation and mobile messaging to illustrate how architecture affects required options and constraints.

### Cryptographic agility and post-quantum coordination

Related work: [IPSIE cryptographic-agility discussion](https://lists.openid.net/pipermail/openid-specs-ipsie/Week-of-Mon-20261130/000206.html) and [Issue #101: Update post-quantum optionality](https://github.com/openid/igov/issues/101).

- (Tom) Highlighted Aaron Parecki's interest in a focused IPSIE effort to define cryptographic-agility requirements for profiles. Favored coordinating with a broader effort rather than developing an independent iGov cryptographic-agility specification. 
- (Tom) Asked how iGov should participate: consolidate its requirements and observations, attend related meetings and report back, or follow the external work and incorporate relevant results into the profile.
- (Bjorn) Reported Foundation-wide attention to PQC migration and pointed to the public mailing-list discussion linked from the agenda. Identified the OpenID Foundation Slack channel `#interest-group-pqc-readiness` as open to participants.
- (Bjorn) Suggested using GitHub issues to retain relevant discussion links and adding a `PQC` label to related existing issues. Described the broader Foundation effort as involving smaller groups across working-group boundaries, rather than necessarily having a single lead working group.
- (Tom) Agreed to label the existing issues associated with the broader cryptographic-agility work. Reaffirmed this work, alongside the public-CA/client-authentication concern, as a priority after stabilizing the Markdown profile.

#### Algorithm recommendations and SAML migration

- (Tom) Noted the draft algorithm-recommendation work being discussed by Mike Jones and John Bradley. Described his reading of the wider discussions as showing broad support for deprecating elliptic-curve algorithms, including choices previously favored by the group. This was a report on external discussions, not an adopted change to iGov's algorithm requirements. https://www.ietf.org/archive/id/draft-jones-jose-update-alg-recommendations-00.html
- (Stas) Observed that such changes would affect many projects.
- (Bjorn) Connected interest in SAML-to-OpenID Connect migration with PQC readiness, expressing the view that SAML would not be enhanced to support PQC. Pointed to a separate SAML-to-OIDC readiness Slack discussion.
- (Tom) Recalled a draft interoperability approach for preparing SAML deployments to make a later move to OpenID Connect smoother, and joined the related Slack channel during the meeting. [repo](https://github.com/[mcguinness/connect-saml-profiles](https://github.com/mcguinness/connect-saml-profiles/tree/main)/tree/main)

### Agentic AI

- (Tom) Considered further learning necessary before defining how agentic AI should be incorporated into iGov's use cases. Welcomed the discussion of concrete government needs without assuming that AI was the driver for every use case.

### NIST liaison

- (Bjorn) Confirmed that the earlier action to identify a NIST contact remained outstanding and would work on it before the next meeting.

### PR #97: Review scope and remaining work

[PR #97: Create kramdown version of iGov OAuth 2.0 profile v10](https://github.com/openid/igov/pull/97), with [Issue #100: Sender-constraining consistency review](https://github.com/openid/igov/issues/100).

- (Tom) Had made limited additional progress since the previous meeting. Proposed reviewing Stas's comments to retain those concerning the Markdown conversion and DPoP, mTLS, PKCE, and related mechanisms, while moving other topics into separate issues.
- (Stas) Had already created some separate issues and resolved the corresponding out-of-scope comments, but had not completed the cleanup. Agreed that Tom should continue the review and separation of work.
- (Tom) Undertook to work through the comments and issue separation before the December 15 meeting.
- (Stas) Offered to respond to follow-up questions through GitHub. Explained that GitHub and email were more reliable ways to reach him than Slack, although he would try to monitor Slack more regularly.

### Issue #99: Public-CA certificates and mTLS client authentication

[Issue #99: Deprecation of TLS client authentication on public CAs](https://github.com/openid/igov/issues/99) and [Draft EKU issue for FAPI](https://github.com/openid/igov/wiki/Draft-EKU-issue-for-FAPI).

- (Tom) Had drafted, but not yet submitted, the FAPI issue about public-CA client-authentication certificate changes, particularly those associated with the Chrome Root Program. Wanted to explain the concern without implying that widespread failures had already been observed.
- (Tom) Suggested that the immediate request to FAPI should focus on implementation or deployment guidance, rather than presume a specification change. Shared the proposed issue text through a temporary page in the iGov wiki.
- (Stas) Observed that the linked deployment advice appeared to have last been updated about five years earlier. Suggested that this could explain the absence of the newer certificate issue and supported asking FAPI where the guidance should be maintained.
- (Tom) Agreed that a more actively maintained guidance location could be appropriate. Asked what evidence of affected deployments iGov could provide and who could answer follow-up questions about exposure.
- (Stas) Clarified that Tristan had originally raised the concern after reading about the certificate changes. The discussion was anticipatory rather than a report of a known broken implementation, although the relevant client-authentication approach was used in the Dutch context.
- (Stas) Noted that some deployments might be able to change their approach, mentioning DPoP as an option already present in the profile. No specific migration path or replacement for mTLS client authentication was agreed.
- (Stas) Explained the potential renewal problem: an implementer could obtain a replacement certificate without the client-authentication extended key usage (EKU), then encounter a failure that would be difficult to diagnose without awareness of the issuance change.
- (Tom) Summarized the agreed framing as an implementation-planning concern affecting parties adopting sender-constrained tokens and client authentication, rather than evidence that existing deployments were already blocked by failures.
- (Stas) Cited an SSL.com notice and a March 2027 deadline as indications that the changes were recent and forward-looking.
- (Tom) Agreed to revise and submit the FAPI issue using that framing. Would retain the draft wiki page during preparation and clean it up after posting the issue.

### Next meeting and 2027 schedule

- (Tom) Considered Issue #101 to have been covered by the broader cryptographic-agility discussion. Reminded the group that the 2027 meeting cadence needed to be settled at the next meeting.
- (Bjorn) Said the group appeared to favor meeting every other week, but a decision was still needed. Confirmed that the group would meet again the following week, on Tuesday, December 15, 2026, and closed the meeting.

## Action Items

- (Bjorn) Prepare the initial /.well-known/ presentation, place it on Google Drive, and share it for collaborative editing. **Assignee: Bjorn Hjelm. Target: December 8, 2026.**
- (Tom) Involve Giuseppe in the conference-presentation discussion to contribute an existing-deployment perspective. **Assignee: Tom Clancy.**
- (Stas) Continue the discussion with the GBO initiative to clarify its data-sharing and OAuth use cases. **Assignee: Stas Mironov. Timing: Before Christmas.**
- (Tom) Apply a `PQC` label to existing issues related to post-quantum readiness and cryptographic agility. **Assignee: Tom Clancy.**
- (Bjorn) Follow up on identifying an appropriate NIST contact for the cryptography and PQC discussion. **Assignee: Bjorn Hjelm. Target: December 15, 2026.**
- (Tom) Review the outstanding PR #97 comments, address the in-scope work, and move remaining out-of-scope topics into separate issues. **Assignee: Tom Clancy, with review support from Stas Mironov. Target: December 15, 2026.**
- (Tom) Revise and submit the FAPI issue linked to iGov Issue #99, distinguishing prospective deployment and renewal risks from observed failures. Clean up the temporary wiki draft after submission. **Assignee: Tom Clancy.**
- (Bjorn) Settle the 2027 meeting cadence at the next meeting, including the proposed every-other-week schedule. **Assignee: Working group. Target: December 15, 2026.**