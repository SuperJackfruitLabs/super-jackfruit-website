# Brief: One call, two planes: how voice reaches an agent

## Recommendation

Write the article, with the new calling architecture—not the macOS launch crash—as the lead.

The useful outside-developer story is how a text-first, encrypted Matrix room became the authority and durable record for a low-latency voice call without forcing Matrix to carry live audio. The shipped design separates the call into two cooperating planes:

- **Matrix is the control and conversation plane:** room membership, call membership, encrypted media-key delivery, transcripts, spoken-message markers and the durable chat record.
- **LiveKit is the media plane:** short-lived, room-scoped access and end-to-end encrypted audio.

Four public projects divide the responsibilities. [SuperMessage v0.1.4](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.4) owns the person's microphone, speaker, call state and UI. [SuperDial v0.0.1](https://github.com/SuperJackfruitLabs/superdial/releases/tag/v0.0.1) is the shared protocol and media library used on both sides. [SuperExchange v0.0.7](https://github.com/SuperJackfruitLabs/superexchange/releases/tag/v0.0.7) exchanges Matrix identity for a narrowly scoped LiveKit token and keeps delayed leave alive. [AgentPod v0.1.135](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.135) decides whether the caller belongs in the agent's room, gives each agent a dedicated encrypted call device and routes spoken turns through the agent's existing session.

That division is the article. The first-release crash and the repeated microphone prompt belong only in a short epilogue about what the architecture's traces did—and did not—prove after launch.

**Working title:** **One call, two planes: how voice reaches an agent**

**Alternative titles:**

- **Matrix for authority, LiveKit for media**
- **How an AI voice call becomes a durable chat conversation**
- **The control plane behind “Call an agent”**

**One-sentence thesis:** A trustworthy agent call needs more than a media socket: keep authorization, membership, encryption keys, transcripts and conversation state in the system that already owns the room, and give the real-time media service only short-lived authority to carry audio.

**Why an outside developer should care:** Adding voice to an existing collaborative product creates several tempting side channels: a second identity model in the media server, transcripts that bypass the conversation record, cancellation that does not stop the agent's work, and ghost participants after a client dies. This launch shows a concrete alternative: use the existing room as authority, bridge only media through the low-latency service, make spoken turns ordinary conversation turns, and design cleanup across both planes.

**Confidence in the angle: high.** The component boundaries, contracts, token flow, identity rules, state transitions, release status and end-to-end tests are described in public releases and merged pull requests. Avoid claiming that MatrixRTC or LiveKit generally mandates this exact split; this is the architecture these releases chose.

## The story to tell

### 1. Begin with the product behavior, then reveal the distributed setup

In [SuperMessage v0.1.4](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.4), a desktop user enables **Voice calls with agents**, opens an agent room and presses **Call**. A bar moves through Connecting, Listening, Thinking and Speaking. The person hears the reply, but the interaction also remains visible in the room: what the person said is posted as their message and marked as spoken.

That behavior spans four releases rather than one feature branch:

