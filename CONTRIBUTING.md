# CONTRIBUTION PROTOCOL

## Who May Participate
- Civil rights and impact litigation counsel
- Archival researchers and historians
- Cryptographers, data engineers, and security specialists
- Community representatives of the affected people
- International law scholars and tribunal advocates

## Contribution Rules
1. **Mandatory GPG Signing:** All commits MUST be cryptographically signed with a valid GPG key.
2. **Primary Source Evidentiary Standard:** All factual and evidentiary submissions MUST include primary source citations (national archives, UN records, certified judicial dockets).
3. **Continuous Hash Integrity:** All pull requests MUST pass automated CI verification against `VERIFICATION_KEYS/sha256_manifest.txt`.
4. **CODEOWNERS Review:** Changes to domain directories require formal sign-off from designated maintainers.
5. **No Anonymous Direct Pushes:** All changes must proceed through pull requests with linear history.
6. **No Fabrication:** No invented citations, docket numbers, archival IDs, quotes, or authenticated-evidence claims. Web captures are `PUBLIC_CAPTURE_UNAUTHENTICATED` until human custodial authentication.
