# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Felix Canvas is pre-1.0: the browser protocol, the op format and the install
settings may change between minor versions. Each release notes the Felix
version it was tested against.

## [Unreleased]

## [0.6.0] - 2026-12-24

### Changed
- Moving from 0.7 keeps no drawings or rooms: Felix 0.8 cannot read them, so start on empty volumes ([self-hosting](docs/self-hosting.md#from-felix-07-to-08)).
- The install, the dev stack and CI run Felix 0.8.1, and the snapshotter uses `felix-client` 0.8.1. The gateway is felix-gateway 0.11.1 and the page uses `felix-gateway-client` 0.11.1. It needs a Felix 0.8 broker and control plane.

## [0.5.0] - 2026-11-19

### Added
- A publish resent after a reconnect carries the page's session name and the edit's seq, and the join asks for the gateway's `idempotent_publish` feature, so a gateway that has it does not append the copy twice (felix-gateway#75). The gateway is felix-gateway 0.10.0 and the page uses `felix-gateway-client` 0.10.0.

### Changed
- The install, the dev stack and CI run Felix 0.7.2, and the snapshotter uses `felix-client` 0.7.2.

### Fixed
- A session no longer sticks on "Catching up" after a leader change: a record read again with more blank offsets before it than its first copy reported now closes the gap instead of being dropped as a duplicate (#117).

## [0.4.0] - 2026-11-09

This release uses Felix 0.7.0 and needs a Felix 0.7 broker and control plane. The compose
install, the Helm chart's CI values and the dev stack run the 0.7.0 images, and the snapshotter
uses `felix-client` 0.7.0. An existing install upgrades its Felix images together with the canvas
images.

### Security
- The `?gateway=` URL override now works only in dev builds. A crafted link could
  otherwise point the session, and the ID token it sends, at another server.

### Added
- A nightly workflow runs the gateway, two-browser and failover checks against Felix main and opens an issue
  labelled `felix-nightly` when they fail.

### Changed
- The broker no longer sets `FELIX_SUB_QUEUE_BOUND=8192` in the dev stack, the compose install or the chart's
  CI values. Felix 0.6.0 makes the shared queues behind a connection wait instead of dropping, so the default
  holds a connection with many subscriptions. A deployment that copied the setting can remove it.
- The broker no longer sets `FELIX_ACK_ON_COMMIT=true`. A durable stream acks after the write by default
  since Felix 0.6.0, and every stream the canvas publishes its changes to is durable. A deployment that copied
  the setting can remove it.
- The docs no longer call the token and token-lifetime settings Felix gaps: Felix now offers what they were for.
- The compose install no longer sets a 30 day token lifetime or asks for a restart within it (#105). The seed
  gives the broker a refresh token (`CANVAS_BROKER_REFRESH_TOKENS`, one per broker) and the broker renews its own
  token from `FELIX_NODE_REFRESH_TOKEN_FILE`; the snapshotter signs in with the `tokens` service when
  `CANVAS_SERVICE_IDP` is set and renews its own. `FELIX_TOKEN_TTL_SECONDS` is gone, so a session's token lasts
  Felix's 15 minutes. The broker's tokens live in a new `broker-tokens` volume that only the seed and the broker
  mount, so the gateway cannot read them; the seed writes them atomically and, with `CANVAS_STATE_DIR_MODE` and
  `CANVAS_TOKEN_FILE_MODE`, as owner-only files. An install that keeps its own copy of the compose file needs the
  new volume and the broker's `FELIX_NODE_TOKEN_FILE` and `FELIX_NODE_REFRESH_TOKEN_FILE` under `/tokens`. The dev
  stack's brokers renew the same way. `certs` deletes the old token files from `state`. The Kubernetes install still sets a 30 day lifetime, because the felix
  chart's credential Secret is read-only.
- The docs no longer say Felix cannot revoke a token. Removing a member deletes their role assignment, which
  Felix 0.6.2 turns into a revocation: the brokers refuse that person's broker tokens and end their streams once
  they next poll the revocation feed.
- The snapshotter's token requests stop when the client aborts them and give up after 15 seconds.
- The gateway is felix-gateway 0.8.0, and the page uses `felix-gateway-client` 0.8.0. The
  releases since 0.3.3 only add opt-in features the canvas does not ask for, so its setup and
  scope file do not change.
- The install, the dev stack and CI run Felix 0.7.0, and the snapshotter uses `felix-client` 0.7.0.

### Fixed
- Joining a room on a replicated Felix 0.6.0 cluster no longer hangs at "Loading the canvas"
  when the room's log ends in a new leader's generation-start record, which holds no change
  and is never delivered. The page now waits only for the offsets Felix says a read will deliver.
- The release workflow now checks `changelog.d` in the tagged commit for leftover fragments, not the one on the branch it runs from.

## [0.3.2] - 2026-10-11

Tested against Felix 0.6.0-preview.7 and felix-gateway 0.3.3, which the
install now pins. Nothing in the canvas's own behavior or settings changes.

### Changed

- The install, the dev stack and CI run Felix 0.6.0-preview.7, and the
  snapshotter uses `felix-client` 0.6.0-preview.7.
- The gateway is felix-gateway 0.3.3, and the page uses `felix-gateway-client`
  0.3.3. Its shared connections now open with a connection-only broker token
  and need Felix 0.6.0-preview.7; the canvas runs per-session connections, so
  its setup does not change.

## [0.3.1] - 2026-10-10

Tested against Felix 0.6.0-preview.5 and felix-gateway 0.3.2, which the
install now pins. A session whose network drops without a close frees its slot
within about 30 seconds, and the failover e2e test no longer fails on a
cluster that has just started.

### Changed

- The gateway is felix-gateway 0.3.2, and the page uses `felix-gateway-client`
  0.3.2. A session whose network drops without a close, such as a laptop going
  to sleep, is now closed after 30 seconds without a word from the browser
  instead of when TCP gives up minutes later, so it no longer holds one of the
  person's 16 session slots meanwhile. `GATEWAY_PING_INTERVAL_S` (5) and
  `GATEWAY_PING_TIMEOUT_S` (30) set the times
  ([GetFelix/felix-gateway#16](https://github.com/GetFelix/felix-gateway/issues/16)).

### Fixed

- The failover e2e test no longer fails now and then on a cluster that has just
  started. Felix places a shard on whichever brokers are live when it is
  created, so a broker that reported in late could be missing from some
  shards, and stopping another one then left those shards without a majority
  ([GetFelix/felix#1151](https://github.com/GetFelix/felix/issues/1151),
  [#1153](https://github.com/GetFelix/felix/issues/1153)). In the three-broker
  dev stack the seed now creates the rooms only once every broker is live, and
  `dev/up.sh --cluster` and the test both check that every shard has all its
  copies.

## [0.3.0] - 2026-10-10

Tested against Felix 0.6.0-preview.5 and felix-gateway 0.3.1, which the
install now pins. The page caps its own writes so fast drawing stays under the
gateway's new limits, a person can have 16 sessions open instead of 8, and the
"Up to date" notice no longer names a stale version after catching up.
Self-service rooms and invite links are new and off by default.

### Added

- Self-service rooms, off unless you turn them on: a signed-in person creates
  a room from the list under the room name, shares invite links that expire
  after `CANVAS_INVITE_TTL_HOURS` or when revoked, removes people and deletes
  the room. The new rooms service runs from the snapshotter image and holds
  the Felix admin credential; the compose install adds it with `rooms.yaml`
  and `CANVAS_INVITE_SECRET`, and the chart with `selfService.enabled`.
  `CANVAS_ROOMS_PER_USER`, `CANVAS_MEMBERS_PER_ROOM` and
  `CANVAS_INVITES_PER_ROOM` set the limits (#79).

### Changed

- The gateway is felix-gateway 0.3.1, and the page uses `felix-gateway-client`
  0.3.1. The gateway now refuses a session's writes past 50 a second (bursts
  of 100), so the page paces its own: ops at most 20 a second with bursts of
  40, a drag waiting on that budget folding into one op per shape, and
  presence at most 25 a second instead of 60. The scope file turns off the
  gateway's per-address session cap, which behind Caddy or an ingress would
  count every browser as the proxy, allows 16 sessions per person instead of
  8, and lets an op carry up to 256 KiB. A
  chart install that sets its own `gateway.scope` should add the same
  `[limits]` settings.
- Built on Felix 0.6.0-preview.5: the dev stack, the compose install and the
  chart's CI run the 0.6.0-preview.5 images. The snapshotter uses
  `felix-client` 0.6.0-preview.4.
- The seed also creates the `canvas.rooms` cache, and the snapshotter folds
  every room listed there besides `CANVAS_ROOMS`, starting and stopping as
  rooms are created and deleted, without a restart (#79).
- `dev/up.sh` and the failover test run on Docker or Podman, and the docs show
  the Podman commands.

### Fixed

- After a slow connection caught up, the notice's "Up to date · version" could
  name the version from the moment of catching up while changes still on their
  way landed under it. It now follows them while it shows.

## [0.2.0] - 2026-10-04

Tested against Felix 0.6.0-preview.2, which the install now pins. Felix images
come from `ghcr.io/getfelix`. Upgrading means renaming any `CANVAS_*` gateway
override to `GATEWAY_*` (see below).

### Changed

- The gateway is now the published felix-gateway 0.1.0. The canvas image is
  built on `ghcr.io/getfelix/felix-gateway:0.1.0`, the page uses
  `felix-gateway-client` from npm, and `gateway/` and `packages/gateway-client/`
  are gone. The gateway reads `GATEWAY_*` variables instead of `CANVAS_*`; the
  compose file and the chart set them, but a gateway override such as
  `gateway.extraEnv` that sets `CANVAS_*` must be renamed. The image's scope
  file moved to `/etc/felix-gateway/scope.toml`.
- The snapshotter uses `felix-client` 0.6.0-preview.2.

## [0.1.0] - 2026-10-03

The first release. Tested against Felix 0.6.0-preview.

### Added

- A stateless Rust gateway that serves the web page and relays each browser's
  WebSocket session to Felix over QUIC. (#2)
- Shapes on a shared canvas: rectangles, ellipses, lines and pen strokes. A
  room's canvas is the fold of its op log in offset order, so browsers that have
  applied the same records hold the same canvas and can confirm it with a state
  hash. Two people can drag the same shape at once. (#29)
- Snapshots and fast joins. A Node snapshotter reads each room's log through a
  Felix consumer group, folds it with the same `model/` code as the browser,
  and keeps the result in the Felix cache. A joining browser draws from the
  snapshot and reads only the changes after it. (#37)
- Live cursors with names, and a member list kept as cache keys with a TTL, so
  a closed or crashed tab drops out on its own. (#36)
- Slow-client isolation and gap recovery. A browser that misses records sees
  the jump in offsets, says it is behind, and catches up to the same canvas
  while everyone else stays live. (#40)
- A history mode that scrubs a room back and forth through every change and
  returns to live without missing anything. (#41)
- Per-room authorization. Browsers sign in through any OpenID Connect provider,
  the gateway exchanges the sign-in for a Felix token narrowed to one room, and
  the broker refuses that token on every other room's streams, counters,
  snapshot and member list. (#39)
- Scale and failover: measured publish latency with 500 viewers, and a
  three-broker setup in which editing carries on when the broker holding a
  room's log is killed, with no acknowledged change lost. (#53)
- Release images `ghcr.io/getfelix/felix-canvas` and
  `ghcr.io/getfelix/felix-canvas-snapshotter` for `linux/amd64` and
  `linux/arm64`, signed with cosign; a Docker Compose install with no database
  beside Felix; a Dex example for your own identity provider; and a Helm chart
  that installs next to the Felix chart. (#51, #52)
- Rich text in text boxes and inside rectangles and ellipses: bold, italic,
  underline, links, four sizes, a colour palette, headings and nested lists.
  Each body is a Yjs document whose updates are ordinary ops on the log, so
  snapshots, rejoin and history cover text too. Two people can type in one box
  at once and see each other's carets. (#56, #57, #58)

### Fixed

- A person's name and colour come from the account they signed in with.
  Two accounts signed in from windows of one browser were shown as one person,
  because the name and identity lived in shared local storage. (#55)
