---
title: Watching agents without giving the browser a shell
description: A browser for live agent work should receive bounded observations—not inherit the worker's filesystem or execution authority.
date: 2026-12-07
draft: false
tags: [agents, engineering, security]
sources:
  - claim: SuperBench v0.0.4 shipped default-off read-only watchers with scoped grants, kernel-enforced read-only sessions, network restrictions and revocation.
    url: https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.4
  - claim: SuperBench v0.0.9 shipped durable, bounded bench event history without lease tokens or file content.
    url: https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.9
  - claim: The Treaty observation contract defines bounded inventory, state, host-total, timeline, tree, diff and log operations with closed refusal codes.
    url: https://github.com/SuperJackfruitLabs/treaty/blob/f7d412c4059edfb79497ccc27e97fa23f8798d8f/docs/2026-11-16-superbench-reader-observations.md
  - claim: The Treaty web-session and observation contracts were merged to the default branch in commit f7d412c.
    url: https://github.com/SuperJackfruitLabs/treaty/commit/f7d412c4059edfb79497ccc27e97fa23f8798d8f
  - claim: SuperBench's host-side observation handler checks current grants and returns bounded typed observations.
    url: https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webapi/observe.go
  - claim: SuperBench filters hidden and reserved paths in the host-side reader.
    url: https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webread/filter.go
  - claim: SuperBench's host-side content reader collapses ignored directories and imposes explicit byte bounds.
    url: https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webread/content.go
  - claim: The first bench-web merge added browser sign-in and the read-only Changes, Timeline, Files and Logs pages.
    url: https://github.com/SuperJackfruitLabs/superbench/commit/05601ea5774d71558ce952aaa6582eb15a5641a9
  - claim: SuperBench tests hostile browser inputs against the web application.
    url: https://github.com/SuperJackfruitLabs/superbench/blob/05601ea5774d71558ce952aaa6582eb15a5641a9/web/app/src/test/hostile.test.ts
  - claim: SuperBench's web-only relay entries carry a key but no principal or grants, and relay connections are audited.
    url: https://github.com/SuperJackfruitLabs/superbench/commit/7e5bbe766dfd36d04f63a5edd6df87068e503ca7
  - claim: SuperBench's multi-host workspace front signs a viewer into several hosts and preserves partial results when one host is unavailable.
    url: https://github.com/SuperJackfruitLabs/superbench/commit/fbb896bd6cbd892240d30128ad1bf3f0cd09e5f7
  - claim: SuperBench v0.0.10 shipped the core browser reader, web-only relay, multi-host front, audit records, service packaging and rollout guide.
    url: https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.10
  - claim: SuperBench v0.0.11 fixed operator host-grant validation and added classified workspace-front logging for failed host doors.
    url: https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.11
  - claim: SuperBench's transactional upgrade command performs preflight, backup, migration, health and lease-holder checks and rolls back executable and state on failure.
    url: https://github.com/SuperJackfruitLabs/superbench/commit/02632690b3798181c1e8f6e462509c319b62df8e
  - claim: SuperBench v0.0.12 shipped the suite frame, readable generated-key identities and rollback-capable deployment path.
    url: https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.12
---

A viewer tried to sign in to a host and got the right public answer: **“Sign-in is not available right now.”** The host door had failed closed. But the workspace front recorded no corresponding explanation—not an unknown relay key, not a host-key mismatch, not an unreachable host.

At the same boundary, a command to add a host-wide read grant for an operator was rejected as `invalid_request`, even though that scope was valid. The browser could refuse access, but one layer disagreed about the authorization vocabulary and another could not tell an operator why the refusal had happened.

Both defects were repaired in [SuperBench v0.0.11](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.11). Neither was a breach or a reported outage. They were more useful than that for understanding what had just shipped: a terminal-first workspace system now had a read-only browser spanning several hosts, and the difficult part was not drawing a file tree. It was carrying identity, scope, bounds, audit and revocation across every hop without turning the browser into another shell.

The central design rule was simple:

> A browser for live work should receive a deliberately smaller observation capability—not inherit the worker's filesystem or execution authority.

Implementing that rule required more than a read-only button.

## Start with observations, not files

The tempting architecture for a workspace browser is also the dangerous one: place a web service near the worker, let it read the worktree and trust the application to display only the right things.

That collapses three decisions into one. The service can reach the filesystem, the browser session can ask the service for data and the interface decides what appears. A bug in the front, an overly broad route or a stale grant can therefore expose whatever the service itself can reach.

