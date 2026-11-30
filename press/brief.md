# Brief: The server was green. The shipped app still crashed.

## Recommendation

Write the article.

Anchor it on the first macOS release of agent voice calls. In [SuperMessage v0.1.4](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.4), pressing **Call** quit the app even though the public failure record says the server-side path had already succeeded: SuperExchange minted the token, AgentPod approved the membership, the agent joined LiveKit, and the client published its call membership. The failure lived in the final executable. A static libwebrtc dependency contained Objective-C category methods that the source referenced but the app did not link.

The repair is useful beyond this product because it exposes a testing boundary that source-level and service-level checks miss. A native app can compile, link, pass an end-to-end test through a different client, and still ship an invalid artifact. The fix did not stop at adding `-ObjC`; it inspected the shipped universal binary, checked both architecture slices for the required Objective-C methods, and ran that check against the built app in CI. The next release exposed a second artifact-identity failure: calls worked, but macOS asked for microphone permission every time because the app bundle lacked a stable signature. The next repair made bundle identity another executable release invariant.

**Working title:** **The server was green. The shipped app still crashed.**

**Alternative titles:**

- **Test the app you ship, not only the code that built it**
- **The missing methods were in the library—and absent from the app**
- **A successful link is not proof of a complete native artifact**

**One-sentence thesis:** For native applications, release validation must inspect the final artifact for runtime-required code and stable platform identity; source tests, successful compilation and green service integrations cannot prove what the linker and signer actually put in the bundle.

**Why an outside developer should care:** Category-only Objective-C objects, dead stripping, cross-language FFI, universal binaries, code-signing identity and privacy grants are common failure boundaries in Electron, Tauri, Rust, C++, Swift and mixed native applications. The shipped sequence demonstrates a reusable pattern: localize a failure by tracing the last successful cross-service event, inspect the release artifact rather than inferring from source, then encode the discovered binary invariant in CI for every architecture slice.

**Confidence in the angle: high.** The feature releases, production symptom, shipped-binary inspection, linker explanation, merge commits, artifact checks and corrective numbered releases are public. The microphone diagnosis should retain the source's qualification—“most likely”—because the public record says the unsigned bundle strongly explained the repeated prompt but does not present an independent macOS privacy-log proof.

## The story to tell

### 1. Start with the distributed feature that appeared to work

Voice calls were not one pull request. The public release thread crossed four repositories:

