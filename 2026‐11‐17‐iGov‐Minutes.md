# iGov Working Group Meeting - November 17, 2026

**Status:** Draft minutes

## Agenda

[Meeting agenda](https://github.com/openid/igov/wiki/2026%E2%80%9011%E2%80%9017%E2%80%90iGov%E2%80%90Agenda)

Meeting administration; events; related profile activity; external organizations and liaisons; pull requests; issues; other business; adjournment.

## Attendees

- Bjorn Hjelm (Chair)
- Tom Clancy (MITRE)
- Stas Mironov (Logius)

## Notes

### Opening, Note Well, and agenda

- (Bjorn) Called the meeting to order and reminded participants of the OpenID Foundation IPR policy, contribution agreement, and expectations for conduct.
- (Bjorn) Asked for additions to the agenda, including specific pull requests or issues. No additions were raised before proceeding to events.

### Events and workshop reports

- (Bjorn) Mentioned IETF activity in San Francisco and the February OpenID Foundation event in London. Registration information for the London event had already been circulated.
- (Tom) Reported that agentic AI dominated presentations and demonstrations at Identiverse DC. Highlighted Capital One’s passkey adoption presentation, particularly improvements to the FIDO enrollment flow and onboarding.
- (Bjorn) Observed similar agentic-AI and passkey themes at Authenticate. Reported that the November 2 OpenID Foundation workshop included an iGov update and other working-group reports; presentation slides were expected to be posted on the Foundation website.

### Agentic AI and iGov use cases

- (Tom) Suggested considering how iGov should recognize or enable agents while protecting government services. Reported on an Identiverse presentation covering the NIST agentic-AI identity and authorization project and its recently released design tenets. Proposed examining iGov’s work in that context.
- (Bjorn) Asked Tom to open a GitHub issue to track the topic, reference the presentation and NIST project, and create an AI label. Offered to help locate the project link if needed.
- (Tom) Agreed that this belongs in the use-case work. The group’s recent effort had focused on the OAuth profile, but the use cases would need renewed attention.
- (Bjorn) Noted that emerging approaches to agent authorization continue to build on OAuth and mechanisms such as DPoP. Viewed this as an evolution of existing standards rather than a wholly separate framework, so the current OAuth work remains relevant.

### /.well-known/ conference and public-sector implementation feedback

- (Bjorn) Had submitted an iGov presentation proposal for the February 4, 2027, /.well-known/ conference in London, but had not yet checked acceptance. Proposed showing country-by-country examples of iGov deployment, potentially one slide per country, to increase awareness of actual use and develop connections with UK government initiatives.
- (Stas) Confirmed plans to attend. A Dutch police colleague was also interested, but needed help with the cost of attendance.
- (Bjorn) Explained that a free-ticket request option was available and could be relevant to a public-sector participant. Offered to help locate the request information.
- (Stas) Would investigate the ticket option and pass the information to the colleague. Clarified that the police work was not yet an implementation: the profile was helping parties agree on a target and plan improvements over several years.
- (Bjorn) Welcomed proposed use cases as well as production experience. Feedback on intended use, implementation challenges, gaps, and new use cases could all inform changes to the profile.
- (Stas) Offered to assemble an overview of Dutch public-sector initiatives, including those still in design, share it by email, and present it at a future meeting when ready.

### OAuth profile PR: Markdown conversion and DPoP/mTLS corrections

- (Tom) Explained that the Markdown-conversion PR had expanded substantially after Stas’s review exposed problems in the DPoP text. The changes now included substantive corrections across discovery, registration, proof of possession, and certificate handling. An issue had also been updated to reflect this broader scope. The intention was to finish this PR and then return to separate PRs for individual topics.
- (Tom) Described separating DPoP use in the authorization code flow, access-token binding, and proof validation. The earlier text had mixed up the roles of key-thumbprint values, `jti`, and `ath`, including requirements belonging in authorization-server versus resource-server contexts.
- (Tom) Identified a missing refresh-token grant type and confusion between PKCE checks and proof-of-possession checks. The revisions also addressed references and metadata placed in the wrong profile or pointing to the wrong specification.
- (Tom) Described more explicit, observable single-use proof enforcement for replay prevention. The aim was to place requirements on the appropriate server behavior rather than impose an excessive blanket requirement on every participant.
- (Tom) Reported clarifications to nonce handling, optional DPoP binding of confidential-client refresh tokens, and where different keys are required or reuse of a key is permitted.
- (Tom) Reported removing language that could imply support for both mTLS and DPoP was mandatory when they were intended as alternatives for sender constraining. Also identified confusion between client authentication using `private_key_jwt` or mTLS and token-binding requirements.
- (Tom) Explained the correction to token terminology: mTLS-bound tokens still use the `Bearer` token type. Earlier editing had removed some uses of “bearer” too broadly. Confirmation-claim requirements had also been tightened.
- (Stas) Would review the recent commits offline. Agreed to coordinate with Tom on the DPoP/mTLS rewrite before the next working-group meeting, with the aim of getting the Markdown work ready to merge.

### PAR and RAR

- (Tom) Noted that PAR had not been incorporated into the profile, but the current changes should not inadvertently prevent its use. Also identified RAR as a future topic for the agentic-AI work.
- (Bjorn) Asked about the use cases for PAR. Was more familiar with RAR through the Grant Management work, where it supports tailored authorization and the management or revocation of that authorization.
- (Stas) Reviewed the Dutch profile’s reasons for using PAR: accommodating larger authorization requests and fine-grained permissions; keeping sensitive request information out of the browser/front channel; authenticating the client earlier; and protecting request integrity and authenticity.
- (Stas) Summarized the motivation as avoiding sensitive information in front-channel requests. The discussion identified reasons to consider PAR, but did not establish a new iGov requirement.

### Cryptography, TLS, and reconciliation of earlier changes

- (Tom) Reported tightening the TLS language, including the circumstances in which TLS 1.2 is allowed, while retaining certificate-validation requirements.
- (Tom) Described replacing broad algorithm terminology, including the earlier use of EdDSA, with precise JOSE `alg` values. The backward-compatibility text was also clarified so that absence of an explicit prohibition would not imply that an algorithm was approved.
- (Tom) Reported removing redundant client-ID/client-type language given the profile’s confidential-client scope, and correcting a metadata reference from OpenID Connect Core to Discovery.
- (Tom) Was reconciling the XML version brought into GitHub with earlier PR history, including a conflicted PR, to determine which changes had landed elsewhere and which still needed attention. Some were addressed by the current DPoP/mTLS rewrite.
- (Stas) Recalled that earlier restructuring had put client-authentication requirements into a clearer order.
- (Tom) Had deferred the post-quantum update. Reported that a published RFC could replace the ML-KEM-related draft reference and that associated text would also need updating in a subsequent change.

### RS256 and backward compatibility

- (Tom) Asked whether the working group had previously agreed to restore RS256 for backward compatibility following Matt Topper’s request. Could not find a clear record of the resolution.
- (Stas) Remembered discussion of FAPI and concerns about compatibility with existing identity providers, but could not confirm the outcome. Suggested checking the earlier PR and issue history.
- (Tom) Raised security, FAPI-alignment, and interoperability concerns, including how RSA choices would fit the draft’s use of fully specified JOSE algorithm identifiers. Proposed leaving RS256 out of the working draft for now while keeping the issue open.
- (Bjorn) Asked that NIST guidance be considered as an input to a government profile’s decision, rather than relying solely on FAPI’s treatment. Recommended returning the issue to future agendas until it is resolved.
- (Tom) Agreed that further work was needed. No final resolution of the RS256 compatibility policy was reached during the meeting.

### Certificate client-authentication changes

- (Stas) Raised the issue previously submitted from a Dutch police architect’s concern about changes associated with the Chrome Root Program. The concern was that renewed publicly issued certificates might no longer include the client-authentication extended key usage, potentially breaking deployments that rely on them for client authentication.
- (Stas) Clarified that the cited Section 7.4, “Trust Anchor Guidance,” was in RFC 8705, not the iGov profile. The affected population was not yet known; the concern particularly involved users of public rather than private certificate authorities for client authentication.
- (Stas) Asked whether the topic was already being addressed elsewhere in OpenID and suggested circulating the issue to other working groups so iGov could build on existing work.
- (Bjorn) Could not recall the earlier cross-working-group discussion and agreed to re-read the issue.
- (Tom) Would examine the issue and its supporting references in more detail. No technical response or confirmed cross-working-group outreach was agreed during the call.

### Meeting frequency and next meetings

- (Bjorn) Proposed meeting every other week to maintain continuity and make faster progress, initially suggesting a January start. Monthly meetings made it difficult to retain the context of unresolved discussions without substantial work between calls.
- (Tom) Supported additional meetings on December 1 and 15, 2026. Had support to work on iGov through December 31, but availability beyond that was uncertain. Noted that the regular December 8 meeting was already scheduled.
- (Stas) Was available on December 1, but was unsure about later in December. Asked what the plan would be for the following year.
- (Bjorn) Would ask Mike to add December 1 and 15 meetings. Needed to check personal availability and the time difference for December 1. The 2027 meeting cadence remained undecided; no cancellation of the existing December 8 meeting was agreed.
- (Bjorn) Closed the meeting after confirming the request for the additional December meetings.

## Action Items

- (Bjorn) Open a GitHub issue for agentic AI and iGov, reference the NIST project and relevant presentation, and create an AI label. **Assignee: Tom Clancy.** Bjorn offered help locating the project link if needed.
- (Stas) Investigate the free-ticket request option for the Dutch police colleague and pass along the information; contact Bjorn if assistance is needed. **Assignee: Stas Mironov.**
- (Stas) Compile an overview of Dutch public-sector use cases and initiatives, including work in design, and share it by email and at a future meeting when ready. **Assignee: Stas Mironov.**
- (Tom) Review and coordinate the recent DPoP/mTLS and related Markdown revisions before the next working-group meeting, with the aim of preparing the PR for merge. **Assignees: Stas Mironov and Tom Clancy.**
- (Tom) Continue reconciling the earlier XML and PR history against the Markdown draft to identify incorporated, missing, or still-pending changes. **Assignee: Tom Clancy.**
- (Bjorn) Re-read the certificate client-authentication issue, including Stas’s request for coordination with other OpenID working groups. **Assignee: Bjorn Hjelm.**
- (Tom) Investigate the certificate client-authentication issue and its linked references further. **Assignee: Tom Clancy.**
- (Bjorn) Ask Mike to add working-group meetings on December 1 and 15, 2026. **Assignee: Bjorn Hjelm.**

### Follow-ups without an agreed assignee

- (Bjorn) Return the RS256 issue to future agendas and consider relevant NIST guidance before resolving the backward-compatibility question. **Assignee: Not explicitly assigned during the meeting.**
- (Tom) Update the post-quantum/ML-KEM references and associated text in a subsequent change. **Assignee: Not explicitly assigned during the meeting.**