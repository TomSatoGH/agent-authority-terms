# Grant, delegation, mandate, mission: what do AI agent specifications mean?

Specifications for AI agents use the same word for different things, and different words for the same thing. This page quotes how each one defines its terms, shows where they collide, and proposes a definition for each word so that people have something concrete to disagree with.

**This is an interoperability problem across the whole ecosystem, not a flaw in any one document.** The documents come from the IETF, the OpenID Foundation and open source projects, so no single group sees all of them or can fix this alone. The people left to sort it out are implementers and developers, and now also the coding agents that read these specifications and write the code.

**This is for discussion. (Please comment in [Issues](../../issues).) It is not a standard, and no working group has adopted it.** No document is asked to change. If you wrote one of the documents below, please check that it is described correctly.

*30 December 2026. First version, not yet checked by the authors of the documents quoted.*

## The problem

A service receives a message: **"the grant was revoked."** What should it stop?

- In [Grant Management for OAuth 2.0][gm], a grant is a lasting record of permission. Everything done under it should stop.
- In [Workload Authorization Grant][wag], a grant is a short-lived token. Only that token is affected.

A service that guesses wrong either stops legitimate work or lets unauthorized work continue. "Mandate", "delegation" and "mission" have the same problem. Each document is mostly clear when read alone. The trouble starts when someone implements two of them together. A developer may notice the conflict and ask. A coding agent may simply pick one meaning and carry on, and the mistake ends up in working code.

## Same thing, different names

Most of these documents separate the **lasting permission** an agent has been given from the **token** it presents on a call. They name them differently:

| Document | The lasting permission is called | The token or signed object presented is called |
| --- | --- | --- |
| [Grant Management][gm] | grant | access token |
| [Workload Authorization Grant][wag] | *no name; it is server policy* | workload authorization **grant** |
| [Delegated grant chains][jej] | **delegation** | delegated **grant** |
| [Delegation revocation][nan] | delegation **grant** | token |
| [Agent mandate (WIMSE)][hul] | **mandate** | **mandate** assertion |
| [Mandate Lifecycle Events][mle] | **mandate** | credential |
| [AMEP][amep] | **mandate** at the start, **delegation** when passed on | *none presented*; each call is a signed **invocation** that names its grant (5.8, `authority_ref`, and optionally `authority_digest`). Tokens such as OAuth or AP2 mandates come in through adapters |
| [AP2][ap2] | open **mandate** | closed **mandate** |

## Word by word

Text in quotation marks is exact. Everything else is our description.

### Grant

| Document | Definition | What it is in practice |
| --- | --- | --- |
| [OAuth 2.0][6749], 1.3 | "a credential representing the resource owner's authorization" | Something the client exchanges for a token |
| [Grant Management][gm], 1.1 | "Grant is a resource captured and managed by an Authorization Server." | A lasting record with a `grant_id`. It can be queried, changed and revoked |
| [Workload Authorization Grant][wag], 1 | "a JWT authorization grant [RFC7523] signed by the platform's Workload Identity Provider" | A short-lived token, for workloads acting on their own behalf |
| [Delegated grant chains][jej], 1.1 | "A JWT [RFC7519] issued for one action of an agent" | A token carrying the whole delegation chain. The lasting record is called a *delegation* |
| [Delegation revocation][nan], 3 | "A dlg_id is an identifier that an issuer assigns to one delegation grant." | A lasting permission. "Grant" itself is not defined |

**The collision:** a grant is a token in some documents and a lasting permission in others. Both uses are well established in OAuth.

**Proposed:** don't use "grant" alone where the difference matters.
- **Standing grant:** permission that an issuer records as given to an agent or client, that lasts beyond one request, and that can be narrowed, suspended or revoked.
- **Authorization grant:** the credential a client presents to obtain a token, as in OAuth 2.0.

### Delegation

| Document | Definition | What it is in practice |
| --- | --- | --- |
| [OAuth Token Exchange][8693], 1.1 | "principal A still has its own identity separate from B" | The agent acts for someone but stays visible as itself. The opposite is impersonation |
| [OAuth Actor Profile][act] -00, 2 | "A principal's authorization of another party" *(opening words)* | Permission to use part of the principal's rights. We did not find this definition in the editor's copy of 22 December |
| [Cross-org delegation][ree], 2 | "The act of conferring a subset of one entity's authority upon another entity." | An act, not a record |
| [Delegated grant chains][jej], 1.1 | *No short quote* | The issuer's record that one organization gave limited authority to another organization's agent |
| [AMEP][amep], 5.5 | "Passes authority from a parent (mandate or delegation) to a delegate." | A signed record passing on authority that began as a mandate |

**The collision:** delegation is an act in some documents and a record in others. Only a record can be looked up or revoked.

**Proposed:**
- **Delegation:** the act of giving part of one's authority to another party, which then acts under its own identity. The lasting result is a standing grant.

### Mandate

| Document | Definition | What it is in practice |
| --- | --- | --- |
| [Mandate Lifecycle Events][mle], 1.3 | "a scoped, time-bounded delegation of authority from a principal to a workload" | A lasting permission, separate from any token. It can be passed on as a new mandate |
| [Agent mandate (WIMSE)][hul], 2 | "A signed JWT expressing a mandate" *(mandate assertion)* | The permission and the token are one object. It can be passed on in narrower form |
| [Agent mandate problem statement][yos], 3 | "The set of constraints the Principal authorizes at T0." | Limits a person signs in advance and that can be checked later |
| [AMEP][amep], 5.4 | "The root of authority. Signed by the Mandate Issuer." | Only the first permission. Anything passed on is a delegation |
| [AP2][ap2], Mandates | "Mandates are the core means that AP2 uses to authorize agents." | A signed object. *Open* sets limits; *closed* is tied to one checkout or payment |

