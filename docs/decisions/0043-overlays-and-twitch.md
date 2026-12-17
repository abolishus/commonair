<!--
SPDX-FileCopyrightText: 2026 CommonAir contributors
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# ADR 0043: Overlays and Twitch

- Status: accepted (2026-12-17; the maintainer accepted the recommended answers, see
  [Decisions at acceptance](#decisions-at-acceptance-2026-12-17); the readings of Twitch's terms
  are recorded for post-launch review, as there is no counsel)
- Date: 2026-12-12 (code checked at `38933451`)

## Context

"Overlays that work with Twitch" means two different things:

1. **Twitch-built overlays on CommonAir.** A streamer moving over brings the browser sources in
   their OBS scenes: hand-written chat boxes on tmi.js, alert boxes on EventSub, and widgets
   hosted by services such as StreamElements and Streamlabs.
2. **Twitch activity in CommonAir's overlays.** A streamer who simulcasts to Twitch wants Twitch
   follows, subs and chat in the same alert box and chat box as CommonAir's.

What the code and the outside world have today:

- **Our overlays are our own.** `/overlay/alerts`, `/overlay/chat` and `/overlay/goals`
  (`apps/web/src/routes/overlay.*.tsx`) read `interact.overlays.state` and the SSE stream at
  `/overlay/events` (`infra/caddy/Caddyfile:197`) with the channel's overlay token
  (`packages/contracts/src/api/router.ts:2954`). ADR 0021 keeps that token narrow: it
  authenticates nothing but the overlay state and stream (`services/api/src/overlay/tokens.ts:5-7`).
  Alert types are follow, subscription, tip and raid (`packages/contracts/src/enums.ts:247`).
- **Overlays are composited before ingest.** OBS draws them into the picture, so whatever an
  overlay shows reaches every simulcast destination, Twitch included
  (`SIMULCAST_PLATFORMS`, `packages/contracts/src/enums.ts:47`).
- **The event catalog is modeled on EventSub** (`packages/contracts/src/events.ts:1-9`), and the
  WebSocket at `/eventsub/ws` (ADR 0027 §3) sends Twitch's message shapes, including
  `transport.session_id` and `created_at` (`packages/contracts/src/events.ts:1105-1143`).
- **Subscription management is not Twitch-shaped.** `POST /api/eventsub/subscriptions` takes
  `transport.sessionId` (`packages/contracts/src/api/router.ts:2260`) and answers the camelCase
  `EventSubscription` itself, with no `{ data: [...] }` wrapper and no `cost`
  (`packages/contracts/src/api/entities.ts:893-908`). [Porting from
  Twitch](../developers/porting-from-twitch.md) lists these differences.
- **Browsers can already call the API with a bearer token**: any origin gets
  `Access-Control-Allow-Origin: *` without credentials (`services/api/src/http.ts:153-160`).
- **The IRC gateway speaks Twitch IRC** to tmi.js and other libraries
  (`services/irc/README.md`): the three Twitch capabilities (`services/irc/src/caps.ts:14`),
  anonymous `justinfan` logins (`services/irc/src/session.ts:97`) and the `emotes` tag with our
  emote ids (`services/irc/src/emotes.ts:12`). The harness drives tmi.js against it with only
  the connection's server changed (`harness/src/bots/tmi-bot.ts:245`). But IRC over WebSocket is
  not published: tmi.js connects to `/` on its own hostname, so it needs a Caddy site of its own
  (`docs/deploy/digitalocean.md:217-218`, `infra/README.md:459`).
- **No token fits an overlay with no backend.** Personal tokens are minted only for bot accounts
  (`packages/contracts/src/api/router.ts:357`, `docs/developers/getting-started.md:50-64`), and
  ADR 0027 §1 leaves out the implicit grant that browser-only Twitch overlays use. Poll and
  prediction events need the manage scopes (`packages/contracts/src/events.ts:317`, `:363`).
  Chat boxes need no token: tmi.js reads public chat anonymously.
- **There is no Helix.** Overlays call it for display names, avatars, badge images and emote
  image URLs; ours are not at the URLs Twitch's CDN pattern would build from our ids.
- **Twitch is already an optional adapter** for import (ADR 0031): `OAUTH_TWITCH_CLIENT_ID` and
  secret, `TWITCH_IMPORT_ENABLED` (default false) and `TWITCH_API_BASE_URL` for the harness's
  Helix mock (`packages/config/src/env.ts:181`, `:560`, `:562`). Secrets we must keep are
  encrypted at rest like simulcast stream keys (`packages/db/src/schema/media.ts:224`).
- **Twitch's Terms of Service, §11 "Simulcasting"** (last modified 2026-08-12) allow simulcasting
  on three conditions. The third: the streamer does not use third-party services that combine
  activity from other platforms on their Twitch stream during the simulcast, "such as merging
  chat or other features". Press reports say Twitch eased enforcement in 2026; the written text
  is unchanged.
- **StreamElements custom widgets** are HTML, CSS, JavaScript and a fields JSON. They receive
  `onWidgetLoad`, `onEventReceived` and `onSessionUpdate` window events (listeners such as
  `follower-latest`, `subscriber-latest`, `tip-latest`, `cheer-latest`, `raid-latest`, `message`,
  `delete-message`) and call an `SE_API` object (store, counters, `resumeQueue` and others).

There are no deployments and no third-party apps yet, so every change below is a clean
replacement.

## Decisions

### 1. The bar: change the base URLs and the token

A hand-written Twitch overlay should work after its author changes the hosts it calls and the
token it sends, and nothing else: the same bar [Porting from
Twitch](../developers/porting-from-twitch.md) sets for bots. Overlays that work unmodified are not
a goal: we never answer on Twitch's hostnames or suggest DNS tricks to make them resolve to us.

### 2. A Twitch-compatible read subset at `/api/helix/*`

Only what overlays call, with Twitch's paths, query parameters, field names and `{ data: [...] }`
envelopes, so an overlay swaps `https://api.twitch.tv/helix` for `https://<instance>/api/helix`:

| Path                                                      | For                                         |
| --------------------------------------------------------- | ------------------------------------------- |
| `GET /api/helix/users` (`id`, `login`)                    | display names, avatars                      |
| `GET /api/helix/chat/badges/global`, `/chat/badges`       | badge images                                |
| `GET /api/helix/chat/emotes/global`, `/chat/emotes`       | emote images and the `template` URL pattern |
| `POST`, `GET`, `DELETE /api/helix/eventsub/subscriptions` | subscribing an EventSub WebSocket session   |

- **Subscriptions in Twitch's spelling**: `transport.session_id`, `created_at`, a per-subscription
  `cost` and `total`, `total_cost` and `max_total_cost`. They call the same service as
  `/api/eventsub/subscriptions`, which keeps the native camelCase shape like the rest of the API;
  the SDK does not change.
- **Ids are ours** (UUIDs) and image URLs point at our storage. A Twitch field we have no value
  for is `null` or empty, and the developer docs list which.
- **Same rules as the rest of the API**: bearer tokens through `resolveToken`, the same scopes
  and rate-limit buckets (ADR 0027 §4), and today's CORS with one change: `client-id` joins the
  allowed request headers (`services/api/src/http.ts:168`), because Twitch overlays send it and a
  browser would otherwise fail the preflight. The header is then ignored. Errors use Twitch's
  `{ error, status, message }` body.
- **Contract**: schemas in a new `packages/contracts/src/helix.ts`, written from Twitch's API
  reference into our own fixtures; served as raw routes by `services/api`.
- **Nothing else from Helix.** Writes, moderation and the rest stay on the native API.

### 3. Read-only personal tokens for your own account

**Bots and tokens** gains a read-only token for the signed-in user's own account, limited to
`chat:read`, `channel:read:subscriptions`, `channel:read:tips`, `channel:read:points`,
`channel:read:polls` and `channel:read:predictions`. Lifetime 1 to 365 days, shown once, listed
under **Tokens on your account**, and revoking it closes its sockets as for any token. It has no
app, so it counts against the user's own rate-limit subject (`u:<userId>`,
`services/api/src/lib/orpc.ts:150`), as bot tokens do. Chat boxes do not need it; EventSub
overlays (alerts, goals, polls) do.

