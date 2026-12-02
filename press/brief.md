# Brief: The label said “Approved design doc.” The URL said otherwise.

## Recommendation

Write the article.

The useful developer story is not merely “validate URLs.” It is how a permission system repaired a broken approval boundary across a producer and three client platforms:

1. an approval producer began carrying every drawable attachment into the permission preview;
2. review exposed that mobile clients displayed a sender-controlled label but hid the destination;
3. the shared client parser also accepted URLs that different parsers could resolve differently;
4. the producer and clients were both hardened, and abbreviated surfaces were kept deliberately asymmetric: they may reject, but they may not approve without the full preview.

This is a concrete failure from public pull requests and regression tests, not an invented threat model. The proposed headline comes directly from the Android regression fixture, where the link label is **“Approved design doc”** and the URL is a different, explicit value.

**Proposed headline:** **The label said “Approved design doc.” The URL said otherwise.**

**Alternate headline:** **An approval link is two strings, and both are security-sensitive**

**One-sentence thesis:** If a person is approving what an interface shows, a link’s destination is part of the approval subject; the system must display that destination, reject addresses whose apparent and parsed hosts can diverge, and withhold approval wherever the full subject cannot be shown.

**Confidence:** High for the shipped behavior, chronology, tests and release status; medium-high for the broader design lesson, which is an interpretation grounded in those public changes.

## Why this thread is worth an outside developer’s time

Many systems treat a link as a harmless pair of strings: a friendly label and a URL. An approval UI cannot. The label is supplied by the sender, while the URL determines the action’s real destination. Hiding one makes the approval subject incomplete.

The cross-platform dimension makes the incident more useful. A backslash or user-information segment is not only a validation concern; it can produce different answers from WHATWG-style and RFC 3986-style parsers. A central application core may judge one host while a platform browser opens another. The repair therefore had to cover three separate properties:

- **completeness:** carry attachments into the approval preview;
- **legibility:** render the literal destination, not only its label;
- **interpretation:** allow a click only when the URL has one unambiguous destination under the accepted grammar.

The final asymmetry is especially valuable: rejection can be safely available from a notification or typed fallback, but approval stays on the surface that can show the complete subject. “Allow” and “Reject” need not have symmetric convenience when only one creates authority.

## The story, in public chronology

### 1. The producer learned to show the whole tool call