1. [SuperDial v0.0.1](https://github.com/SuperJackfruitLabs/superdial/releases/tag/v0.0.1) shipped the MatrixRTC/LiveKit library, end-to-end encrypted media path, agent-side transcribe/turn/speak service, headless test caller and a release image.
2. [SuperExchange v0.0.7](https://github.com/SuperJackfruitLabs/superexchange/releases/tag/v0.0.7) shipped the token exchange and delayed-leave service. It issues a LiveKit token only after AgentPod confirms the caller belongs in the room; a dead client still gets a delayed leave.
3. [AgentPod PR #949](https://github.com/SuperJackfruitLabs/agentpod/pull/949) connected bridge agents to that path: one encrypted `SUPERDIAL` device per agent, membership checks, spoken turns, cancellation and call replies. It merged as [`1df4fdf…`](https://github.com/SuperJackfruitLabs/agentpod/commit/1df4fdf6293955e30f975279f99171565f48db07) and shipped in [AgentPod v0.1.135](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.135).
4. [SuperMessage PR #191](https://github.com/SuperJackfruitLabs/supermessage/pull/191) added the desktop call controller, microphone and speaker path, Calls setting, call bar and cross-platform installer builds. It merged as [`4ccc9a2…`](https://github.com/SuperJackfruitLabs/supermessage/commit/4ccc9a27072cb040456ae60d99bae4609cf8eead) and shipped in SuperMessage v0.1.4.

The public PRs record substantial testing. The call path was exercised end to end with a headless caller: a spoken reply was heard, hanging up stopped a turn, and a killed caller's membership cleared. SuperMessage built macOS, Linux and Windows installers. Its call controller had tests for join/leave races, audio shutdown, stale UI snapshots and the one-call-at-a-time rule. AgentPod's PR records 1,259 matrix-appservice and unit tests after review fixes, plus 21 merge checks.

That evidence matters because the article should not caricature the launch as untested. The interesting lesson is that the tests proved the distributed protocol and still did not prove the macOS release artifact.

### 2. Follow the last successful event instead of blaming the network

[SuperMessage PR #193](https://github.com/SuperJackfruitLabs/supermessage/pull/193) begins with the concrete symptom: in v0.1.4, pressing **Call** quit the macOS app.

The public evidence narrowed the boundary:

- SuperExchange minted the call token.
- AgentPod approved the call.
- The agent joined LiveKit.
- The client published `call.member` successfully.
- The client never connected to LiveKit.

That sequence moved the investigation away from authorization, membership, delayed leave and the agent bridge. The last failure was in client media setup.

This is a useful debugging method for any distributed native client: identify the last externally observed success, then inspect the next local boundary. “The server is green” is not an exoneration of the product; it is a way to shrink the search space.

### 3. Inspect the released executable, not the dependency graph

The v0.1.4 universal app carried names such as `nativeSdpVideoFormat` and `stringForStdString:` but did not carry the libwebrtc Objective-C category implementations behind them. Its `__objc_catlist` contained only one category, Tauri's `swizzle`. When LiveKit built its peer connection factory, the missing category methods became an unrecognized-selector abort.

The source dependency was present. The linker output was incomplete.

The mechanism is specific enough to teach:

- Objective-C categories can live in object files with no referenced class symbol of their own.
- A static archive linker may therefore omit those category-only objects.
- `-ObjC` tells the linker to load Objective-C category objects from static libraries.
- `webrtc-sys` emitted `cargo:rustc-link-arg=-ObjC`, but Cargo applied that to its own target, not automatically to the final application target that needed the methods.

The fix put `-ObjC` in the app's own build script at [`src-tauri/build.rs`](https://github.com/SuperJackfruitLabs/supermessage/blob/61ff45cdb01dca8bc4c7599b96c70729d3f71620/src-tauri/build.rs), where the desktop matrix's `RUSTFLAGS` could not erase it.

Do not turn this into a generic “always pass `-ObjC`” prescription. The general lesson is to place native link requirements at the final-link owner and prove the resulting artifact contains what the runtime will call.

### 4. Turn the forensic check into a release invariant

The durable part of PR #193 is not the one-line link flag. It is [`scripts/check-macos-objc.sh`](https://github.com/SuperJackfruitLabs/supermessage/blob/61ff45cdb01dca8bc4c7599b96c70729d3f71620/scripts/check-macos-objc.sh), which inspects the built app rather than trusting the build graph.

The check:

- opens the executable named by the app's `Info.plist`;
- inspects each architecture slice of the universal binary;
- first looks for a control method so an unreadable metadata dump is not mistaken for a simple missing-category failure;
- requires representative libwebrtc category methods in each slice;
- handles the relative method-list form emitted for arm64 as well as the other form;
- runs in the desktop CI job against the app that will be packaged.

The PR reports that the check failed against both slices of the shipped v0.1.4 binary, then passed against the repaired build. It merged as [`61ff45c…`](https://github.com/SuperJackfruitLabs/supermessage/commit/61ff45cdb01dca8bc4c7599b96c70729d3f71620) with 23 checks passing and shipped in [SuperMessage v0.1.5](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.5).

This is the article's central pattern:

```text
source dependency present
    does not imply
runtime implementation present in final artifact

release gate = inspect each shipped architecture slice
               for the runtime-required invariant
```

### 5. Let the next failure reveal a second kind of artifact identity

V0.1.5 made calls work on macOS, but every call asked for microphone access again. [SuperMessage PR #195](https://github.com/SuperJackfruitLabs/supermessage/pull/195) inspected the released app and found a different final-artifact problem:

- there was no bundle `_CodeSignature`;
- the arm64 executable had only the linker's automatic ad-hoc signature, identified as `supermessage`, with no `Info.plist` bound;
- the x86_64 slice had no signature;
- macOS keeps privacy grants against application code identity, so the public record says the missing stable identity most likely prevented the microphone grant from holding.

The repair set Tauri's macOS `signingIdentity` to `"-"`, producing an ad-hoc signed bundle identified as `dev.supermessage.app`. CI now runs `codesign --verify --deep --strict` and checks each architecture for the bundle identifier, the bound `Info.plist`, and a signature beyond the linker's per-slice automatic one. The configuration is public at [`src-tauri/tauri.conf.json`](https://github.com/SuperJackfruitLabs/supermessage/blob/3d180e3425bbbff280942d886e1fe5e543f36feb/src-tauri/tauri.conf.json); the CI enforcement is in [the workflow at the merge commit](https://github.com/SuperJackfruitLabs/supermessage/blob/3d180e3425bbbff280942d886e1fe5e543f36feb/.github/workflows/ci.yml).

PR #195 merged as [`3d180e3…`](https://github.com/SuperJackfruitLabs/supermessage/commit/3d180e3425bbbff280942d886e1fe5e543f36feb) and shipped in [SuperMessage v0.1.6](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.6).

Keep two qualifications:

- This is ad-hoc bundle signing, not Developer ID signing or notarization.
- An ad-hoc signature can change with a new build, so a new version may still ask once. The claim is persistence for repeated calls in that build, not permanent trust across releases.

### 6. End with an artifact-level release checklist

Offer outside developers a compact model:

```text
PROTOCOL_PROOF
  authorization works
  membership works
  media path works
  cancellation and cleanup work

ARTIFACT_PROOF(target, architecture)
  required runtime methods exist
  application identity is bound to the bundle
  platform verifier accepts the bundle

ship only if both proofs hold
```

Then extract six rules:

1. **Use distributed traces to find the boundary, not to declare victory.** A green server path can isolate a client failure without proving the product works.
2. **Test the packaged executable.** Dependency presence, compilation and successful linking do not prove that dynamically reached implementations survived archive selection and dead stripping.
3. **Check every architecture slice.** Universal binaries can be valid on one architecture and incomplete on another; the metadata format itself can differ by architecture.
4. **Put link requirements at the final-link owner.** A transitive native crate's linker hint may not reach the application target.
5. **Treat code identity as behavior.** On macOS, bundle signing and bound metadata participate in privacy permissions; they are not merely release cosmetics.
6. **Turn each forensic discovery into a CI assertion.** The best regression test names the property that was absent from the shipped artifact, not only the source change that happened to restore it.

## Suggested article structure

1. **Press Call; the app disappears** — the v0.1.4 symptom.
2. **Four repositories, one feature** — SuperDial, SuperExchange, AgentPod and SuperMessage release path.
3. **Everything before media setup was green** — use the public event sequence to localize the fault.
4. **The methods existed in source, not in the app** — category-only static objects and the final linker.
5. **Read both halves of the universal binary** — the artifact check and arm64 relative method lists.
6. **The crash was fixed; the permission still forgot** — the unsigned-bundle diagnosis.
7. **Link completeness and code identity are release behavior** — artifact-level invariants.
8. **Test what ships** — the reusable checklist.

## Release-status ledger

| Piece | Public evidence | Release status | Confidence |
|---|---|---|---|
| MatrixRTC/LiveKit library, agent-side transcribe/turn/speak path and headless caller | [SuperDial v0.0.1](https://github.com/SuperJackfruitLabs/superdial/releases/tag/v0.0.1), [release-kit PR #1](https://github.com/SuperJackfruitLabs/superdial/pull/1) | Numbered release v0.0.1, published 27 Nov 2026 | High |
| LiveKit token exchange, AgentPod membership check and delayed leave | [SuperExchange v0.0.7](https://github.com/SuperJackfruitLabs/superexchange/releases/tag/v0.0.7) | Numbered release v0.0.7, published 27 Nov 2026 | High |
| Bridge agent call device, call membership, spoken turns, cancellation and replies | [AgentPod PR #949](https://github.com/SuperJackfruitLabs/agentpod/pull/949), [merge commit](https://github.com/SuperJackfruitLabs/agentpod/commit/1df4fdf6293955e30f975279f99171565f48db07), [v0.1.135](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.135) | Merged to `main`; included in numbered release v0.1.135 | High |
| Desktop Calls setting, controller, audio path and installers | [SuperMessage PR #191](https://github.com/SuperJackfruitLabs/supermessage/pull/191), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/4ccc9a27072cb040456ae60d99bae4609cf8eead), [v0.1.4](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.4) | Merged to `main`; included in numbered release v0.1.4 | High |
| Missing libwebrtc Objective-C categories repaired and checked per architecture | [SuperMessage PR #193](https://github.com/SuperJackfruitLabs/supermessage/pull/193), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/61ff45cdb01dca8bc4c7599b96c70729d3f71620), [v0.1.5](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.5) | Merged to `main`; included in numbered release v0.1.5 | High |
| App bundle ad-hoc signed and its identity checked for microphone-grant persistence | [SuperMessage PR #195](https://github.com/SuperJackfruitLabs/supermessage/pull/195), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/3d180e3425bbbff280942d886e1fe5e543f36feb), [v0.1.6](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.6) | Merged to `main`; included in numbered release v0.1.6 | High for the bundle facts; medium-high for the causal privacy-grant explanation because the public source says “most likely” |

## Organization-wide scan and novelty check

Research window: **23 November 2026 04:30:50 UTC through 30 November 2026 04:30:50 UTC**.

The scan began at the organization level, not with the voice-call pull requests:

- enumerated all **17 public SuperJackfruitLabs repositories**;
- checked default-branch commits in the exact seven-day window;
- checked public release feeds for every repository, finding **35 numbered releases across 11 repositories**;
- queried merged pull requests for the exact timestamp window, finding **68 merged pull requests**;
- reviewed the release notes, selected PRs, merge commits, tests and changelog material before grouping work by purpose.

The [live public blog index](https://www.superjackfruit.com/blog/) contains no article about SuperDial, agent voice calls, Objective-C category linking, universal-binary inspection, macOS bundle identity or privacy-grant persistence. The existing post “The CLI that could not update itself” concerns the route from published binary to installed binary; this proposed article concerns proving that the installed native artifact contains runtime-required code and a usable platform identity.

The topic also differs from the two other recent unpublished threads found during the novelty check: one covers reusable resource names versus immutable generations, and another covers completeness of a commit-bound multi-platform release set. This brief is about the semantic integrity of one native artifact after it has built and been selected for a release.

## Related shipped work intentionally left out

- **SuperMessage v0.1.4's send-queue repair and account-link callback validation** shipped in the same numbered release but do not participate in the call failure or artifact checks.
- **The many race and cancellation fixes inside SuperMessage #191 and AgentPod #949** are relevant evidence that the protocol was tested. The article should mention representative cases—join/leave ordering, stale call snapshots and turn-specific cancellation—but not become a complete call-protocol changelog. The causal thread here begins where that protocol had succeeded and the macOS artifact failed.
- **SuperMessage v0.1.7 / PR #203** adds OAuth sign-in, lock-screen protections and encryption labels. It is a separate identity and security thread.
- **SuperMessage v0.1.8 / PR #205** repairs encrypted room-list previews after recovery. It does not touch calls or native packaging.
- **SuperMessage #197–#201** cover widget authorization, encryption labels, signed Android APKs and Android test reliability. Android did not build calls in v0.1.4, so those changes are not part of this failure.
- **SuperExchange v0.0.8** fixes Matrix room creation for room version 12 or later. It is a strong standalone compatibility story but not part of token issuance, media setup or the macOS artifact failures.
- **AgentPod v0.1.135's Hermes installation fixes** share a release with calls but solve plugin-version discovery, not the call path.
- **Remote-bench work in AgentPod v0.1.134 and v0.1.136**, the suite-wide Treaty contract rollout, workspace isolation changes, Salaam v0.0.9's sandbox security fix and SuperDispatch's missing-stage-order recovery were all reviewed as other shipped threads. They are omitted because they serve different purposes and would turn this article into a weekly changelog.
- **The earlier “release is a set” thread** concerns whether every promised platform file is present and bound to the correct commit. Cite it nowhere in the eventual public post; this article's distinct question is whether a present macOS file contains the required runtime methods and platform identity.

Within the selected thread, do not omit the enabling releases in SuperDial, SuperExchange and AgentPod. Without them, “the server was green” becomes an unsupported aside rather than a traceable distributed sequence. Do not omit either SuperMessage follow-up: v0.1.5 establishes executable completeness, while v0.1.6 establishes bundle identity.

## Accuracy guardrails for the writer

- Say **v0.1.4 quit when Call was pressed on macOS**. Do not claim the public record contains the operator's crash report; PR #193 explicitly says it was not yet in hand.
- Say the shipped binary evidence was consistent with an Objective-C unrecognized-selector abort and that LiveKit calls the missing category methods during media setup. Do not invent a selector from a crash log.
- Do not say libwebrtc was absent. Its category implementations were absent from the final app even though their method names and the dependency were present.
- Do not imply that compilation failed. The macOS installer built and shipped. This is precisely why the final-artifact check matters.
- Do not prescribe `-ObjC` universally. Explain why it was required for this static-library/category boundary and why the final application target had to own the link argument.
- Preserve the architecture detail: arm64's relative method-list output required a follow-up correction to the checker. A single-slice or single-format check was not sufficient.
- Distinguish the two signatures in PR #195: a linker's automatic per-binary ad-hoc signature is not the same as an ad-hoc signature over the app bundle with its identifier and `Info.plist` bound.
- Call the v0.1.6 app **ad-hoc signed**, not Developer ID signed, notarized or hardened-runtime enabled.
- Say the absent stable bundle identity **most likely** caused the repeated microphone prompt. Do not upgrade that to certainty without additional public evidence.
- Do not claim one permission grant survives every future version. The release notes say a new build may ask once because its ad-hoc signature can change.
- State the mobile boundary: v0.1.4 enabled calls on desktop only; iOS and Android did not build the call feature.
- Keep release status explicit. The call path is in SuperDial v0.0.1, SuperExchange v0.0.7, AgentPod v0.1.135 and SuperMessage v0.1.4; the crash fix is in SuperMessage v0.1.5; the bundle-signing fix is in v0.1.6.
- Use only the public GitHub and blog URLs listed here. Do not include operational identities, private deployment details or unpublished infrastructure.