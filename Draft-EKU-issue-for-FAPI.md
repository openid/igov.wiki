Cross-posting [iGov #99](https://github.com/openid/igov/issues/99): can we tackle the shared deployment guidance here and coordinate with iGov?

## What's changing?

[Chrome Root Program policy §1.3.2](https://googlechrome.github.io/chromerootprogram/crp/policy/#132-dedicated-tls-server-authentication-pki-hierarchies) requires newly issued subscriber certificates under affected hierarchies to contain only `serverAuth` from **15 March 2027**.

**This isn't a deprecation of mTLS or RFC 8705.** But it could leave implementers unable to renew or replace the certificates they currently use for client-side TLS. iGov implementers have encountered this challenge while planning for mTLS RFC 8705 implementation of client authentication.

## Where could this bite?

It's worth checking FAPI 1 and FAPI 2 deployments using `tls_client_auth`, `private_key_jwt` with mTLS-bound access tokens, or ecosystem-level mTLS requirements independent of OAuth client authentication.

Two distinctions matter:

- **Separate application certificates don't necessarily solve this.** A dedicated per-application client certificate can still come from an affected issuing hierarchy.
- **Token binding isn't automatically unaffected.** [RFC 8705 §6.2](https://www.rfc-editor.org/rfc/rfc8705.html#section-6.2) doesn't require resource-server chain-trust validation solely for proof of possession. But the certificate still has to work for client-side TLS. Issuance changes or TLS-stack checks could break that exchange before the token is evaluated.

## What would help?

Could we collect affected—and unaffected—deployment examples and cover the practical response in **Implementation Advice** or an alternate guidance stream?

The useful questions seem to be:

1. **Who's exposed?** Which certificate roles, issuing hierarchies, trust lists, and TLS-stack requirements determine the impact?
2. **Are there lessons learned to be passed on to future implementers?** How are current implementers resolving this?
2. **What's the migration path?** Can implementers change certificate providers or profiles directly, or do they need coordinated trust-list, registration, and certificate/token rollover changes?
3. **Who needs a heads-up?** Would a shared implementer notice, conformance-test clarification, or coordinated outreach with iGov and affected ecosystems help?

The starting point should be practical guidance—not a presumption that everyone needs a new PKI model or should replace mTLS.

Related work: #197 (Implementation Advice), #537 (DPoP/mTLS trade-offs), #875 (organization-level certificates versus individual client identity), #886 (publishing the advice), and [iGov #81](https://github.com/openid/igov/issues/81) (certificate lifecycle management).