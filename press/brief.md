# Brief: The request was 16 KiB. The reply was 42 KB.

## Recommendation

Write the article.

A cross-repository feature for read-only workspace watching passed its contract and implementation work, merged, and then failed in a staging drill for a reason that is useful far beyond this product: the client applied the request-size limit to the response. A request was safely bounded at 16 KiB, but a legitimate status response grew with the server's retained certificate and session history. On the host used in the public failure report it was already 42 KB.

The failure was deceptively graceful. The client could no longer read the server's feature list, interpreted that as “labels unsupported,” created an unlabelled workspace, and made the new watch command unable to find it. The same incorrect bound also threatened an older execution path after about 30 commands and a grant-list response at its documented maximum. The repair did not remove bounds; it gave each direction a bound derived from what that direction can contain, then tested the largest contract-shaped responses and the new upper limit.

**Proposed headline:** **The request was 16 KiB. The reply was 42 KB.**

**Alternative headlines:**

- **Your request limit is not your response limit**
- **The feature existed. Its discovery response no longer fit.**
- **Bound both directions — from their own contracts**

**One-sentence thesis:** A payload limit belongs to a message shape and direction, not to an endpoint; derive request and response bounds independently from their contracts, preserve an explicit ceiling on both, and test the largest legal response rather than a convenient empty one.

**Confidence:** High for the chronology, failure, sizes, code, tests and release status. The broader design lesson is an interpretation, but it follows directly from the public failure report and regression cases.

## Why an outside developer should care

“Set a maximum body size” is standard security advice. The subtle mistake is treating one maximum as a property of the whole exchange.

Requests and responses often have opposite growth characteristics. A request may contain one key and one public credential. A response may contain an inventory, history, pagination window or aggregate. Reusing the smaller request bound for the response is fail-closed in the narrow sense—oversized data is refused—but can still create an unsafe or misleading fallback if the caller turns “could not read capabilities” into “capability absent.”

This incident offers four reusable lessons:

1. **Direction is part of the type.** A 16 KiB request ceiling says nothing about the largest valid response.
2. **The bound should follow the contract's cardinalities.** Here status can carry up to 50 certificates and 50 sessions, while a grant list can carry up to 200 grants.
3. **A discovery failure is not a negative answer.** “Could not read the feature list” must not silently become “the feature is unsupported” unless that downgrade is explicitly safe.
4. **Fixing an undersized limit does not mean accepting infinity.** The client moved replies to a separate 1 MiB ceiling and added a test that refuses anything larger.

The story also demonstrates why a real deployment-shaped drill matters. Small fixtures and fresh hosts naturally return tiny status documents. The defect appeared only when retained history made the reply representative of a lived-in host.

## The public chronology

### 1. The contract made watching and labels a multi-message feature

