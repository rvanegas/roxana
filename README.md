# Roxana

**Collaborative dialectic management platform**
React 18 · TypeScript · Vite · AWS Amplify · DynamoDB · AppSync

[roxana.twohands.co](https://roxana.twohands.co) · the [user guide](README-alt.md)

---

## What it is

Roxana is a serverless multi-user web application for managing philosophical and argumentative dialogues. Multiple users can simultaneously edit a shared set of propositions and draw inferential relationships between them — building a visual map of an argument that makes logical dependencies explicit and equivocations visible.

Each person in a discussion accepts or rejects each proposition and each
inference, and sees exactly where they part from the others.
[Dianoia](https://github.com/rvanegas/dianoia) analyzes any argument in a
discussion: how likely each premise is to be true, whether the conclusion
follows from them, and whether it follows in form alone.

Named after a character in Timothy Williamson's *Tetralogue*, a philosophical dialogue about relativism and truth.

---

## Why it exists

Philosophical and legal arguments are often derailed by equivocation — the same term used in different senses at different points — or by participants talking past each other about which propositions are actually in dispute. Roxana makes the structure of a dialogue explicit and shared, so that evasions and inconsistencies become visible rather than hidden in the flow of natural language.

On the [Two Hands Project](https://twohands.co), Roxana is public dialectic,
more careful than conversation. A discussion belongs to no one:
interpretation is never private, so anyone in a discussion may take a
position on any part of it. A discussion arrives from
[noesis](https://github.com/rvanegas/noesis), which extracts an argument from
a document and sends it here with no owner.

---

## Architecture

Roxana is fully serverless, deployed on AWS Amplify with DynamoDB as the primary store and AppSync for real-time GraphQL subscriptions.

**Concurrency**: Multiple users editing simultaneously is the central design challenge. Roxana uses optimistic concurrency control via DynamoDB condition expressions — each write carries the expected version, and conflicts trigger automatic retry-merge rather than silently overwriting. A serial Redux event queue prevents interleaved layout writes on the client side without requiring external coordination primitives.

**State model**: Voting state (which users accept which propositions) is serialized as a single atomic JSON blob per discussion revision, collapsing what would otherwise be N vote rows into a single write. This keeps the data model simple and the consistency guarantees strong.

**Irrational voter detection**: Roxana computes the set of users who have accepted all premise propositions in an argument but rejected the conclusion — a useful diagnostic for identifying where genuine disagreement lies versus where participants may be reasoning inconsistently.

**Analysis by Dianoia**: the browser calls Dianoia directly, with the
signed-in person's access token. Each argument is analyzed in a conversation
of its own, and the results are persisted to the discussion through AppSync,
so everyone in it sees the same analysis, including one still in progress.
Dianoia's improver recommends structured revisions, and *Apply* turns them
into a new argument derived from the old one. Roxana generates its TypeScript
types for Dianoia's results from Dianoia's published OpenAPI contract
(`npm run dianoia-types`), so a change to the contract shows up as a type
error and not a runtime surprise.

**Sign-in**: through [dianoia-auth](https://github.com/rvanegas/dianoia-auth),
the one sign-in shared with The Floor and noesis, as a public OAuth client
using PKCE with scope `identity`. The refresh token is kept in the browser and
the access token only in memory. People are shown by the display name auth
keeps for them, while the discussion's data keeps their stable user names.
Sign-in moved here from a Cognito user pool, with existing users' votes and
discussions carried over under their names.

**Public and private**: a private discussion is reached by an invite link,
which can be revoked. A discussion can be made private or public from its
menu, and making one private keeps everyone who has already voted in it.

**Deploys**: `ts amplify-deploy` starts an Amplify release job for a pushed
commit and checks the commit the build stamps into `/deployed.json`. A push
to `master` alone builds nothing.

**Admin CLI**: `roxana`, built on the AWS SDK v3, lists and inspects
discussions and users in DynamoDB and AppSync, and deletes a discussion with
its records. It also makes a discussion public or private (the
[user guide](README-alt.md#admin-cli)).

---

## What it demonstrates

- Serverless architecture with real-time multi-user synchronization
- Optimistic concurrency control in a distributed setting
- Atomic state design to minimize write complexity and maximize consistency
- A domain model derived from formal logic applied to a collaborative UI
- A shared, persisted model analysis that every participant sees alike
- Types generated from another service's published contract

---

## Related projects

- [Dianoia](https://github.com/rvanegas/dianoia): argument formalization and evaluation, which analyzes Roxana's arguments
- [noesis](https://github.com/rvanegas/noesis): a person's libraries, from which arguments are sent to Roxana
- [The Floor](https://github.com/rvanegas/thefloor): group voice, where the conversations begin
- [dianoia-auth](https://github.com/rvanegas/dianoia-auth): the one sign-in
