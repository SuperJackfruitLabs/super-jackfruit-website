# Brief: Watching agents without giving the browser a shell

## Recommendation

Write the article. This is the biggest feature thread shipped in the research window: SuperBench went from command-line and SSH observation to a browser reader that can show active workspaces across several hosts behind one sign-in. It required a durable event history, a public observation contract, a grant-checked read layer, browser authentication, a dedicated web service, a relay restricted to the web subsystem, a multi-host front, audit records, follow-up fixes, a usable application frame and rollback-capable deployment.

The useful story is not “we built a dashboard.” It is how to expose live agent work without turning the browser into another shell or giving a front end ambient access to workspace files. The system sends bounded, typed observations; rechecks the viewer’s grants on each read; filters hidden and ignored content at the host; binds host sessions to the path that opened them; and gives a relay key no principal and no grants. The feature remains off until both activation and policy allow it.

There is also a concrete post-ship failure to open with. After the browser front landed, a host-wide read grant was rejected as `invalid_request` even though operator host scope existed, and a failed host door during sign-in produced only the viewer’s “Sign-in is not available right now”—nothing in the front’s log. Both defects were repaired in the next numbered release. That makes the piece a shipped-feature story with an honest operational seam, not a hypothetical security walkthrough.

**Proposed headline:** **Watching agents without giving the browser a shell**

**Alternative headlines:**

- **A read-only browser for live agent workspaces**
- **The browser can see the work. It still cannot become the worker.**
- **One sign-in, many hosts, no ambient filesystem access**

**One-sentence thesis:** A browser for live work should consume a deliberately smaller observation capability—not inherit the worker’s filesystem or execution authority—and every hop should preserve identity, scope, bounds, audit and revocation.

**Confidence:** High for the chronology, architecture, tests, observed defects and release status. “Biggest” is an editorial judgment, but it is strongly supported by the breadth of the public thread: four consecutive SuperBench releases, a cross-repository contract, multiple large merge trains spanning storage, authorization, protocol, service packaging, UI and deployment, and a new end-user surface.

## Why an outside developer should care

Teams building browser views over CI runners, sandboxes, remote development environments or coding agents face the same trap. It is easy to put a web server beside the worker and let it read the worker’s files. That collapses boundaries: a browser session, a compromised front or a stale grant can inherit far more authority than the page needs.

This implementation offers a reusable decomposition:

1. **Project observations, do not export the workspace.** Inventory, current state, timeline, tree, diff and logs are explicit operations with bounded replies. The browser does not receive a general file handle or command channel.
2. **Filter at the authority boundary.** Hidden and ignored paths are removed where the host reads the workspace. The front cannot ask a more permissive endpoint after the UI decides not to draw something.
3. **Recheck grants per call.** A session is not a permanent snapshot of authority. Reads remain subject to the current grant, and a scope whose grant no longer covers the workspace is closed before reuse.
4. **Separate transport from authority.** A workspace-front relay key has no principal and no grants and can open only the web subsystem. The viewer’s own session and grants determine what can be observed.
5. **Bind sessions to their opener.** A host records whether a web session came through its local socket or a named relay. A session opened on one path is not a bearer capability that another path may reuse.
6. **Fail closed without making failure opaque.** The feature is default-off, older hosts reject unknown policy, and unreachable hosts stay visibly unreachable. The v0.0.11 logging repair shows why a closed refusal still needs an operator trace.
7. **Ship operations with the surface.** A dedicated service account, TLS rules, schema migrations, health probe, audit tables, upgrade/rollback procedure and eventually transactional deployment are part of the feature, not launch-day cleanup.

## The public chronology

### 1. Read-only authority existed before the page