SuperBench instead defined a smaller language of observations. The public [Treaty reader contract](https://github.com/SuperJackfruitLabs/treaty/blob/f7d412c4059edfb79497ccc27e97fa23f8798d8f/docs/2026-11-16-superbench-reader-observations.md) names the operations: inventory, current state, host totals, timeline, tree, diff and logs. A diff with no path is a bounded change list; a diff for one path can return bounded bytes. Refusals use closed reason codes rather than forwarding arbitrary host errors.

There is no general `read(path)` for the browser to reinterpret and no command operation hiding behind the page. The surface that shipped in the first `bench-web` merge was a bench list plus Changes, Timeline, Files and Logs ([merge](https://github.com/SuperJackfruitLabs/superbench/commit/05601ea5774d71558ce952aaa6582eb15a5641a9)).

That difference matters. “Read-only” is not a CSS property. It is the absence of mutation and general execution from the capability the host implements.

The contract itself was [merged to Treaty's default branch](https://github.com/SuperJackfruitLabs/treaty/commit/f7d412c4059edfb79497ccc27e97fa23f8798d8f), but it was not in a numbered Treaty release during this work's research window. The implementation did reach a numbered SuperBench release. Keeping those facts separate matters: a public merge and a published contract release are not the same milestone.

## Put the filter beside the authority

Once the API is smaller than the workspace, the next question is where its rules run.

SuperBench put them in the host that owns the workspace. Its observation handler resolves the requested bench, checks the viewer's current grants and dispatches a typed read ([handler](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webapi/observe.go)). Its reader excludes hidden and reserved paths ([filter](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webread/filter.go)) and collapses ignored directories before results leave the authority boundary ([content reader](https://github.com/SuperJackfruitLabs/superbench/blob/9fed80a0768bbcd503b82d3b2beb3d74c11e3b3d/internal/webread/content.go)). That content reader also imposes explicit limits rather than inheriting the size of a file or response.

This is stronger than asking the browser application not to render `.env`, ignored build output or an oversized diff. If data has already crossed into the front end, hiding it in the interface is presentation, not protection. Authority-side filtering makes the unavailable path unavailable to the browser session.

The same principle applies to grants. Opening a web session does not freeze its authority until the cookie expires. The host rechecks whether the current grant still covers the target. When a scope no longer qualifies, the session cannot continue spending yesterday's permission.

This is where earlier SuperBench work became important. [Version 0.0.4](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.4) had already shipped default-off read-only watchers, scoped grants and revocation. A watcher could read without writing, received a separate network namespace and could not reach local Unix or vsock services. Expiry, grant removal, archive, reclaim or transfer could cut that access.

The browser did not invent a second authorization model. It projected the existing read authority into a narrower observation protocol.

## A timeline needs product history

A live page can show current status by asking what exists now. A useful Timeline tab needs something more durable than whatever events remain in a process's memory.

SuperBench [v0.0.9](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.9) shipped a per-bench event history covering creation, setup, ready, lease, release, checkpoint, archive, reclaim, reap and archive refusals. It folds consecutive identical refusals, caps each history at 10,000 events and records neither lease tokens nor file content.

That event log gave SuperBench web a durable Timeline source. It also avoided creating a web-only account of the product. The browser Timeline reads the same durable lifecycle history that other interfaces can consume. When a workspace changes state, there is one bounded record to interpret rather than a page-specific log that can drift from the daemon.

This is an easily missed architectural choice. Read-only products still create pressure for new storage: activity feeds, browser sessions, access logs and derived summaries. Reusing the product's durable history keeps the browser a reader of system truth rather than a parallel narrator.

## Separate the viewer from the route

Reading one local host is only the first case. A useful workspace front needs to show benches from several hosts behind one sign-in.

The naive solution is a powerful service credential: give the front a key that can enter every host and let that identity carry broad read grants. SuperBench split transport from authority instead.

A relay entry names an Ed25519 key, but it has no principal and no grants. It can open only the web subsystem on the fleet listener ([relay merge](https://github.com/SuperJackfruitLabs/superbench/commit/7e5bbe766dfd36d04f63a5edd6df87068e503ca7)). The relay proves that this route may carry web traffic. It does not become the person viewing a bench, and it cannot turn its transport access into general remote access.

The viewer's session and host grants answer the authorization question. Each host session also records how it was opened—through the local socket or a named relay—so a session opened on one path is not a bearer capability another path may reuse. Relay connections are audited, and removing or closing a relay cuts that route.

The multi-host front then signs the viewer into each configured host and merges bounded inventories ([merge](https://github.com/SuperJackfruitLabs/superbench/commit/fbb896bd6cbd892240d30128ad1bf3f0cd09e5f7)). Host-qualified routes preserve which machine owns a bench. Page sizes and concurrency are bounded. If one host is unreachable or refuses the viewer, the others do not disappear with it.

That gives each layer one job:

```text
browser
  -> bench-web viewer session
  -> local socket or web-only relay
  -> host web session with current grants
  -> bounded observation API
  -> host-side filtered workspace view
```

The relay is a route, not a user. The front is an aggregator, not an ambient filesystem reader. The host remains the authority for what may leave.

## Browser authentication is part of the boundary

A narrow API can still be undermined by a careless sign-in surface. The initial browser service included OIDC authorization-code flow with PKCE and a nonce, secure session-cookie handling and short-lived one-use login links for local or private viewers. Public viewers use an issuer; off loopback, the service requires an HTTPS public URL.

The service also runs as a dedicated account. It refuses to run as root or as the daemon's own user, and receives the viewer session needed for the read API rather than the daemon's local authority. Installation adds the binary, account and service without silently enabling the feature.

The implementation tests the ugly paths, not only the successful redirect. Public tests cover [hostile browser inputs](https://github.com/SuperJackfruitLabs/superbench/blob/05601ea5774d71558ce952aaa6582eb15a5641a9/web/app/src/test/hostile.test.ts), [sign-in behavior](https://github.com/SuperJackfruitLabs/superbench/blob/05601ea5774d71558ce952aaa6582eb15a5641a9/internal/webserver/signin_test.go), [one-use links](https://github.com/SuperJackfruitLabs/superbench/blob/05601ea5774d71558ce952aaa6582eb15a5641a9/internal/webapi/weblogin_test.go), [relay access on public listeners](https://github.com/SuperJackfruitLabs/superbench/blob/7e5bbe766dfd36d04f63a5edd6df87068e503ca7/internal/remoteaccess/relay_public_linux_test.go), [grant revocation and host-session cleanup](https://github.com/SuperJackfruitLabs/superbench/blob/fbb896bd6cbd892240d30128ad1bf3f0cd09e5f7/internal/webapi/handler_test.go) and [partial multi-host failure](https://github.com/SuperJackfruitLabs/superbench/blob/fbb896bd6cbd892240d30128ad1bf3f0cd09e5f7/internal/webfront/routes_test.go).

Those tests express the actual security model better than a generic “view only” label. Inputs remain hostile even when the operation is non-mutating. Sessions remain scoped even when navigation is convenient. One failed host remains visible as a failure rather than being erased from the workspace.

## Fail closed, then leave a useful trace

The two v0.0.11 fixes sit at different layers, but they share one lesson: secure refusal must still be coherent and operable.

The grant bug came from disagreement over a valid scope. `bench workspace remote-grant add --scope host` rejected an operator even though operators may hold host scope. The repair accepts that scope for an operator while continuing to refuse it for a coordinator. A permission model only works when its command, schema and enforcement layers use the same vocabulary.

The logging bug preserved the browser's safe response but lost the operator's bounded explanation. An unknown relay key, host-key pin mismatch and unreachable host all reduced to the same public sign-in message, which avoided leaking raw host details. The front, however, wrote no corresponding record. The repair logs one classified line when a host's state changes.

That is the right split. A public viewer does not need internal connection detail. An operator does need enough stable classification to distinguish bad configuration, identity mismatch and absence. “Fail closed” describes the access decision; it should not mean “fail invisibly.”

## Release the operations, not only the page

The complete reader shipped in [SuperBench v0.0.10](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.10): the grant-checked host model, `bench-web`, browser authentication, local key login, public HTTPS mode, web-only relays, multi-host fronts, audit records, service packaging, a health probe and a rollout guide.

It remained off by default. Access requires both activation and a policy `web` block; installing a binary or service unit does not start listening. Older policy is not silently treated as permission.

The following releases made the surface operable rather than merely present. Version 0.0.11 shipped the grant and diagnostic repairs. [Version 0.0.12](https://github.com/SuperJackfruitLabs/superbench/releases/tag/v0.0.12) placed the application in the suite frame, gave generated-key benches readable repository-derived names and tightened phone, desktop and accessibility behavior.

It also shipped one checked deployment path. The transactional upgrade performs preflight, backup, installation, migration, health and lease-holder checks, with executable-and-state rollback when a step fails ([implementation](https://github.com/SuperJackfruitLabs/superbench/commit/02632690b3798181c1e8f6e462509c319b62df8e)). That is not a claim of zero downtime. It is a narrower and more useful promise: the rollout carries explicit checks and a tested way back.

This operational work belongs in the feature story. A browser over active workspaces is not complete when the first page renders. It is complete enough to release when identity, policy, migrations, audit, health and rollback travel with it.

## A checklist for browsers over live work

The same boundary appears in CI viewers, remote development systems, build sandboxes and coding-agent consoles. Before putting one in a browser, ask:

1. **Are the operations explicit?** Prefer named observations over a general file or command channel.
2. **Does filtering happen at the authority boundary?** If the front receives a secret and chooses not to draw it, the boundary has already failed.
3. **Are replies bounded?** Limit bytes, records, pages, fan-out and concurrency where the data originates.
4. **Are grants checked on every read?** A session should not preserve authority that has been revoked or narrowed.
5. **Is transport separate from identity?** A relay or proxy key should not quietly become a universal user.
6. **Are sessions bound to their opening path?** Do not let a session minted through one trusted route become reusable through another.
7. **Are refusals safe for viewers and useful for operators?** Publish closed error classes; log enough classified context to act.
8. **Is the feature opt-in?** Compiled, installed and enabled should be three distinct states when a new listener exposes live work.
9. **Can one failed host remain one failed host?** Preserve partial results and host identity instead of turning a fleet into one all-or-nothing request.
10. **Can the release roll back?** Schema, service and executable changes need a recovery path, not only a deployment command.

A browser is valuable precisely because it makes live work easier to reach. That convenience is also why its capability should be smaller than the system behind it.

SuperBench's reader does not make the browser the worker. It gives the browser a bounded account of the work, keeps authorization with the host and makes every route explain what it is allowed to carry. The page can see the work. It still cannot become the shell.