[Treaty commit `86d45fd`](https://github.com/SuperJackfruitLabs/treaty/commit/86d45fdd62eca2cf457037ddb80252ac7c14f1ee) added proposed schemas and fixtures for watch grants, watcher certificates, workspace labels and remote status. [Treaty v0.0.23](https://github.com/SuperJackfruitLabs/treaty/releases/tag/v0.0.23) published those contracts on 30 November 2026.

The important architectural fact is that feature discovery, status history, grant listing and certificate issuance are separate messages with different shapes. The response vocabulary can describe repeated records; it is not merely an echo of the small request.

Do not claim that Treaty prescribed the eventual 1 MiB byte limit. The public evidence supports a narrower claim: the contract defines the repeated response structures and their fixtures, from which a consumer must choose a sufficient implementation bound.

### 2. SuperBench shipped read-only watchers and history-bearing status

[SuperBench merge commit `cc0ccdc`](https://github.com/SuperJackfruitLabs/superbench/commit/cc0ccdc3c97caadc41c39cf1ccf35121eb9a5d30) added read-only watchers, grants, immutable labels and status features. The work reached the numbered [SuperBench v0.0.4 release](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.4).

The release record matters to the failure:

- a principal can receive a 15-minute read certificate under a grant;
- `remote_status` includes feature names and, for a keyed request, workspace labels;
- each status session names its access, grant and principal;
- watcher sessions and their audit history are real repeated records, not hypothetical padding.

The article should summarize the watcher security model only far enough to explain why status naturally grew. The main subject is the client boundary, not an exhaustive tour of remote access.

### 3. AgentPod consumed the contracts to label and watch a card's workspace

[AgentPod PR #959](https://github.com/SuperJackfruitLabs/agentpod/pull/959), merged as [`6a600b1`](https://github.com/SuperJackfruitLabs/agentpod/commit/6a600b1966e584b021ec4d27030f0f671e876405), connected the pieces:

- ask `remote_status` whether a host advertises labels;
- label newly created workspaces with their owning work identity;
- add and remove read grants;
- relay a watcher certificate;
- expose watch and unwatch commands;
- retain compatibility with an older server that has no feature list or watch routes.

That compatibility branch made the later symptom plausible. A host that genuinely predates labels should still work without them. Unfortunately, an unreadable response from a current host ended up looking like the same thing.

### 4. A staging drill found the feature missing on the host that supported it

[AgentPod PR #961](https://github.com/SuperJackfruitLabs/agentpod/pull/961) records the concrete failure. A new workspace appeared with no labels, so the watch command could not reach it. The host did support labels. Its keyless `remote_status` response was simply 42 KB because it carried retained certificate and session history.

The client used `MaxRemoteBody = 16 KiB`—a request limit—to read every remote response. Feature discovery failed at that limit, and the caller treated the failure as no labels.

The same investigation found two more affected paths:

- a keyed status response used to recover a remote execution grows by one session row per command and crossed 16 KiB after roughly 30 commands;
- `grant_list` can legally return up to 200 grants, around 70 KB.

This is the article's opening scene. It is a real failure from the public PR, not an invented oversized-payload example. Keep the claim scoped: the PR reports a staging drill and a 42 KB response; it does not claim a production outage or data loss.

### 5. The fix separated request and response policy

The merged fix, [`4643d11`](https://github.com/SuperJackfruitLabs/agentpod/commit/4643d1157a9e42da1ef7596ae909f18501d07c17), keeps the request limit:

```text
MaxRemoteBody  = 16 KiB   // request
MaxRemoteReply = 1 MiB    // response
```

The immutable [`remote.go`](https://github.com/SuperJackfruitLabs/agentpod/blob/4643d1157a9e42da1ef7596ae909f18501d07c17/apps/node-agent/internal/benchworkspace/remote.go) explains the derivation beside the constants: status lists up to 50 certificates and 50 sessions, and a grant list up to 200 grants. `remotePost`, the general response envelope and the strict watch/grant envelope all use the reply bound. Requests remain at 16 KiB.

The distinction is the point. The repair did not say “large responses are trusted” or switch to an unbounded reader. It made the response ceiling large enough for the contract's maximum legal shapes and continued to reject anything beyond it.

### 6. The regression test models a host with history

The new [`remote_reply_bound_test.go`](https://github.com/SuperJackfruitLabs/agentpod/blob/4643d1157a9e42da1ef7596ae909f18501d07c17/apps/node-agent/internal/benchworkspace/remote_reply_bound_test.go) constructs the state that tiny fixtures missed:

- 50 certificate rows;
- 50 session rows;
- a valid feature list containing `labels` and `watchers`;
- a live execution id;
- a 200-grant list.

It first asserts that the synthetic status is larger than the request bound, so the test cannot pass accidentally with a small fixture. It then proves feature discovery and execution lookup still work. A separate case pads a reply beyond 1 MiB and requires refusal. The grant test exercises the maximum list cardinality.

That is the practical testing lesson: use contract maxima and lived-in state, not just a newly started server. A test named “large response” is weak unless it also proves that the body crosses the old boundary and remains valid under the protocol.

### 7. The repair shipped in the same numbered release as the feature

[AgentPod v0.1.137](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.137) includes both the watcher integration and the separate reply-bound fix. Its release notes explicitly describe the 16 KiB/1 MiB correction, the unlabelled-workspace symptom, the roughly-30-command execution failure and the contract maxima.

This gives the article a clean ending: the cross-product feature did not stop at “merged.” The drill found a mismatch between legal producer output and consumer capacity, the regression suite made that mismatch executable, and the corrected client shipped in a numbered release.

## Release-status ledger

| Piece | Public evidence | Status at the end of the window | Confidence |
| --- | --- | --- | --- |
| Watch grants, watcher certificates, labels and remote-status contracts | [Treaty merge commit `86d45fd`](https://github.com/SuperJackfruitLabs/treaty/commit/86d45fdd62eca2cf457037ddb80252ac7c14f1ee), [v0.0.23](https://github.com/SuperJackfruitLabs/treaty/releases/tag/v0.0.23) | Merged to `main`; published in Treaty v0.0.23 on 30 Nov 2026 | High |
| Read-only watchers, immutable labels and history-bearing status | [SuperBench merge commit `cc0ccdc`](https://github.com/SuperJackfruitLabs/superbench/commit/cc0ccdc3c97caadc41c39cf1ccf35121eb9a5d30), [v0.0.4](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.4) | Merged to `main`; published in SuperBench v0.0.4 on 30 Nov 2026 | High |
| Client-side labels, watch/unwatch and compatibility behavior | [AgentPod PR #959](https://github.com/SuperJackfruitLabs/agentpod/pull/959), [merge commit `6a600b1`](https://github.com/SuperJackfruitLabs/agentpod/commit/6a600b1966e584b021ec4d27030f0f671e876405) | Merged to `main`; included in AgentPod v0.1.137 | High |
| Separate 16 KiB request and 1 MiB reply bounds, plus max-shape tests | [AgentPod PR #961](https://github.com/SuperJackfruitLabs/agentpod/pull/961), [merge commit `4643d11`](https://github.com/SuperJackfruitLabs/agentpod/commit/4643d1157a9e42da1ef7596ae909f18501d07c17), [source](https://github.com/SuperJackfruitLabs/agentpod/blob/4643d1157a9e42da1ef7596ae909f18501d07c17/apps/node-agent/internal/benchworkspace/remote.go), [tests](https://github.com/SuperJackfruitLabs/agentpod/blob/4643d1157a9e42da1ef7596ae909f18501d07c17/apps/node-agent/internal/benchworkspace/remote_reply_bound_test.go) | Merged to `main`; included in AgentPod v0.1.137 | High |
| Numbered release boundary for the AgentPod integration and repair | [PR #962](https://github.com/SuperJackfruitLabs/agentpod/pull/962), [release commit `2780636`](https://github.com/SuperJackfruitLabs/agentpod/commit/278063608ce86a096d16446d05c5215ed6ce681c), [v0.1.137](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.137) | Numbered release published 30 Nov 2026 | High |

## Suggested article structure

1. **Open with the impossible-looking symptom.** The host supported labels; the new workspace had none; watch could not find it.
2. **Reveal the 42 KB answer.** The capability request was tiny, but status included lived-in history.
3. **Show how one constant crossed a type boundary.** A request limit was reused as a response limit.
4. **Explain the graceful-looking downgrade.** A parse/read failure became “feature absent,” masking a current host as an old one.
5. **Follow the blast radius.** Feature discovery, execution lookup after about 30 commands, and a 200-grant response all shared the bad assumption.
6. **Derive two limits from two contracts.** Keep requests at 16 KiB; size replies from their maximum legal repeated records; retain 1 MiB as a hard refusal boundary.
7. **Turn host age into a regression fixture.** Fifty certificates, fifty sessions, 200 grants, and an assertion that the body really exceeds 16 KiB.
8. **End with a review checklist.** For every client: inventory body limits by direction, enumerate legal cardinalities, distinguish unsupported from unreadable, and test both the maximum legal message and one byte beyond policy.

## Organization-wide survey and novelty check

Research window: **30 November 2026 04:30:16 UTC through 7 December 2026 04:30:16 UTC**.

The scan started at the organization level, not from AgentPod:

- enumerated all **17 public SuperJackfruitLabs repositories** through the logged-out GitHub API;
- inspected default-branch history for all 17 and found activity in the website, AgentPod, SuperMessage, Treaty, SuperExchange and SuperBench;
- reviewed **64 public default-branch merge commits** in the exact window, including 20 GitHub-native merged PRs and the public GitHub-mirror commits for forge-primary repositories;
- reviewed **21 numbered releases** published in the window: AgentPod (2), SuperMessage (3), Treaty (6), SuperExchange (1) and SuperBench (9);
- read the website's complete published-blog corpus;
- read the two other open weekly-article proposals and selected a different thread.

The published blog does not cover directional payload bounds, capability-discovery failure or history-sized responses. The closest existing post, [“A name is not a generation”](https://superjackfruit.com/blog/a-name-is-not-a-generation/), also uses SuperBench and AgentPod but addresses resource identity across reclaim and recreation. This proposal is about protocol capacity and error interpretation, not generation identity. [“The contract was wrong, too”](https://superjackfruit.com/blog/the-contract-was-wrong-too/) is about correcting a multi-product semantic contract; it does not discuss request/response size asymmetry.

The other unpublished proposals are also distinct: one covers showing a link's real destination before approval, and one covers release-artifact set completeness. Do not fold either into this article.

## Related shipped work deliberately left out

The week was unusually dense. These changes were reviewed before selecting the angle and should be named in the brief so the draft does not imply they were missed:

- **Later SuperBench remote-access milestones:** v0.0.5 through v0.0.8 added operator keys, an authenticated credential door, issuer support, a public listener and cleanup. They extend the same product area but did not cause or repair the 16 KiB response failure. Adding them would turn a precise client-boundary story into a remote-access launch recap.
- **SuperBench event history and browser front:** [v0.0.9](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.9) added per-bench event history; [v0.0.10](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.10) added the browser reader and multi-host workspace front; v0.0.11 fixed host-scope grants and sign-in logging; [v0.0.12](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.12) added deployment and rollback automation. These are substantial standalone threads that shipped later in the window, but their purpose is observation, browser access or deployment rather than sizing the remote-status exchange.
- **SuperBench's namespace-mount correction:** merge commit [`7054f70`](https://github.com/SuperJackfruitLabs/superbench/commit/7054f70) followed the watcher work and also appears in v0.0.4. It prevents container namespace files from falsely disabling watchers. That is a separate environment-detection bug; it did not contribute to the oversized response.
- **Other AgentPod v0.1.137 work:** remote-stage preflight and the file-edit plugin fix share the release but solve setup diagnosis and local file permissions. They are not pieces of the request/reply-bound failure.
- **AgentPod v0.1.138 and SuperMessage v0.1.11 permission previews:** these form the separate approval-link proposal and are intentionally excluded.
- **SuperMessage v0.1.9 and v0.1.10:** the account-link status, OAuth reauthentication, live-turn membership check, received-file opening and thread display are user-facing application threads with no causal connection to remote response sizing.
- **Treaty v0.0.24 through v0.0.28:** these published later SuperBench key-list, identity, issuer, public-listener and link/display contracts. Only v0.0.23 is part of the selected watcher/status thread.
- **SuperExchange v0.0.9:** board-chat links and approval receipt read-back are a separate messaging-integrity thread.
- **The website's voice article publish commit:** it shipped site content in the window, but the article was already on the blog and therefore cannot be the subject of “not yet on the blog.”

No causal piece of the selected failure is omitted: the public contract, producing server feature, consuming client integration, observed drill failure, code repair, regression tests and numbered releases are all cited.

## Accuracy guardrails for the writer

- Say **42 KB on the host described in the PR**, not that every status response is 42 KB.
- Say feature discovery **failed and the integration behaved as if labels were unsupported**. Do not claim SuperBench itself removed or forgot labels.
- Say the older execution path failed after **about 30 commands**, as the public PR and release notes do; do not turn that estimate into a universal exact threshold because row sizes vary.
- Say 1 MiB **covers the largest replies the current contract permits** according to the fix. Do not describe it as a protocol guarantee for all future schema versions.
- Do not say the fix “increased the body limit” without qualification. It deliberately kept the 16 KiB request limit and introduced a separate reply limit.
- Do not imply that all parse or transport failures should be retried. The lesson is to preserve the distinction between unsupported and unreadable; retry policy is endpoint-specific.
- Do not claim a production outage, an exploit or lost data. The public record describes a staging drill, missing labels on a new workspace and unreachable watch functionality.
- Treat the contracts as **proposed**, matching Treaty and AgentPod's source comments.
- Keep forge-primary citations on the public GitHub mirror's commit, file and release URLs, as above.