**The collision:** a mandate may be a lasting permission, a token, or a signed set of limits. Documents also disagree on whether one mandate can come from another. In many legal systems, a mandate is also a type of contract.

**Proposed:**
- **Mandate:** a signed or recorded statement of what an agent may do for a principal, and within what limits. Where an issuer enforces it over time, it creates a standing grant.

### Mission

| Document | Definition | What it is in practice |
| --- | --- | --- |
| [AIMS][aims], Agent Mission | "the task or objective the Agent will pursue" | A goal, usually in plain language. It gives no permission |
| [AAuth][aauth], Terminology | "A scoped authorization context for agent governance" | A proposal by the agent that a person has approved. Later requests are checked against it |

**The collision:** in AIMS a mission comes before authorization. In AAuth it exists only after approval.

**Proposed:**
- **Mission:** the task or objective an agent pursues. It is not permission. Once a person approves it and requests are held to it, call it an **approved mission**.

### Intent

None of the documents we read defines "intent", though several use it. AAuth checks requests against a mission's intent, and [Transaction Tokens][txn] uses the word for the purpose of a transaction. If your document defines it, please tell us.

**Proposed:**
- **Intent:** what a person wants to happen, as they expressed it. It is not permission.

### Principal

This word hides up to three parties: whose authority is used, who decides to give it, and which system records it. The agent mandate problem statement means a natural person. The WIMSE agent mandate draft allows a person or an organization, and names a separate *delegator*. OAuth 2.0 says *resource owner*. Delegated grant chains says *grantor*. In general security writing, a principal can be any identified entity, including the agent.

**Proposed:**
- **Principal:** the person or organization whose authority the agent uses.
- **Grantor:** whoever decides to give it. This may be the principal, or someone entitled to act for it.
- **Issuer:** the system that records it and can change it.

## A related problem: when is it a new one?

Even with the same words, documents disagree on identifiers. When a permission is **narrowed**:

- [Mandate Lifecycle Events][mle] gives it a **new** identifier.
- [Delegated grant chains][jej] and [Grant Management][gm] keep the **same** identifier.
- [AMEP][amep], like Mandate Lifecycle Events, gives it a **new** identifier: a narrower hand-on is a new delegation with its own id, pointing to its parent by id and, in 0.3 packets, by digest (`parent_digest`, 5.5). The hash pins the version of the terms.

A service that remembers permission 123 can lose track, or keep honoring the wider version.

**Proposed:** keep the identifier when a permission is narrowed, suspended, resumed or revoked. Use a new one for a fresh approval, a wider permission, or permission passed to another party. Evidence of approval should also name the version of the terms, because the identifier alone no longer shows which terms were approved.

## What we would like from you

Open an issue if:

- **we described your document wrongly.** Authors have the last word on what their own document means.
- **you disagree with a proposed definition.** An example where it gives the wrong answer helps most.
- **a document is missing.** Send the link, the section and the exact words.

Possible results: nothing changes but the differences are written down, some documents add a sentence, some align a term, or authors agree on a short shared glossary. All of these are useful. Comments here are not contributions to the IETF or the OpenID Foundation.

## About this page

Started by Tom Sato after a discussion of the word "mandate" in the OpenID Shared Signals Working Group. Tom edits Mandate Lifecycle Events, one of the documents compared here. Co-maintainers from other projects are welcome. The first version was drafted with AI assistance.

**Versions read:** Grant Management draft 03; Workload Authorization Grant -02; Delegated grant chains -03; Delegation revocation -01; Actor Profile -00 and the editor's copy of 22 December 2026; Cross-org delegation -02; Agent mandate (WIMSE) -01; Agent mandate problem statement -00; AMEP specification v0.2; Mandate Lifecycle Events of 28 November 2026; and the repositories of AP2 (April 2026), Transaction Tokens (August 2026), AIMS (November 2026) and AAuth (December 2026).

Original text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Quoted text belongs to its authors.

[6749]: https://www.rfc-editor.org/rfc/rfc6749
[8693]: https://www.rfc-editor.org/rfc/rfc8693
[gm]: https://openid.net/specs/oauth-v2-grant-management.html
[wag]: https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/
[jej]: https://datatracker.ietf.org/doc/draft-jejelowo-oauth-delegated-grant-chains/
[nan]: https://datatracker.ietf.org/doc/draft-nandakumar-oauth-delegation-revocation/
[act]: https://datatracker.ietf.org/doc/draft-ietf-oauth-actor-profile/
[ree]: https://datatracker.ietf.org/doc/draft-reece-wimse-cross-org-delegation/
[hul]: https://datatracker.ietf.org/doc/draft-hulea-wimse-agent-mandate/
[yos]: https://datatracker.ietf.org/doc/draft-yossif-agent-mandate-problem/
[mle]: https://github.com/soosproject/MLE
[amep]: https://github.com/stafordtituss/amep
[ap2]: https://github.com/google-agentic-commerce/AP2
[aims]: https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/
[aauth]: https://openid.github.io/aauth-protocol/main.html
[txn]: https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/
