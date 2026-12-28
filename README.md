# agentnativeauth-overview

# Agent-Native Auth Blueprint

A practical architecture guide for securing autonomous AI agents in production by combining existing IETF and workload identity standards into a single, auditable flow.

## Core Principles

1. **Separate Agent Identity from User Identity**  
   Use verifiable workload identities (**SPIFFE/SPIRE IDs** or **mTLS-bound client credentials**) instead of raw user session cookies or long-lived JWTs.

2. **Mint Per-Task, Downscoped Tokens (RFC 8693)**  
   Use **OAuth 2.0 Token Exchange (RFC 8693)** to issue short-lived tokens with an `act` (actor) claim:
   - `sub` identifies the **human user**.
   - `act` identifies the **AI agent** acting on their behalf.

3. **Replace Coarse Scopes with Rich Authorization Requests (RFC 9396)**  
   Attach fine-grained, structured constraints directly to the token rather than broad scopes like `read:all`.

4. **Sender-Constrain Every Token (DPoP, RFC 9449)**  
   Bind tokens to the agent's private key so leaked tokens in logs or prompt traces cannot be replayed.

5. **Fail Closed & Revoke Explicitly**  
   Short TTLs are not revocation. Track `jti` (JWT ID) and fail closed when the policy engine is unreachable.

6. **Out-of-Band Approval for High-Risk Actions**  
   Return a `pending_approval` state with a signed payload for irreversible operations (payments, deletions, external sends).

7. **Decoupled Audit Trails**  
   Maintain an append-only policy decision log (PDP log) with lightweight correlation IDs across sub-agent hops.

---

## Domain Availability
**AgentNativeAuth.com** is available for acquisition by teams building in AI agent identity, security, and authorization infrastructure.  
- Inquiries: `contact@agentnativeauth.com`
- Secure transfer via Escrow.com
-