- **Why read-only**: the token sits in an overlay URL, and those leak (OBS settings shown on
  stream, shared scene collections). A leaked read-only token cannot post, moderate or change
  anything.
- **New scopes** `channel:read:polls` and `channel:read:predictions` carry Twitch's names (added
  to `TWITCH_SCOPE_MAP` as themselves). Every `channel.poll.*` and `channel.prediction.*` event
  definition changes from the manage scope to the read scope (`packages/contracts/src/events.ts`
  from `:317`), and the subscription check treats the manage scope as implying the read one, so
  existing manage-scoped tokens keep their events.
- **Unchanged**: the overlay token stays as ADR 0021 left it, and the implicit grant stays out
  (ADR 0027 §1). Apps that need more use PKCE or the device flow.

### 4. IRC over WebSocket on port 443 at its own hostname

`IRC_PUBLIC_HOST` equals the web host (`docs/self-hosting/tls.md:104`), whose `/` is the web
app, so the WebSocket needs a hostname of its own: a new `IRC_WS_PUBLIC_HOST`, read from the env
and never written as a literal (install derives it from `--domain`, for example `irc.<domain>`).
A Caddy site for it terminates TLS on 443 and proxies to `irc:6680`. tmi.js then connects with
`server` set to that host, port 443 and `secure: true`, as it does to Twitch's `irc-ws`. Only
`wss` is public; Twitch also accepts nothing else over WebSocket since August 2025.