The web front did not begin with HTML. [SuperBench v0.0.4](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.4), merged in [`cc0ccdc`](https://github.com/SuperJackfruitLabs/superbench/commit/cc0ccdc3c97caadc41c39cf1ccf35121eb9a5d30), established default-off read-only watchers, grants, immutable labels and revocation. A watcher can execute reads but cannot write; it gets its own network namespace and cannot reach local Unix or vsock services. Grant removal, expiry, archive, reclaim or transfer cuts it.

[SuperBench v0.0.5](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.5) added the operator key list and credential door, while [v0.0.6](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.6) added default-off OIDC issuers and claim-to-grant rules. These releases are foundation, not the article’s main event: they created scoped remote identity and read authority that the browser work could reuse rather than inventing a second authorization model.

Do not pull [v0.0.7’s public SSH listener](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.7) into the main causal chain. It is adjacent remote-access work, but the browser can serve HTTPS itself or use a web-only relay; public SSH is not required for the selected feature.

### 2. A timeline needed durable history, not whatever remained in memory

[SuperBench merge `8d0c9b1`](https://github.com/SuperJackfruitLabs/superbench/commit/8d0c9b181f5c0c7639ad17f834e11814cf456c4a) added an event log for every bench, and [v0.0.9](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.9) shipped it. The history covers creation, setup, ready, lease, release, checkpoint, archive, reclaim, reap and archive refusals. Consecutive identical refusals fold together; no lease token or file content is recorded; each bench is capped at 10,000 events.

This was explicitly the first step of SuperBench web. It is a useful design choice: the browser’s Timeline tab reads product history, not a new web-only log that can disagree with the command-line view.

The merge added the schema, derivation and pagination tests, including [`internal/benchhistory/list_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/8d0c9b181f5c0c7639ad17f834e11814cf456c4a/internal/benchhistory/list_test.go), [`internal/benchhistory/record_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/8d0c9b181f5c0c7639ad17f834e11814cf456c4a/internal/benchhistory/record_test.go) and state-transition coverage in [`internal/benchstateit/history_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/8d0c9b181f5c0c7639ad17f834e11814cf456c4a/internal/benchstateit/history_test.go).

### 3. The observation boundary became a public contract

[Treaty merge `f7d412c`](https://github.com/SuperJackfruitLabs/treaty/commit/f7d412c4059edfb79497ccc27e97fa23f8798d8f) defined the proposed SuperBench web-session and observation contracts. The operations cover inventory, current state, host totals, timeline, tree, diff and logs. A diff without a path is a bounded change list; a path asks for bytes. Hidden content is unavailable rather than merely hidden by the page. Refusal reasons are closed codes, so raw host errors do not cross the boundary.

Useful immutable sources for the writer:

- [reader-observation contract documentation](https://github.com/SuperJackfruitLabs/treaty/blob/f7d412c4059edfb79497ccc27e97fa23f8798d8f/docs/2026-11-16-superbench-reader-observations.md)
- [observation request schema](https://github.com/SuperJackfruitLabs/treaty/blob/f7d412c4059edfb79497ccc27e97fa23f8798d8f/schemas/superbench/observation-request.v1.json)
- [observation response schema](https://github.com/SuperJackfruitLabs/treaty/blob/f7d412c4059edfb79497ccc27e97fa23f8798d8f/schemas/superbench/observation-response.v1.json)
- [web-session fixtures](https://github.com/SuperJackfruitLabs/treaty/blob/f7d412c4059edfb79497ccc27e97fa23f8798d8f/fixtures/superbench-api/web-sessions.json)
- [producer scenarios](https://github.com/SuperJackfruitLabs/treaty/blob/f7d412c4059edfb79497ccc27e97fa23f8798d8f/fixtures/superbench-api/observation-producer-scenarios.json)

**Release status:** merged to Treaty’s default branch on 3 December 2026. It was **not** in a numbered Treaty release by the end of the research window; Treaty v0.0.28 predates this merge. Preserve that distinction.

### 4. The host exposed a deliberately smaller read model

[SuperBench merge `9fed80a`](https://github.com/SuperJackfruitLabs/superbench/commit/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d) implemented the read side in `benchd` and state schema 34. This was the largest security boundary in the feature: web sessions, grant checks, bounded readers, filters and protocol validation live with the authority that owns the workspace.

The key source seams are:

- [`internal/webapi/observe.go`](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webapi/observe.go), the observation handler;
- [`internal/webread/filter.go`](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webread/filter.go), the host-side filter;
- [`internal/webread/content.go`](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webread/content.go), bounded content reads;
- [`internal/websession/store.go`](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/websession/store.go), session state and limits;
- [`internal/webread/reader_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webread/reader_test.go) and [`internal/webapi/handler_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webapi/handler_test.go), the regression coverage.

The article should emphasize that “read-only” is not a CSS property. The host decides which operations exist, which paths are unavailable, how many records or bytes may leave, and whether the viewer’s current grant still covers the target.

### 5. The browser service shipped sign-in and the first pages

[SuperBench merge `05601ea`](https://github.com/SuperJackfruitLabs/superbench/commit/05601ea5774d71558ce952aaa6582eb15a5641a9) added `bench-web`, browser sign-in and the read-only pages: bench list, Changes, Timeline, Files and Logs, plus a no-access page.

The security and deployment shape is more important than the framework:

- OIDC uses authorization code flow with PKCE and a nonce.
- A valid viewer is quietly renewed before grants lapse.
- The session cookie is Secure, HttpOnly and `SameSite=Lax`; a sibling subdomain cannot set it.
- A listed key can mint a one-use web-login link valid for 60 seconds, but only for local/private/link-local/tailnet viewers.
- Public viewers use an issuer.
- Off loopback, the service requires an HTTPS public URL and can obtain its own ACME certificate.
- `bench-web` runs as a dedicated account, refuses root and the daemon’s own user, and receives only the viewer session needed for the read API.
- The installer adds the binary, account and service but does not enable or start the feature.

The merge’s tests include hostile browser inputs in [`web/app/src/test/hostile.test.ts`](https://github.com/SuperJackfruitLabs/superbench/blob/05601ea5774d71558ce952aaa6582eb15a5641a9/web/app/src/test/hostile.test.ts), sign-in behavior in [`internal/webserver/signin_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/05601ea5774d71558ce952aaa6582eb15a5641a9/internal/webserver/signin_test.go), and one-time links in [`internal/webapi/weblogin_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/05601ea5774d71558ce952aaa6582eb15a5641a9/internal/webapi/weblogin_test.go).

### 6. One front could read several hosts without becoming a universal credential

Two more merge trains completed the feature:

- [`7e5bbe7`](https://github.com/SuperJackfruitLabs/superbench/commit/7e5bbe766dfd36d04f63a5edd6df87068e503ca7) added relay keys and the web-only host door, plus schema 35 audit records.
- [`fbb896b`](https://github.com/SuperJackfruitLabs/superbench/commit/fbb896bd6cbd892240d30128ad1bf3f0cd09e5f7) made one `bench-web` serve a workspace’s hosts behind one sign-in.

A relay entry names an Ed25519 key but deliberately has no principal and no grants. It can reach only the web subsystem, only on the fleet listener. A front signs the viewer into each host and merges bounded inventories; one unreachable or refusing host does not hide the rest. Host-qualified routes preserve which host owns a bench, and reads across hosts have explicit page and concurrency bounds.

Sessions remain attributable. Relay connections are audited, each web session records the opener (`socket` or `relay:<name>`), and closing or removing a relay cuts the path. Tests worth citing include [`internal/remoteaccess/relay_public_linux_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/7e5bbe766dfd36d04f63a5edd6df87068e503ca7/internal/remoteaccess/relay_public_linux_test.go), [`internal/webapi/relay_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/7e5bbe766dfd36d04f63a5edd6df87068e503ca7/internal/webapi/relay_test.go), [`internal/webfront/sessions_test.go`](https://github.com/SuperJackfruitLabs/superbench/blob/fbb896bd6cbd892240d30128ad1bf3f0cd09e5f7/internal/webfront/sessions_test.go) and [`web/app/src/test/workspace.test.ts`](https://github.com/SuperJackfruitLabs/superbench/blob/fbb896bd6cbd892240d30128ad1bf3f0cd09e5f7/web/app/src/test/workspace.test.ts).

### 7. The complete reader shipped in SuperBench v0.0.10

[SuperBench v0.0.10](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.10) is the numbered release boundary for the core browser feature. It includes the host read model, `bench-web`, browser authentication, local key login, public HTTPS mode, web-only relays, multi-host workspace fronts, schemas 34 and 35, audit records, service packaging, a health probe and the rollout guide.

The release remained conservative by default: read access requires both the activation switch and the policy’s `web` block; nothing listens without them. Activated hosts had to stop, back up, install, migrate and restart. Older policy is not silently interpreted as permission.

### 8. The first follow-up release records two real operational failures

[SuperBench merge `42894aa`](https://github.com/SuperJackfruitLabs/superbench/commit/42894aaf586cf3f3ff511ca3c9116339c0e18e35) fixed two defects found after the browser front landed:

1. `bench workspace remote-grant add --scope host` was rejected as `invalid_request`, even though host scope was valid for an operator. The fix accepts it for an operator and still refuses it for a coordinator.
2. When a host door failed during sign-in—unknown relay key, host-key pin mismatch or unreachable host—the viewer saw “Sign-in is not available right now,” but the workspace front logged nothing. It now logs one classified line when a host’s state changes.

Both fixes shipped in [SuperBench v0.0.11](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.11).

Use these as the narrative opening or midpoint. They show two distinct lessons: authorization vocabulary must agree at every layer, and a fail-closed browser message still needs a bounded operator-side explanation. Do not inflate them into an outage; the public record supports specific refused operations and missing diagnostics, not a production incident.

### 9. The feature became operable and recognizably usable

The final work in the window made the browser front a maintained product surface rather than a demo:

- [`4e1fa54`](https://github.com/SuperJackfruitLabs/superbench/commit/4e1fa54f5cf36830471cc89618cab3a03ce38fcd) put SuperBench in the suite frame.
- [`f0e8a2a`](https://github.com/SuperJackfruitLabs/superbench/commit/f0e8a2af77bb9c4306cb7c0ba0c7994ad65b8fa3) named generated-key benches by the repositories they contain and tightened desktop, phone and accessibility behavior.
- [`0263269`](https://github.com/SuperJackfruitLabs/superbench/commit/02632690b3798181c1e8f6e462509c319b62df8e) added one upgrade path for every deployment: preflight, backup, install, migration, health and lease-holder checks, with executable-and-state rollback on failure.

[SuperBench v0.0.12](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.12) shipped all three. A main-branch merge upgrades staging; a tag upgrades the bench host, publishes only after that succeeds, then moves the workspace front to the tagged `bench-web`. The release archive carries the installer and upgrade script it uses, so deployment does not depend on whatever installer happens to be on the host.

Keep the UI and deploy work in the article as the closing act, not as separate headline threads. They answer “could a person actually use and safely roll out the browser reader?” without obscuring the feature’s central authorization boundary.

## Release-status ledger

| Piece | Public evidence | Status at the end of the window | Confidence |
| --- | --- | --- | --- |
| Read-only watcher grants and revocation foundation | [`cc0ccdc`](https://github.com/SuperJackfruitLabs/superbench/commit/cc0ccdc3c97caadc41c39cf1ccf35121eb9a5d30), [v0.0.4](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.4) | Merged to `main`; numbered release v0.0.4 | High |
| Durable bench event history | [`8d0c9b1`](https://github.com/SuperJackfruitLabs/superbench/commit/8d0c9b181f5c0c7639ad17f834e11814cf456c4a), [v0.0.9](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.9) | Merged to `main`; numbered release v0.0.9 | High |
| Web-session and observation contract | [`f7d412c`](https://github.com/SuperJackfruitLabs/treaty/commit/f7d412c4059edfb79497ccc27e97fa23f8798d8f) | Merged to Treaty `main`; **not** in a numbered Treaty release in-window | High |
| Grant-checked host reader and schema 34 | [`9fed80a`](https://github.com/SuperJackfruitLabs/superbench/commit/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d) | Merged to `main`; numbered release v0.0.10 | High |
| `bench-web`, OIDC/key sign-in and read-only pages | [`05601ea`](https://github.com/SuperJackfruitLabs/superbench/commit/05601ea5774d71558ce952aaa6582eb15a5641a9) | Merged to `main`; numbered release v0.0.10 | High |
| Web-only host relay and audit, schema 35 | [`7e5bbe7`](https://github.com/SuperJackfruitLabs/superbench/commit/7e5bbe766dfd36d04f63a5edd6df87068e503ca7) | Merged to `main`; numbered release v0.0.10 | High |
| Multi-host workspace front | [`fbb896b`](https://github.com/SuperJackfruitLabs/superbench/commit/fbb896bd6cbd892240d30128ad1bf3f0cd09e5f7) | Merged to `main`; numbered release v0.0.10 | High |
| Host-grant validation and sign-in failure logging repairs | [`42894aa`](https://github.com/SuperJackfruitLabs/superbench/commit/42894aaf586cf3f3ff511ca3c9116339c0e18e35), [v0.0.11](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.11) | Merged to `main`; numbered release v0.0.11 | High |
| Product frame, readable identities and rollback-capable deployment | [`4e1fa54`](https://github.com/SuperJackfruitLabs/superbench/commit/4e1fa54f5cf36830471cc89618cab3a03ce38fcd), [`f0e8a2a`](https://github.com/SuperJackfruitLabs/superbench/commit/f0e8a2af77bb9c4306cb7c0ba0c7994ad65b8fa3), [`0263269`](https://github.com/SuperJackfruitLabs/superbench/commit/02632690b3798181c1e8f6e462509c319b62df8e), [v0.0.12](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.12) | Merged to `main`; numbered release v0.0.12 | High |

## Suggested article structure

1. **Open on the blank diagnostic.** A viewer saw “Sign-in is not available right now”; the front had no matching log. At the same seam, a valid operator host grant was rejected.
2. **State the bigger feature.** This was not a login-form fix. A terminal-first workspace system had just gained a read-only browser across multiple hosts.
3. **Draw the authority map.** Browser → `bench-web` session → web-only relay or local socket → `benchd` observation API → workspace. Label which component authenticates, authorizes, filters and audits.
4. **Show why the API is smaller than the workspace.** Inventory, now, timeline, tree, diff and logs; no general shell or filesystem capability.
5. **Walk one read.** Resolve viewer, open/renew a host session, recheck scope, produce a bounded observation, filter hidden content, merge host-qualified results.
6. **Explain relay non-authority.** The relay key transports the web subsystem but carries neither a person nor a grant.
7. **Use tests as evidence.** Hostile inputs, hidden paths, grant revocation, public-listener relay refusal, multi-host unreachable behavior and session cleanup.
8. **Return to the defects.** Align scope validation and add a classified log without leaking raw host errors to the viewer.
9. **Finish at release, not merge.** Dedicated account, default-off switches, migrations, health probe, suite frame and rollback-capable deploys through v0.0.12.
10. **Give readers a checklist.** For any browser over live work: explicit observations, authority-side filtering, per-call checks, path-bound sessions, bounded fan-out, auditable refusal classes, opt-in activation and tested rollback.

## Organization-wide survey and novelty check

Research window: **30 November 2026 04:30:16 UTC through 7 December 2026 04:30:16 UTC**.

The organization-wide scan from the first attempt was retained rather than narrowing the search to this feature after feedback:

- all **17 public SuperJackfruitLabs repositories** were enumerated through the logged-out GitHub API;
- default-branch activity was found in the website, AgentPod, SuperMessage, Treaty, SuperExchange and SuperBench;
- **64 public default-branch merge commits** were reviewed in the exact window, including 20 GitHub-native merged pull requests and GitHub-mirror commits for forge-primary repositories;
- **21 numbered releases** were reviewed: AgentPod (2), SuperMessage (3), Treaty (6), SuperExchange (1) and SuperBench (9);
- the website’s complete published-blog corpus was searched again for `bench-web`, “workspace front,” browser-front and read-only-bench coverage; there is none.

No published article covers SuperBench web, its observation boundary, web-only relay or multi-host browser front. [“A name is not a generation”](https://superjackfruit.com/blog/a-name-is-not-a-generation/) discusses SuperBench identity across reclaim and recreation; it does not cover browser observation. [“The contract was wrong, too”](https://superjackfruit.com/blog/the-contract-was-wrong-too/) covers a corrected semantic contract across products; it does not cover this reader architecture. [“AgentPod: a console for the machines agents live on”](https://superjackfruit.com/blog/agentpod-a-console-for-the-machines-agents-live-on/) is about managing agent stations, not reading live SuperBench workspaces.

The open weekly cards propose deceptive approval-link handling and release-artifact completeness. This thread is different from both.

## Related shipped work deliberately left out

- **The 16 KiB request / 42 KB reply failure** from the previous version of this brief remains a strong developer story, but feedback asked for the biggest feature rather than the sharpest isolated failure. It is not a causal part of the browser reader.
- **Deceptive approval links and permission previews** in AgentPod v0.1.138 and SuperMessage v0.1.11 are already the subject of another open weekly card. They solve human approval integrity, not workspace observation.
- **Release-artifact set completeness** is another open weekly card. It concerns build/release gates, not this browser surface.
- **SuperBench v0.0.7’s public SSH listener** is adjacent remote-access work, but a browser front does not depend on public SSH. Pulling it into the article would blur the narrower web-only transport boundary.
- **SuperBench v0.0.8’s repair-marker, large-pack import and public-listener fixes** are substantial but causally separate.
- **AgentPod v0.1.138’s `fleet token --audience`** can supply an OIDC token to SuperBench’s remote credential command. It is useful ecosystem plumbing but not how a person signs into `bench-web`; do not present it as a required browser component.
- **SuperMessage account links, received-file opening and thread display**, **SuperExchange board links and approval read-back**, and later Treaty public-listener contracts are separate user-facing or protocol threads.
- **The website’s publish commits** changed public content in the window, but published articles cannot be topics for “not yet on the blog.”

No causal piece of the selected feature is omitted: authority foundation, event history, public contract, host reader, browser service, authentication, web-only relay, multi-host front, audit, post-ship repairs, product frame, deployment and numbered release boundaries are all represented.

## Accuracy guardrails for the writer

- Call the feature **read-only browser observation**, not a sandbox boundary for hostile code. SuperBench’s own public documentation is careful about what its isolation does and does not prove.
- Do not say the browser can execute commands. The selected shipped pages are bench list, Changes, Timeline, Files and Logs. Plans for live terminal/attach are not evidence that those capabilities shipped in v0.0.10.
- Do not say the relay authenticates a person or carries grants. Its point is the opposite: the relay key identifies a permitted web transport; viewer sessions and host grants carry authority.
- Do not say filtering in the Svelte app protects secrets. The important filtering and bounds live in the host-side reader and protocol.
- Do not describe a web session as irrevocable until expiry. The implementation rechecks grants and closes scopes that no longer qualify.
- State that the feature is **off by default** and needs activation plus policy. A compiled binary or installed unit does not enable access.
- Say the two v0.0.11 defects caused a refused host-scope request and missing front-side diagnostic. Do not claim breach, data exposure, production outage or lost work.
- Say Treaty’s web observation contract was **merged to the default branch but not in a numbered Treaty release in-window**.
- Keep forge-primary source citations on the logged-out GitHub mirror’s commit and file URLs, as this brief does.
- Do not turn the v0.0.12 deployment path into a generic zero-downtime claim. The public evidence supports checked upgrade, health/lease verification and rollback on failure.
- Avoid internal names, machinery, hosts, cards or teams. The article should stand entirely on the public repository record above.