[AgentPod PR #964](https://github.com/SuperJackfruitLabs/agentpod/pull/964) expanded a harness permission preview beyond text and fields. It maps drawable ACP content into text, field and link blocks, including diffs, resource links, embedded textual resources and locations. Content that cannot be shown at permission time—such as blobs, images, audio and terminal output that does not exist yet—keeps the preview incomplete, so consumers withhold approval.

The implementation makes the destination the first fact about a resource link. A URL is emitted as a clickable link only if it passes a strict producer-side grammar; otherwise it is preserved verbatim as a non-clickable `Address` value. The link label is the URL itself rather than a sender-provided title ([producer code](https://github.com/SuperJackfruitLabs/agentpod/blob/42b9f824699ed8641bce4ae1d2d3a3b3da05735f/apps/hub/src/services/acp/harness-permission.ts#L112-L140), [resource mapping](https://github.com/SuperJackfruitLabs/agentpod/blob/42b9f824699ed8641bce4ae1d2d3a3b3da05735f/apps/hub/src/services/acp/harness-permission.ts#L144-L176)).

That choice existed because already-shipped iOS and Android clients drew a link block’s label only. A free-text title such as “Approved design doc” could therefore conceal the destination. The regression test states the problem and requires the address itself to be the label ([test](https://github.com/SuperJackfruitLabs/agentpod/blob/42b9f824699ed8641bce4ae1d2d3a3b3da05735f/apps/hub/src/services/acp/harness-permission.test.ts#L59-L83)). The same suite rejects empty authorities, credentials before the host, backslashes, encoded hosts and other ambiguous forms ([cases](https://github.com/SuperJackfruitLabs/agentpod/blob/42b9f824699ed8641bce4ae1d2d3a3b3da05735f/apps/hub/src/services/acp/harness-permission.test.ts#L84-L129)).

The producer also marks requests with attachments as card-only for approval. A typed reply may still reject, but it may not grant permission because the prose fallback does not carry the attachment. This preserves the old approval width rather than quietly allowing a newly richer request through a poorer surface ([attachment rule](https://github.com/SuperJackfruitLabs/agentpod/blob/42b9f824699ed8641bce4ae1d2d3a3b3da05735f/apps/hub/src/services/acp/harness-permission.ts#L144-L157), [PR explanation and integration evidence](https://github.com/SuperJackfruitLabs/agentpod/pull/964)).

### 2. Desktop gained a full, bound approval card

[SuperMessage PR #214](https://github.com/SuperJackfruitLabs/supermessage/pull/214) made desktop render a permission’s tool, input, file writes, locations and links before offering the request’s own choices. If the preview is incomplete, only Reject remains. The answer is bound to the request id and subject digest, and the core refuses an option the request did not offer or an approval on a withheld preview.

The desktop renderer prints both the label and the literal URL, and it hands the URL to a system-browser opener only after the core’s check ([renderer](https://github.com/SuperJackfruitLabs/supermessage/blob/d1f84d09aeb1616827a6232315a900104cad4c49/src/lib/components/timeline/SubjectPreview.svelte#L10-L55)). This piece matters because it establishes the positive path: an approval is available where the full subject is visible and bound to the answer.

### 3. Review found that “visible” and “safe to open” were still incomplete claims

[SuperMessage PR #216](https://github.com/SuperJackfruitLabs/supermessage/pull/216) records the real review finding. iOS and Android showed only the label, and the shared `safe_url` function accepted addresses that could read as one host and open another. The public PR names three classes:

- credentials or user information before the host;
- a backslash interpreted differently by platform parsers;
- an empty authority that a parser may fill from the path.

The repair centralizes the client-side opening rule in `safe_url`: HTTPS only, printable input, no forbidden delimiter set, no empty authority, no `@`, and a parsed host with no username or password ([implementation](https://github.com/SuperJackfruitLabs/supermessage/blob/9890091eaf109b3594d9abfc33689db24b7149fd/crates/supermessage-core/src/custom_events.rs#L516-L576)). A rejected address is not made clickable. In a preview that makes the preview incomplete, which withholds approval rather than guessing.

The tests are unusually article-friendly. The core suite keeps ordinary ports, queries, fragments, uppercase schemes and IP addresses working while rejecting deceptive forms ([safe URL tests](https://github.com/SuperJackfruitLabs/supermessage/blob/9890091eaf109b3594d9abfc33689db24b7149fd/crates/supermessage-core/src/custom_events.rs#L2711-L2779)). The Android UI test constructs a link labelled “Approved design doc” and requires the full URL to appear underneath it ([Android regression](https://github.com/SuperJackfruitLabs/supermessage/blob/9890091eaf109b3594d9abfc33689db24b7149fd/android/app/src/test/kotlin/dev/supermessage/GatePreviewLinkTest.kt#L14-L35)). iOS received the same display change in the PR.

Do not describe the producer and client as sharing one parser. They enforce the same security invariant at different boundaries, with intentionally different accepted subsets. AgentPod’s producer turns only a narrow, lower-case-HTTPS/plain-host subset into link blocks and preserves refused addresses as text; SuperMessage independently decides whether any received link is safe for a host platform to open. That is defense in depth, not code reuse.

### 4. The fallback action became deliberately one-way

[SuperMessage PR #215](https://github.com/SuperJackfruitLabs/supermessage/pull/215) added **Reject** to permission notifications on iOS, Android and desktop, but deliberately did not add **Allow**. The notification selects exactly one reject-once option (or a reject with no scope); ambiguity falls back to Open. It never carries an allowing option, regardless of whether a preview was complete.

This is the clean ending for the article: a reduced surface can safely decline authority without possessing the full approval subject. Approval requires opening the card that shows the preview. The notification and card use the same bound answer builder, so convenience does not downgrade the reply to an unbound action ([PR and tests](https://github.com/SuperJackfruitLabs/supermessage/pull/215)).

## Release-status ledger

| Piece | Public evidence | Status at the end of the window | Confidence |
| --- | --- | --- | --- |
| AgentPod complete attachment previews, strict producer-side drawable-link rule and card-only typed approval | [PR #964](https://github.com/SuperJackfruitLabs/agentpod/pull/964), [merge commit](https://github.com/SuperJackfruitLabs/agentpod/commit/42b9f824699ed8641bce4ae1d2d3a3b3da05735f) | Merged to `main` on 1 Dec 2026; included in [AgentPod v0.1.138](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.138) | High |
| SuperMessage desktop full permission preview and bound answers | [PR #214](https://github.com/SuperJackfruitLabs/supermessage/pull/214), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/d1f84d09aeb1616827a6232315a900104cad4c49) | Merged to `main` on 1 Dec 2026; included in [SuperMessage v0.1.11](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.11) | High |
| SuperMessage notification reject without notification allow | [PR #215](https://github.com/SuperJackfruitLabs/supermessage/pull/215), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/73276a9610a953368d0bd6cb0fdc6e51731ee831) | Merged to `main` on 1 Dec 2026; included in [SuperMessage v0.1.11](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.11) | High |
| SuperMessage displays the destination and rejects parser-ambiguous links | [PR #216](https://github.com/SuperJackfruitLabs/supermessage/pull/216), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/9890091eaf109b3594d9abfc33689db24b7149fd) | Merged to `main` on 1 Dec 2026; included in [SuperMessage v0.1.11](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.11) | High |
| SuperMessage release boundary for #214–#217 | [PR #218](https://github.com/SuperJackfruitLabs/supermessage/pull/218), [release commit](https://github.com/SuperJackfruitLabs/supermessage/commit/3c6d0a5750567f157dd44be4f0a0f5abbbe5577f), [v0.1.11](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.11) | Numbered release published 1 Dec 2026 | High |
| AgentPod release boundary for #964 | [PR #967](https://github.com/SuperJackfruitLabs/agentpod/pull/967), [release commit](https://github.com/SuperJackfruitLabs/agentpod/commit/0a3271c46b7d8caf23a29e874dccb61816a53252), [v0.1.138](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.138) | Numbered release published 1 Dec 2026 | High |

## Article outline

1. **Open with the failed review case.** A card says “Approved design doc”; the phone displays only those words; the URL can point elsewhere. This is the actual regression fixture, not a fictional attack.
2. **Define the approval subject.** The subject includes the destination, not just the label, tool name or digest hidden in the protocol.
3. **Show the producer repair.** Carry every drawable attachment, make the address primary, preserve unsafe addresses as text and mark genuinely undrawable content incomplete.
4. **Show the client repair.** Print the destination on every platform and apply one shared client-side opening rule before handing anything to a platform browser.
5. **Explain parser disagreement.** User information, empty authorities and backslashes are dangerous because “the string passed validation” is not equivalent to “every opener reaches the host the reader saw.”
6. **Explain two-sided enforcement.** A strict producer improves old clients; a strict consumer protects against other producers and malformed room events. Neither boundary replaces the other.
7. **End on asymmetric authority.** A notification may safely reject once; it may not approve what it cannot display. Least authority sometimes means intentionally asymmetric UX.
8. **Give readers a checklist.** For every approval link: display label and destination, parse once in a shared core, compare the written and parsed authority, keep invalid destinations non-clickable, make incomplete previews non-approvable, and regression-test both parsing and pixels/semantics on each host.

## Novelty and overlap check

The published blog was read before choosing this angle. The closest post is [“What exactly are you approving?”](https://superjackfruit.com/blog/what-exactly-are-you-approving/), but it asks how evidence remains bound to a run and a version across workflow surfaces. It mentions hostile link rendering as one checklist item; it does not cover destination disclosure, parser disagreement, producer/client defense in depth, or asymmetric notification actions. This article should acknowledge the earlier principle in one sentence, then stay on the new concrete failure.

The currently open Friday article uses the separate release-engineering angle **“A release is a set, not a glob.”** This proposal does not overlap it.

The site also already covers voice-call architecture, including changes shipped earlier in this same seven-day window. Voice was therefore excluded despite having several related PRs.

## Related shipped changes deliberately left out

- [SuperMessage PR #217](https://github.com/SuperJackfruitLabs/supermessage/pull/217) shipped in the same v0.1.11 release and also makes hidden card data visible: tool paths, retry hints and failed-check result URLs. It should be named in a “same release, different thread” note, but not developed here. Its central problem is durable observability after a turn, not the authority to approve a link.
- [AgentPod PR #965](https://github.com/SuperJackfruitLabs/agentpod/pull/965) added addressable session and transcript pages. It is related to deep links, but those links navigate to an owned session view; it did not trigger the deceptive-label/parser failure.
- The rest of AgentPod v0.1.138—token minting and neutral test-fixture names—is unrelated to permission-link integrity.
- SuperMessage v0.1.11 includes #217 in addition to #214–#216. Do not imply that every item in the numbered release belongs to this article’s thread.
- The public PR for #216 notes that another product’s gate links had the same exposure. No corresponding public fix merged in this research window, so the article must not claim that surface was repaired here.

## Survey method and coverage

Research window: **25 November 2026 04:30:16 UTC through 2 December 2026 04:30:16 UTC**.

The scan started at the organisation level rather than with the selected PR:

- enumerated all **17 public SuperJackfruitLabs repositories** through the unauthenticated public GitHub API;
- reviewed default-branch history in the window for every repository with activity;
- reviewed all **60 merged public pull requests** returned for the organisation in the window, including their descriptions and test evidence;
- reviewed all **29 numbered public releases** published in the window;
- read the website’s complete published-blog corpus;
- checked the only other open weekly-article thread and selected a different angle.

The selected thread is unusually well supported: four implementation PRs, two numbered release boundaries, immutable merge commits, producer and consumer code, parser regression cases and a platform rendering test. All citations above are public GitHub or public blog URLs that can be opened without signing in.

## Claims to keep precise in the draft

- Say the deceptive shape was **accepted/displayed by the prior code and found in review**. Do not say it was exploited in production; the public record does not claim that.
- Say different parser families **can resolve the form differently**. Do not generalize that every browser or every mobile platform behaves identically.
- Say unsafe addresses become non-clickable, and that SuperMessage marks a link-bearing preview incomplete when its URL fails validation. Do not say the text is discarded.
- Say AgentPod and SuperMessage enforce the same invariant at separate boundaries. Do not claim they share a parser or identical accepted grammar.
- Say all four selected changes are in numbered releases: AgentPod v0.1.138 and SuperMessage v0.1.11.
- Keep “Reject without Allow” scoped to the permission.v2 notification path described in #215; it is not a universal rule for every notification in the application.