1. [SuperDial v0.0.1](https://github.com/SuperJackfruitLabs/superdial/releases/tag/v0.0.1) shipped the shared MatrixRTC/LiveKit protocol, encrypted media, transcript and spoken-message contracts, agent-side speech loop, headless caller and release image.
2. [SuperExchange v0.0.7](https://github.com/SuperJackfruitLabs/superexchange/releases/tag/v0.0.7) shipped the OpenID-to-LiveKit token exchange, the AgentPod membership check and delayed-leave service.
3. [AgentPod PR #949](https://github.com/SuperJackfruitLabs/agentpod/pull/949) connected bridge agents: one encrypted `SUPERDIAL` device per agent, membership authorization, spoken turns, cancellation and call replies. It merged as [`1df4fdf…`](https://github.com/SuperJackfruitLabs/agentpod/commit/1df4fdf6293955e30f975279f99171565f48db07) and shipped in [v0.1.135](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.135).
4. [SuperMessage PR #191](https://github.com/SuperJackfruitLabs/supermessage/pull/191) shipped the desktop controller, native audio, call UI and cross-platform desktop builds. It merged as [`4ccc9a2…`](https://github.com/SuperJackfruitLabs/supermessage/commit/4ccc9a27072cb040456ae60d99bae4609cf8eead) and shipped in [v0.1.4](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.4).

Do not present this as four products for organizational neatness. Explain what trust boundary each one owns.

### 2. Draw the architecture before narrating the request

Use a compact diagram like this:

```text
                 MATRIX: authority + durable conversation

 SuperMessage ── call.member ───────────────► AgentPod
      │               │                         │
      │               │                         ├─ Is this person in
      │               │                         │  this agent room?
      │               │                         ├─ Start/cancel the
      │               │                         │  agent's spoken turn
      │               │                         └─ Keep one encrypted
      │               │                            SUPERDIAL device
      │               │
      ├─ OpenID ─► SuperExchange ◄─ membership decision
      │               │
      │               └─ short-lived, one-room LiveKit token
      │
      ├════════════ encrypted LiveKit audio ════════════┐
      │                                                  │
      ▼                                                  ▼
 person's mic                                      superdial-agent
 and speaker                                       STT → agent → TTS
      │                                                  │
      └── transcript / spoken message via Matrix ────────┘

                 LIVEKIT: low-latency media only
```

The article should repeatedly return to this boundary: **the media service moves audio; it does not decide who belongs in the agent's room or become the durable conversation store.**

### 3. Walk through setup as a chain of narrowed authority

Tell the setup in order from a press of **Call**:

1. **The desktop controller starts locally.** In [SuperMessage PR #191](https://github.com/SuperJackfruitLabs/supermessage/pull/191), `core::calls::controller` sits over two seams: `CallLink` for protocol/network work and `CallAudio` for microphone and speaker work. The call joins before opening audio devices, so a refused call never touches the microphone.
2. **The Matrix room names the conversation.** SuperDial discovers the MatrixRTC transport and publishes `org.matrix.msc3401.call.member`. SuperMessage registers its encrypted to-device handler before joining so a peer key arriving during membership publication is not lost.
3. **Matrix identity is exchanged, not copied blindly.** SuperDial asks the homeserver for OpenID; SuperExchange's `POST /v1/token` validates it and checks that the device belongs to the caller. SuperExchange then asks AgentPod whether that user may join that agent room.
4. **The existing room authority answers.** [AgentPod PR #949](https://github.com/SuperJackfruitLabs/agentpod/pull/949) exposes the membership decision with explicit refusal reasons including `not_member`, `not_agent_room`, `harness_mode` and `calls_disabled`. SuperExchange returns a refusal instead of minting media access when the room authority says no.
5. **The broker mints a narrow media credential.** [SuperExchange v0.0.7](https://github.com/SuperJackfruitLabs/superexchange/releases/tag/v0.0.7) creates a LiveKit identity from the Matrix user and device, derives the media-room name from the Matrix room, and issues a token for one room. The public release records publish, subscribe and the agent-state attribute as the allowed capabilities.
6. **Both peers join encrypted media.** SuperDial generates per-call media keys, sends them Olm-encrypted to each peer's call device, associates them with LiveKit identities and enables end-to-end encryption for 48 kHz mono audio.
7. **The agent joins as an actual encrypted device.** AgentPod keeps one appservice-minted `SUPERDIAL` device per bridge agent. When it sees the person's call membership, it asks `superdial-agent` to join that room as the agent rather than inventing a second unrelated media identity.

The developer lesson is not merely “use two protocols.” It is **reduce authority at every hop**: Matrix authenticates the user, the room owner authorizes room participation, the exchange produces one-purpose media authority, and the media server never becomes the source of truth for conversation membership.

### 4. Show why the transcript returns to the room

The feature could have treated voice as an opaque audio session. Instead, SuperDial defines three distinct Matrix-facing artifacts:

- encrypted per-call media keys sent to devices;
- transcript events for live call coordination;
- a `dev.superdial.spoken` marker on the person's room message.

On the agent side, [AgentPod v0.1.135](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.135) recognizes the spoken marker, runs the text through the agent's normal session with a small spoken-turn prefix, and tees the reply text back to `superdial-agent` to be spoken. The voice turn therefore uses the same conversational context and cancellation machinery as chat instead of creating a parallel voice-only agent session.

This is the architectural payoff:

```text
voice input
  → transcript
  → ordinary room message marked “spoken”
  → existing agent turn
  → reply text
  → speech output
```

The room retains the human-readable interaction while LiveKit carries the time-sensitive audio. Do not claim the room stores raw audio; the public design describes transcripts, markers and messages, not audio archival.

### 5. Treat cancellation and cleanup as cross-plane protocols

The interesting setup work is not only the happy-path join. It is making the two planes converge when operations race or processes die.

**Cancellation:** A hang-up during an agent reply is not complete when the media stream closes. AgentPod's call route maps the named spoken turn to ACP's session cancellation, and a cancelled turn ends silently. The turn id is tied to its room, and cancellation stops only the currently running turn it names.

**Join/leave ordering:** SuperMessage waits for a join to return before leaving if the user hangs up while connecting. It also keeps a prior call in a `leaving` state and prevents a new call from joining until that leave returns. This prevents an older leave from clearing the newer call's membership state key.

**Dead-client cleanup:** Before joining, SuperDial arms a Matrix delayed leave. SuperExchange restarts that delay while LiveKit still observes the participant and sends it when the participant disappears. Thus a killed client eventually leaves even though it cannot execute its own cleanup. [SuperExchange v0.0.7](https://github.com/SuperJackfruitLabs/superexchange/releases/tag/v0.0.7) also guards against webhook replay and a stale session's leave deleting a rejoined live session.

**Bounded waiting:** SuperMessage gives a stuck leave 45 seconds, then drops it so future calls can proceed; the homeserver-side delayed leave remains the recovery path.

Present these as one principle: **when state spans a durable control plane and an ephemeral media plane, every exit needs an owner, an ordering rule and a timeout-backed reconciliation path.**

### 6. Explain the client boundary: protocol, controller, platform audio and UI

[SuperMessage PR #191](https://github.com/SuperJackfruitLabs/supermessage/pull/191) deliberately separates four concerns:

- `superdial::Call` implements the shared MatrixRTC/LiveKit protocol;
- the core controller owns call state and race rules over `CallLink` and `CallAudio` abstractions;
- the Tauri desktop layer owns native microphone/speaker streams and commands;
- the Svelte UI renders snapshots and sends user intent.

Native audio stays outside the webview. The desktop path uses `cpal`; device-native rates and channel layouts are resampled/downmixed to SuperDial's 48 kHz mono, and the speaker buffer is capped at 300 ms. Muting sends silence rather than stopping frames so the agent's utterance detector can still close a turn.

The snapshot stream has its own distributed-systems detail: Tauri does not order a command response against emitted events. Each call snapshot therefore carries an increasing sequence number, and the UI keeps the newest one so a late “Connecting” response cannot overwrite a later “Listening” event.

This section makes the article useful to developers building Tauri, Electron or other mixed native/web clients: place race rules in a testable controller, keep platform audio behind a seam, and make UI snapshots explicitly ordered.

### 7. Use the tests as executable architecture evidence

The article should show how each boundary was tested, rather than listing a total and moving on:

- SuperDial shipped a headless caller and a two-caller integration path.
- AgentPod's [PR #949](https://github.com/SuperJackfruitLabs/agentpod/pull/949) reports real end-to-end calls in which a spoken reply was heard, hang-up cancelled a turn, a killed caller's membership cleared in 23.5 seconds and chat continued to work.
- SuperMessage's [PR #191](https://github.com/SuperJackfruitLabs/supermessage/pull/191) tested the controller's join/leave races, one-call rule, audio shutdown and stale snapshot ordering, and built the macOS, Linux and Windows installers on the labelled pull request.
- SuperExchange's [v0.0.7 release](https://github.com/SuperJackfruitLabs/superexchange/releases/tag/v0.0.7) records tests and fixes for slow membership checks, independent delayed-leave timers, webhook replay, replaced delays and stale sessions.

The end-to-end test is especially valuable because it crosses the same boundary map as the production feature: identity, room authorization, token exchange, encrypted media, speech, agent turn, cancellation and delayed cleanup.

### 8. Keep the launch failures as a short epilogue, not the premise

After the architecture is understood, spend no more than a compact section on what happened in the first macOS builds.

[SuperMessage PR #193](https://github.com/SuperJackfruitLabs/supermessage/pull/193) records that v0.1.4 could complete token issuance, room authorization, agent joining and client membership publication, then quit before the client connected to LiveKit. That event sequence showed the control plane had worked and localized the remaining fault to client media setup. The repair added the final application's `-ObjC` link requirement and a CI check that inspects each universal-binary slice; it merged as [`61ff45c…`](https://github.com/SuperJackfruitLabs/supermessage/commit/61ff45cdb01dca8bc4c7599b96c70729d3f71620) and shipped in [v0.1.5](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.5).

[SuperMessage PR #195](https://github.com/SuperJackfruitLabs/supermessage/pull/195) then addressed repeated microphone prompts by ad-hoc signing the bundle and checking its bound identity; it merged as [`3d180e3…`](https://github.com/SuperJackfruitLabs/supermessage/commit/3d180e3425bbbff280942d886e1fe5e543f36feb) and shipped in [v0.1.6](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.6).

The architectural lesson from these failures is narrow: traces across the setup path can locate the boundary after the last confirmed event, but protocol success does not validate the packaged native client. Do not let linker and signing forensics displace the article's main subject.

## Suggested article structure

1. **Press Call** — the visible experience and the durable spoken message.
2. **One call, two planes** — architecture diagram and trust boundaries.
3. **From Matrix identity to one-room media authority** — setup flow in seven steps.
4. **Why voice returns to chat** — transcripts, spoken markers and the existing agent session.
5. **Hang-up is a distributed operation** — cancellation, delayed leave, races and reconciliation.
6. **A testable desktop client** — controller seams, native audio and ordered UI snapshots.
7. **Test the boundary map** — headless caller and end-to-end evidence.
8. **What the first build taught us** — brief native-artifact epilogue.
9. **A checklist for adding voice to an existing system** — practical takeaways.

## Practical checklist to end with

1. **Choose one source of room authority.** Do not let the media server silently create a second membership model.
2. **Mint narrow media credentials.** Bind identity, room and allowed capabilities; keep them short-lived.
3. **Separate control, media and durable conversation.** Put each kind of state where its guarantees fit.
4. **Make voice turns ordinary application turns.** Preserve context, cancellation and the human-readable record.
5. **Model join and leave as state machines.** Test hung joins, hung leaves, rejoin races and out-of-order UI delivery.
6. **Give dead clients a server-side cleanup path.** A process that vanished cannot run `finally`.
7. **Test the full trust chain.** Identity, authorization, token scope, keys, media, turn execution and cleanup all matter.
8. **Validate the packaged native artifact separately.** Protocol proof and executable proof answer different questions.

## Release-status ledger

| Piece | Public evidence | Release status | Confidence |
|---|---|---|---|
| Shared MatrixRTC/LiveKit protocol, encrypted media, contracts, agent-side speech loop and headless caller | [SuperDial v0.0.1](https://github.com/SuperJackfruitLabs/superdial/releases/tag/v0.0.1), [release merge](https://github.com/SuperJackfruitLabs/superdial/commit/c33092f24c81e4fed33e92d461c1e09a0ac93cd5) | Numbered release v0.0.1, published 27 Nov 2026 | High |
| OpenID-to-LiveKit token exchange, AgentPod membership decision and delayed leave | [SuperExchange v0.0.7](https://github.com/SuperJackfruitLabs/superexchange/releases/tag/v0.0.7), [release merge](https://github.com/SuperJackfruitLabs/superexchange/commit/13450fd1a05427fd2c2bf49abb48eba50a22b2f4) | Numbered release v0.0.7, published 27 Nov 2026 | High |
| Agent call device, room authorization, spoken turns, cancellation and replies | [AgentPod PR #949](https://github.com/SuperJackfruitLabs/agentpod/pull/949), [merge commit](https://github.com/SuperJackfruitLabs/agentpod/commit/1df4fdf6293955e30f975279f99171565f48db07), [v0.1.135](https://github.com/SuperJackfruitLabs/agentpod/releases/tag/v0.1.135) | Merged to `main`; included in numbered release v0.1.135 | High |
| Desktop call controller, native audio, UI and installers | [SuperMessage PR #191](https://github.com/SuperJackfruitLabs/supermessage/pull/191), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/4ccc9a27072cb040456ae60d99bae4609cf8eead), [v0.1.4](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.4) | Merged to `main`; included in numbered release v0.1.4 | High |
| Final-link ownership and per-architecture Objective-C artifact check | [SuperMessage PR #193](https://github.com/SuperJackfruitLabs/supermessage/pull/193), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/61ff45cdb01dca8bc4c7599b96c70729d3f71620), [v0.1.5](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.5) | Merged to `main`; included in numbered release v0.1.5 | High; epilogue only |
| Ad-hoc bundle signing and identity checks for microphone-grant persistence | [SuperMessage PR #195](https://github.com/SuperJackfruitLabs/supermessage/pull/195), [merge commit](https://github.com/SuperJackfruitLabs/supermessage/commit/3d180e3425bbbff280942d886e1fe5e543f36feb), [v0.1.6](https://github.com/SuperJackfruitLabs/supermessage/releases/tag/v0.1.6) | Merged to `main`; included in numbered release v0.1.6 | High for bundle facts; medium-high for the causal privacy explanation because the source says “most likely”; epilogue only |

## Organization-wide scan and novelty check

Research window: **23 November 2026 04:30:50 UTC through 30 November 2026 04:30:50 UTC**.

The original scan began at the organization level, not with the calling pull requests:

- enumerated all **17 public SuperJackfruitLabs repositories**;
- checked default-branch commits in the exact seven-day window;
- checked public release feeds for every repository, finding **35 numbered releases across 11 repositories**;
- queried merged pull requests for the exact timestamp window, finding **68 merged pull requests**;
- reviewed release notes, selected PRs, merge commits, tests and changelog material before grouping work by purpose.

The [public blog index](https://www.superjackfruit.com/blog/) has no article about agent voice calls, MatrixRTC, SuperDial, splitting call authority from media transport, spoken turns or delayed-leave cleanup. The existing post “The CLI that could not update itself” concerns artifact delivery; it does not overlap this architecture.

The topic also differs from the other recent unpublished threads identified in the novelty check: immutable resource generations, complete commit-bound release sets and native artifact validation. This revised angle is specifically about the newly shipped call setup across Matrix, LiveKit and an agent's existing conversation runtime.

## Related shipped work intentionally left out

- **SuperMessage v0.1.4's send-queue repair and account-link callback validation** shipped in the same release but do not participate in call setup.
- **SuperMessage v0.1.5 and v0.1.6** remain only a short epilogue. They validate native artifact completeness and bundle identity, not the distributed call architecture.
- **SuperMessage v0.1.7 / PR #203** adds OAuth sign-in, lock-screen protections and encryption labels. It is a separate identity/security thread.
- **SuperMessage v0.1.8 / PR #205** repairs encrypted room-list previews after recovery. It does not touch calls.
- **SuperMessage #197–#201** cover widget authorization, encryption labels, signed Android APKs and Android test reliability. Mobile did not build calls in v0.1.4.
- **SuperExchange v0.0.8** fixes Matrix room creation for room version 12 or later. It is unrelated to token issuance and call cleanup.
- **AgentPod v0.1.135's Hermes installation fixes** share a release with calls but solve plugin-version discovery rather than the call path.
- **Remote-bench work, Treaty contract rollout, workspace isolation, Salaam sandboxing and SuperDispatch recovery** were reviewed as other shipped threads and omitted because they serve different purposes.

Within the chosen thread, do not omit any of the four enabling releases. Omitting SuperDial hides the shared protocol; omitting SuperExchange hides credential narrowing and cleanup; omitting AgentPod hides room authority and turn execution; omitting SuperMessage hides the client state machine and platform boundary.

## Accuracy guardrails for the writer

- Say **Matrix is the authority/control and durable conversation plane in this design**; do not claim that MatrixRTC universally requires this exact architecture.
- Say **LiveKit carries end-to-end encrypted media with narrowly scoped tokens**; do not imply that LiveKit decides Matrix room membership.
- Distinguish transport authentication from authorization: Matrix OpenID establishes the caller; AgentPod's membership check decides whether that caller belongs in that agent room.
- Do not say audio is stored in Matrix. The public design records transcripts, spoken markers and room messages.
- Do not imply that speech-to-text text bypasses the user. SuperMessage posts what the person said as that person's room message, marked as spoken.
- Say the agent joins with one appservice-minted, encrypted `SUPERDIAL` device per bridge agent. Do not describe it as a generic bot token.
- Preserve the delayed-leave sequence: it is armed before the join, restarted while the participant is present, and remains the fallback when the client dies or a bounded leave is abandoned.
- Do not say mute stops sending media. The desktop sends silence so the turn detector can close an utterance.
- Keep the desktop-only boundary explicit: only the desktop enables the `calls` feature; iOS and Android did not build LiveKit in v0.1.4.
- Treat v0.1.4's macOS crash as an epilogue. Do not restore it as the headline or opening scene.
- If mentioning v0.1.5, say the app quit when **Call** was pressed and that the public evidence was consistent with missing Objective-C category implementations; do not invent a crash log or selector.
- If mentioning v0.1.6, call the app **ad-hoc signed**, not Developer ID signed or notarized, and retain “most likely” for the microphone-permission diagnosis.
- Keep release status explicit: SuperDial v0.0.1, SuperExchange v0.0.7, AgentPod v0.1.135 and SuperMessage v0.1.4 shipped the call architecture; SuperMessage v0.1.5 and v0.1.6 are follow-up native-client fixes.
- Use only the public GitHub and blog URLs listed here. Do not include operational identities, private deployment details or unpublished infrastructure.
