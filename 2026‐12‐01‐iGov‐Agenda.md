# iGov Working Group Agenda - December 1, 2026

(draft agenda)

1. Call to order (Chair)

2. Note Well (Chair)

3. Roll Call (Chair)

4. Adoption of Agenda (Chair)
   - Review November 17 minutes and outstanding action items.

5. Events
   - /.well-known/ Conference, February 4, 2027: iGov presentation proposal, country-use-case contributions, and participation updates (Bjorn, Stas).
   - Confirm December 8 and proposed December 15 meetings; discuss meeting cadence for 2027 (Chair).

6. Related profiles activity
   - Dutch public-sector initiatives and use cases, including work still in design (Stas).
   - Relevant FAPI and Shared Signals developments, including cryptographic requirements and migration approaches.

7. External Orgs and Liaisons
   - Agentic AI and NIST project follow-up: use cases, references, and status of the proposed tracking issue and AI label (Tom).
   - Other liaison updates.

8. PRs
   - [PR #97: Create kramdown version of iGov OAuth 2.0 profile v10](https://github.com/openid/igov/pull/97) (Tom, Stas).
     - Review DPoP/mTLS revisions alongside [Issue #100: Sender-constraining consistency review](https://github.com/openid/igov/issues/100).
     - Discuss outstanding review comments: replay prevention and testability, TLS guidance, and JWT client-authentication audience requirements.
     - Review reconciliation with earlier XML/PR changes and identify remaining work before merge.
   - [PR #96: Typo corrections](https://github.com/openid/igov/pull/96).
     - Confirm coverage in the Markdown source and disposition of the PR.
   - [PR #95: README update for OAuth 2.0 ID2 approval](https://github.com/openid/igov/pull/95).
     - Completed update: merged November 30, 2026.

9. Issues
   - [Issue #79: Algorithm restrictions and existing integrations](https://github.com/openid/igov/issues/79).
     - RS256 backward compatibility, migration options, and relevant NIST/FAPI/Shared Signals input.
   - [Issue #99: Deprecation of TLS client authentication on public CAs](https://github.com/openid/igov/issues/99).
     - Deployment impacts, potential profile guidance, and coordination with other working groups (Stas, Tom, Bjorn).
   - [Issue #101: Update post-quantum optionality](https://github.com/openid/igov/issues/101).
     - RFC 10024-related references and text updates; agree scope and ownership of the follow-up.
   - [Issue #98: Update OpenID Connect profile](https://github.com/openid/igov/issues/98) — time permitting.
     - Scope, sequencing after the OAuth revisions, and coordination with Dutch profile work.
   - Further work — time permitting: PAR/RAR and agentic-AI use cases.

10. Any Other Business (Chair)
    - Confirm action items, owners, and priorities for the next meeting.

11. Adjourn (Chair)