The cost falls on every operator: one more DNS name and certificate. `scripts/selfhost.sh` offers
the site to every operator (and skips it when the variable is unset, leaving IRC over WebSocket
unpublished as today), and the tofu config adds the DNS record for our instance.

### 5. Hosted overlay services: documentation, not integrations

StreamElements, Streamlabs, Streamer.bot and the like connect to Twitch from their own servers;
only they can add CommonAir. We do not build or maintain per-vendor integrations. A new
`docs/developers/overlays.md` gives overlay authors and those services one page: what to change
(a host table), which token to use, the Helix subset and the events overlays need.

### 6. A StreamElements-compatible widget runtime: deferred

Running pasted widget code with SE's window events and an `SE_API` shim would bring the largest
set of Twitch streamers' custom overlays over, and is the largest piece. Not now. If it is taken
up, a separate ADR must settle at least:

- **A separate registrable domain** for widget pages, not a subdomain of the instance, so
  streamer code can never read the instance's cookies or tokens or pass itself off as the
  instance. That is a second domain for every self-hoster.
- **Abuse**: an instance-run domain that serves arbitrary pages can host phishing or miners.
- **AGENTS.md rule 4**: widgets load fonts and scripts from CDNs. That could be allowed only on
  that domain, whose pages are loaded by the streamer's OBS and never shown to viewers on ours.
- **A moving target**: SE's widget API is a third party's, documented by them and changed at will,
  and emulating a named vendor's API is a naming and terms question.

### 7. Twitch activity is never merged into CommonAir overlays on stream

