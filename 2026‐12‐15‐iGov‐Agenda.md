# iGov Working Group Agenda - December 15, 2026

**Status:** Draft agenda

1. Call to order (Chair)

2. Note Well (Chair)
   - [Code of Conduct](https://openid.net/wp-content/uploads/2025/06/OIDF_Groups-Activities-Events-Code-of-Conduct-Policy_Final_2025-06-12.pdf), [Antitrust Policy](https://www.openid.net/antitrust), and [IPR Agreement](https://openid.net/wg/connect/) reminders
3. Roll Call (Chair)

4. Adoption of Agenda (Chair)
   - Review December 8 minutes and outstanding action items.

5. Events
   - [OpenID Well-Known Conference](https://openid.net/events/openid-well-known-2027/), February 2-4, 2027, London
     - Preparation of the accepted iGov presentation, country contributions, and confirmation of the slide deadline (Bjorn, Tom, Stas).
   - [TIIME 2027](https://tiime-unconference.eu/), March 1-5, 2027, Karlsruhe
     - Friday (March 5) dedicated to OpenID Federation
   - [IETF 128](https://www.ietf.org/meeting/128/), March 6-12, 2027, Kuala Lumpur
     - Early [Registration](https://registration.ietf.org/128/) deadline January 18, 2027
   - [IIW](https://internetidentityworkshop.com) #44, April 27-29, 2027, Mountain View
   - [EIC 2027](https://www.kuppingercole.com/events/eic2027), May 11-14, 2027, Berlin
   - [Identiverse 2027](https://identiverse.com/), June 28 - July 1, 2027, Las Vegas
     - CFP open until January 11, 2027

6. Related Profiles and Use Cases
   - Dutch public-sector use-case update: planned adoption, implementation experience, and contributions to the conference presentation (Stas).
   - Contacts and contributions from other national profiles.
        - [IPSIE cryptographic-agility effort](https://lists.openid.net/pipermail/openid-specs-ipsie/Week-of-Mon-20261130/000206.html)
   - Agentic AI: proposed use-case scope and status of the tracking issue discussed at previous meetings (Tom).

7. External Organizations and Liaisons
   - NIST outreach: participation in the cryptography and post-quantum migration discussion (Bjorn).
   - Other liaison updates.

8. Pull Requests
   - [PR #97: Create kramdown version of iGov OAuth 2.0 profile v10](https://github.com/openid/igov/pull/97), with [Issue #100: Sender-constraining consistency review](https://github.com/openid/igov/issues/100) (Tom, Stas).
     - Review unresolved DPoP replay-prevention requirements, key reuse, and refresh behavior.
     - Confirm disposition of JWT audience-handling, testability, and editorial comments.
     - Separate remaining merge blockers from follow-up work; agree next steps toward merge.
   - [PR #96: Typo corrections](https://github.com/openid/igov/pull/96).
     - Confirm disposition as superseded once PR #97 is merged.
   - Repository permissions and review cleanup: status of Stas's access and movement of out-of-scope comments into separate issues (Bjorn, Stas).

9. Issues
   - [Issue #99: Deprecation of TLS client authentication on public CAs](https://github.com/openid/igov/issues/99) (Tom, Bjorn, Stas).
     - Status of the FAPI issue and coordination with Nat.
     - Further implementation feedback and implications for iGov certificate guidance.
   - [Issue #79: Algorithm restrictions and existing integrations](https://github.com/openid/igov/issues/79).
     - RS256 compatibility, precise algorithm requirements, and migration considerations.
     - Identify additional deployment evidence or external input needed for a decision.
   - [Issue #101: Update post-quantum optionality](https://github.com/openid/igov/issues/101) (Tom).
     - Scope and sequencing of post-quantum reference updates and broader cryptographic-agility work after PR #97.
     - Proposed IANA-based TLS guidance and consistent treatment across mTLS, DPoP, and `private_key_jwt`.
   - [Issue #98: Update OpenID Connect profile](https://github.com/openid/igov/issues/98) — time permitting.
     - Sequencing after the OAuth revisions and coordination with related profiles.

10. Any Other Business (Chair)
    - Confirm remaining December meetings and consider an every-other-week cadence for 2027, with a decision targeted by December 15.
    - Confirm action items, owners, and priorities for the next meeting.

11. Adjourn (Chair)