Since overlays are composited before ingest, a CommonAir overlay that adds Twitch follows, subs or
chat shows combined activity on the Twitch stream whenever the streamer simulcasts to Twitch, and
that is the only time they would want it. §11 names exactly that ("merging chat or other
features"). So:

- **Not offered** while §11 reads as it does on 2026-12-12: no Twitch alerts and no Twitch chat in
  `/overlay/*`.
- **May be built later** as an optional adapter (`TWITCH_ACTIVITY_ENABLED`, default false, plus
  the Twitch OAuth credentials, hidden by the harness `--no-proprietary` profile as the import
  is): Twitch activity in the streamer's own view, meaning the studio
  activity feed and an OBS dock page that is not part of the picture. §11 speaks of the Twitch
  stream, which those are not. Its Twitch token is encrypted at rest; Twitch events stay in memory
  for fan-out and are never written to the events outbox, public EventSub, goals, analytics,
  integrity checks or any append-only column. That is its own unit, when someone asks for it.

### 8. Tell streamers what §11 says when they simulcast to Twitch

CommonAir alerts and chat drawn into a Twitch simulcast are already activity from another platform
on the Twitch stream, and so is a ported Twitch overlay pointed at us (decisions 1 to 4). That is
the streamer's agreement with Twitch, not ours, so nothing is blocked. When a channel has an
enabled Twitch simulcast target, the simulcast section and the overlays page show a plain-words
notice (i18n) linking to Twitch's terms.

### 9. Tests

- **Contract**: the Helix subset's schemas parse our fixtures, and the subscription responses
  carry `session_id` and the cost fields.
- **Integration** (`services/api`): every `/api/helix/*` route with a read-only token; a preflight
  from another origin asking for `client-id`; `Client-Id` ignored; Twitch's error body; read-only
  tokens refused by every procedure that needs a non-read scope; a manage-scoped token still
  receiving poll events; revocation closing an EventSub socket opened with a read-only token.
- **Harness scenario `overlay-twitch-port`**: a browser page running tmi.js (only `server`, `port`
  and `secure` changed) and a hand-written EventSub WebSocket client (only the hosts changed)
  against the stack, with a read-only token; it asserts that a chat line and a follow arrive.
  tmi.js is already a harness dependency.
- **Infra**: the IRC WebSocket site in the Caddy tests and in `selfhost.sh`.

## Consequences

- **Contract step** (orchestrator): `packages/contracts/src/helix.ts`; the two scopes and their
  map entries; the poll and prediction event definitions moved to the read scopes, with
  manage implying read; the read-only token procedure; `IRC_WS_PUBLIC_HOST` in `packages/config`
  and `.env.example`.
- **`services/api`**: the `/api/helix/*` raw routes over the existing EventSub, user, badge and
  emote services; `client-id` in the preflight's allowed headers; the read-only token mint.
- **`apps/web`**: the read-only token form on **Bots and tokens**; the §11 notice; i18n keys.
- **`infra`**: the IRC WebSocket Caddy site, `selfhost.sh` parity (install's `--domain`
  derivation), the DNS record, and `docs/self-hosting/tls.md` for the second certificate.
- **Docs**: `docs/developers/overlays.md` (new). Porting from Twitch gains an Overlays section; its
  EventSub table and `Client-Id` row point at the Helix subset for Twitch's spellings, and its
  "No equivalent yet" Helix line narrows to everything outside the subset.
- **Later, only if decision 7's view is chosen**: a Twitch EventSub client in the worker, an
  encrypted per-channel Twitch token, the studio feed and the OBS dock page, and a Twitch EventSub
  mock beside the harness's Helix mock.
- **Unchanged**: the SDK, the native API's shapes, the overlay token, and our own overlay pages.

## Alternatives considered

- **Twitch's spellings in the native API.** Rejected: the rest of the oRPC API is camelCase and
  unwrapped; one compatibility layer is easier to keep consistent than one API with two
  conventions.
- **Accept the overlay token on `/eventsub/ws` and `/api/helix/*`.** Rejected: ADR 0021 keeps it
  narrow on purpose, and a second token kind in `resolveToken` widens what a leaked overlay URL
  can do.
- **Personal tokens with any scope for your own account.** Rejected: overlay URLs leak; read-only
  bounds the damage, and apps already have PKCE and the device flow.
- **The implicit grant.** Rejected in ADR 0027; read-only tokens cover overlays with no backend.
- **All of Helix.** Rejected: large and moving, and overlays need a handful of reads.
- **On-stream merged overlays as an opt-in with a warning.** Rejected for now: a feature whose
  only use is what §11's written text bars. Revisit if Twitch changes it.
- **Warn on, or block, every overlay while a Twitch target is enabled.** Rejected: the terms bind
  the streamer; one notice where it matters is enough.

## Questions for the maintainer

Recommended answer first.

1. **First units**: decisions 2, 3, 4, 5 and 8; or also decision 7's streamer-only view.
2. **Overlay auth**: read-only personal tokens (decision 3); or the overlay token widened.
3. **IRC over WebSocket** (decision 4): published on its own hostname, at the cost of a second DNS
   name for every operator; or left unpublished, so tmi.js chat boxes cannot connect.
4. **SE widget runtime**: deferred (decision 6); or planned now, with its own ADR and a second
   domain.
5. **Merged on-stream Twitch activity**: not offered (decision 7); or an opt-in behind the §11
   notice.
6. **The §11 notice** (decision 8): yes; or no notice.

## Decisions at acceptance (2026-12-17)

The maintainer accepted the recommended answers:

1. **First units:** decisions 2, 3, 4, 5 and 8. Decision 7's streamer-only view is not built
   now; it would need its own acceptance and the Developer Agreement review below.
2. **Overlay auth:** read-only personal tokens for your own account (decision 3). The overlay
   token keeps its ADR 0021 scope.
3. **IRC over WebSocket:** published on its own hostname, `IRC_WS_PUBLIC_HOST` (decision 4).
   Every operator gains one DNS name and certificate; selfhost.sh skips the site when the variable
   is unset.
4. **StreamElements widget runtime:** deferred (decision 6).
5. **Merged on-stream Twitch activity:** not offered while §11 stands (decision 7).
6. **The §11 notice:** yes (decision 8). It informs and blocks nothing.

## Recorded for post-launch review

- The reading of Twitch's Terms §11 for CommonAir activity on a Twitch simulcast (decision 8) and
  for a streamer-only view of Twitch activity (decision 7).
- Nominative use of "Twitch" and "Helix" in paths and docs (`/api/helix`, `TRADEMARKS.md`).
- Twitch's Developer Agreement data terms, if decision 7's view is built.
- Emulating StreamElements' widget API, if decision 6 is taken up.

## Sources (read 2026-12-12)

- Twitch Terms of Service, §11 Simulcasting, last modified 2026-08-12:
  <https://legal.twitch.com/en/legal/terms-of-service/>
- Twitch EventSub, managing subscriptions and WebSocket limits:
  <https://dev.twitch.tv/docs/eventsub/manage-subscriptions/>
- Twitch IRC lifecycle (non-TLS WebSocket decommissioned 2025-08-15):
  <https://dev.twitch.tv/docs/product-lifecycle/>
- StreamElements custom widget events and `SE_API`:
  <https://docs.streamelements.com/overlays/custom-widget-events>,
  <https://docs.streamelements.com/overlays/custom-widget>
