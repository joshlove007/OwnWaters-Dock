# Dock protocol

| | |
|---|---|
| Document revision | **1.8.1** (see [Changes](#changes)) |
| Wire version | **1** |
| Status | Version 1 final since 2026-12-21. Revision 1.1.0, 2026-12-22, adds the docked layout principle, surfaces, status reads, re-approval in place, the `agent` field and a framed-password exception (§12.2), and withdraws one browser permission (§17). Revision 1.2.0, 2026-12-22, adds gated docking for apps the host's own gate serves (§13.7), badges without a loaded frame (§8.5) and typed surface subjects (§8.3). Revision 1.2.1 records the move to this repository. Revision 1.2.2 clarifies the approval page's CSP for the validated pairing return. Revision 1.3.0 adds per-host full-app framing (§12.2) and a host tab address in `dock:welcome` (§8.1). Revision 1.4.0 adds the `admin.group` surface and the manifest's manage links (§11.5). Revision 1.5.0 adds the `changes` capability: an app's hint that it saved a user or group (§8.2). Revision 1.6.0 lets framed step-up follow the app's own step-up setting, keeping the click guard (§12.2). Revision 1.7.0 lets the pairing start carry two optional things, a wish for full-app framing and the tab's path (§10.2), and says when that wish may start ticked (§12.2) and what "same site" then means (§13.1). Revision 1.8.0 adds `dock:dialog`, a surface's "a box is open" hint (§8.2), lets a framing change that only tightens follow the app's own step-up setting (§12.2), and clarifies manage links that come with new grants (§11.5) and the gate's framing setting (§13.7). Revision 1.8.1 says exactly which links wait for which surface (§11.5) and that every load ends the dimming (§8.2) |
| Licence | Apache-2.0 (this document, the schema and `dock.js`) |
| Files | `protocol.md` (this document), `dock-app.schema.json` (manifest schema), `example-dock-app.json`, at the root of this repository; planned: `dock.js` (helper), `conformance.md` |
| Where it lives | [joshlove007/OwnWaters-Dock](https://github.com/joshlove007/OwnWaters-Dock), the Dock repository of OwnWaters. It moved here unchanged from HomePort's `docs/dock/` after revision 1.2.0 merged. Implementations link here rather than keep their own copy (a pinned copy may remain only as test data). Every link inside this repository is relative (§19) |
| Implementations | Host: HomePort. Apps: SHIP; Rigging (planned, docked gated, §13.7). Each records the wire version and document revision it implements in its own docs (SHIP in `docs/integration-contract.md`) |

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, MAY and RECOMMENDED are used as in RFC 2119 and RFC 8174.
Sections 14 and 18, Changes and Appendix A are informative. Everything else is normative.

---

## 1. What it is

The Dock protocol lets a web app shown in an iframe tab of a portal (the **host**) feel like part of the portal. It's
small and data-only, and runs over `window.postMessage`.
- An app that implements the protocol is a **dockable app**.
- Once it's paired with a host and shown in one of the host's tabs, it's a **docked app**.

What people get:
- **One top bar**, the host's. The docked app draws no app bar of its own.
- **The app's sections live in the host's bar.** A flat list (for example "My profile · People · Admin"), with the
  current one highlighted.
- **One Ctrl+K.** The host's palette also lists the app's pages and search results under the tab's name. Ctrl+K pressed
  inside the app opens the host's palette.
- **One theme.** The host's light or dark mode applies inside the app, unless the app opts out.
- **Deep links and history.** The host's address reflects the app's page, so refresh, Back, Forward and bookmarks work.
- **Badges.** The app can flag its tab, for example "Recovery not set up", and since 1.2 also while the tab isn't open
  (§8.5).
- **Surfaces.** Small, borderless frames of the app inside the host's own pages, such as the app's password card on the
  host's account page, or its directory actions in the host's user editor (§8.3).

An app can implement **any subset** of the capabilities, for example theme only, or theme and badges, and everything
else keeps working.

## 2. Principles

1. **Data only.** No message carries HTML, script, CSS, colours, images or absolute URLs. App paths are relative to
   the sender's app origin; the host's optional tab references in `dock:welcome` are relative to the host origin
   (§9.1). The one colour is `dock:theme`'s optional accent: a validated `#rrggbb` value the app derives its own
   tokens from (§8.1).
2. **The app never loads host code.**
   - Apps MUST NOT load scripts, styles, workers or frames from a host.
   - That includes `dock.js`: apps vendor a pinned copy and serve it from their own origin (§15).
3. **The host never touches the app's traffic.**
   - The host MUST load the app straight from the app's own origin.
   - It MUST NOT proxy the app, inject anything into it, or put it behind the host's access gate.
   - **Gated docking** (since 1.2, §13.7) is the one exception, and it isn't a way round this rule. It's for an app
     the host's own gate already serves, so the host already sees every byte. The app's manifest must allow it
     (`embed.hostGate`, §11.2), both admins acknowledge that docking then adds no separation, and the gate changes
     nothing in the app's responses beyond the few things §13.7 lists.
4. **Standalone stays untouched.**
   - The app opened directly behaves exactly as without Dock.
   - The app framed by a host that doesn't dock it MAY show its own compact section row inside its page. That's the
     app's choice, and the host adds nothing.
   - Host tabs for apps that don't dock behave as before.
5. **Least privilege, approved at both ends.**
   - Every capability is offered by the app, implemented by the host, and approved by the host's admin and the app's
     admin at pairing (§10).
   - Anything not granted is ignored.
6. **Ignore the unknown.** Unknown message types, fields and tokens are ignored, never treated as errors, except where a
   message's own row says otherwise (since 1.5, only `dock:changed`).
7. **Isolation by default.** Host and app are separate origins with separate sessions, and neither sees the other's
   credentials (§13). In a gated docking (§13.7) the host, as the app's proxy, sees the app's traffic, credentials
   included; the app still never sees the host's.
8. **One product when docked, two when not** (since 1.1).
   - After a valid `dock:welcome` inside a paired host's frame, the app SHOULD render a **docked layout**: no app bar
     or branding chrome of its own, the host's theme (§8.1), a transparent page background, and compact spacing, so
     it reads as part of the host.
   - Standalone or in a popup, it renders its full standalone layout. Framed without a handshake, it behaves as §2.4
     and §7.5 describe.
   - Surfaces (§8.3) always use the docked layout.
   - Navigation in a docked app stays in the dock: its links move the docked frame, never a new window, except to the
     pages the app keeps at the top level (§12.2). A surface's links go to the docked tab through `dock:open`, except
     those same top-level pages, which open at the top level as they would from the docked tab.
   - Since 1.3, when the app's admin enables **full-app framing** for that host (§12.2), the app MUST NOT reserve
     ordinary app pages or actions for a standalone window solely because they are sensitive. Pairing approval stays
     top-level; sign-in owned by a third party stays top-level only when that provider refuses to frame it. The
     feature is opt-in per paired host; the legacy 1.1 exception and 1.0 defaults remain unchanged for other hosts.
   -    The host, for its part, shows the app's page title and sections in its own chrome (§8.2), drops its "not loading"
     hints once the app has said hello, and lifts its loading cover at the first `dock:location` or after 1.5 s (§7.6).

## 3. When an app is docked

All of these MUST hold:

1. **Framing is allowed.** The app's CSP `frame-ancestors` lists the host's origin, normally added by pairing (§10).
2. **The page is framed.**
   - The app's server MAY use `Sec-Fetch-Dest: iframe` to render a frameless layout from the first byte.
   - In the browser, `window.top !== window.self`.
   - The host sets `name="dock-v1"` on the iframe. The app MAY read `window.name` from a small, synchronous, same-origin
     script in `<head>` (never inline) as a **hint** that a Dock host is likely. For example, it can keep its own
     section row hidden while the handshake runs (§7).
   - The hint grants nothing.
3. **The handshake succeeds** (§7). Until it does, and if it never does, the app behaves as if framed by a host that
   doesn't dock it.

## 4. Versioning

- **Wire version.** An integer; this document defines **1**.
  - Every message carries it in `dock`.
  - The app lists the versions it speaks in `supportedVersions`, both in `dock:hello` and in the manifest.
  - The host picks the highest common version and returns it in `dock:welcome.version`.
  - After that, both sides write that version in `dock`.
- **Document revision** (`1.0`, `1.1`, …).
  - Revisions are additive only: new optional messages, fields, capabilities or registered tokens.
  - They never change the wire version, because receivers ignore what they don't know.
  - A third number (`1.0.1`) marks clarifications of existing text, with no new message, field or token.
  - One relaxation is allowed without a new wire version (since 1.6): §12.2 lets an app's framed step-up follow the
    app's own step-up setting, as at the top level. Hosts need no change for it. It never weakens the click guard, the
    visibility fallback, the second factor a step-up uses, or the rule that weakening the setting itself asks for a
    new step-up for that change. Any other weakening of §12 needs its own revision with the same scrutiny. The same revision makes the click guard stricter (§12.2), which apps adopt with it.
  - A second relaxation is allowed without a new wire version (since 1.7): full-app framing MAY start ticked on the app's
    approval page for a new pairing, only under every condition in §12.2. It's still the app's admin who decides, on
    that page, and an app that keeps it unticked conforms.
  - A third relaxation is allowed without a new wire version (since 1.8): a framing change that only tightens, judged on
    the stored result (§12.2), follows the app's own step-up setting instead of always asking for a new step-up.
    Anything else still always asks. An app that keeps asking for every framing change conforms.
  - One narrowing is allowed without a new wire version: a revision MAY withdraw a grantable browser permission
    (§17). Hosts then stop granting it and drop it from stored pairings, which only takes a feature away from the
    frame's `allow`.
- **Breaking changes.** A breaking change needs wire version 2. Implementations SHOULD keep speaking 1 for at least
  one release after they add 2.
- **Independence.** The protocol's versions are independent of any host's or app's own version.

## 5. Capabilities

| Token | Enables | Notes |
|---|---|---|
| `theme` | host → app `dock:theme`, and `theme` in `dock:welcome` | Leaving it out opts the app out of the host's theme. The host never sends theme messages to that app |
| `navigate` | app → host `dock:location`; host → app `dock:navigate`; the host's deep links | Address sync, Back and Forward, bookmarks |
| `sections` | app → host `dock:sections` | The app's sections in the host's bar; optional section icons since 1.3 |
| `badge` | app → host `dock:badge`; since 1.2, the host's browser reads the app's badges over HTTP (§8.5) when the manifest declares `badges` | A marker on the app's tab, also while the tab isn't open |
| `search` | host → app `dock:search`; app → host `dock:results` | Sends what the user types in the host's search to the app (§12.4) |
| `shortcuts` | app → host `dock:shortcut` | Ctrl+K inside the app opens the host's palette |
| `surfaces` | surface frames (§8.3): app → host `dock:resize`, `dock:open` and, since 1.8, `dock:dialog`; host → app `dock:context` | Granted per surface at pairing (§10). Since 1.1 |
| `changes` | app → host `dock:changed` | A hint that the app saved a user or group, so the host reads its own copy again (§8.2). Since 1.5 |
| `status` | the host's browser reads account status from the app over HTTP (§8.4), not `postMessage` | Read-only: the signed-in person's own, and the accounts they may manage in the app where it allows its admin areas for that host. Since 1.1 |

`dock:hello` and `dock:welcome` are always allowed. A host MAY implement fewer capabilities than an app offers, and the
other way round.

## 6. Envelope, delivery and limits

Every message is a plain, JSON-compatible object:

```json
{ "dock": 1, "type": "dock:<name>", "...": "the fields of that type" }
```

**Sending.** Use `postMessage(message, exactTargetOrigin)`:
- the app posts to `window.parent` with the host's origin;
- the host posts to the docked frame's `contentWindow` with the app's origin;
- `"*"` MUST NOT be used.

**Receiving.** A message is processed only if **all** of these hold; otherwise it's dropped silently.
- `event.origin` is exactly the partner origin:
  - for the app, a host origin it's paired with;
  - for the host, the docked tab's origin.

  `"null"` never matches.
- `event.source` is exactly the partner window:
  - for the app, `window.parent`;
  - for the host, that tab's iframe `contentWindow`, or that surface frame's (§8.3).

  The host applies every effect **only to that tab or surface frame**. Messages from nested frames are dropped.
- `dock` is an integer the receiver supports, and `type` is a string starting with `dock:`.
- After the handshake, `type` belongs to a **granted** capability, or is `dock:hello` or `dock:welcome`.
- The serialized size is at most **16 KiB**.
- Fields have the types and limits below. A field with the wrong type drops the whole message. Unknown fields are
  ignored, except where a message's own row says otherwise (since 1.5, only `dock:changed`, §8.2).

**Text.** This applies to labels, titles and details. The receiver:
- replaces tab, LF and CR with a space, and removes the other C0 and C1 control characters;
- removes bidi overrides and isolates (U+202A–U+202E, U+2066–U+2069);
- removes zero-width characters (U+200B–U+200F, U+FEFF);
- collapses whitespace and trims;
- drops the item if the text is then empty.

Text MUST be rendered as text only, for example with `textContent`, never as HTML.

**Limits.**

| Field | Limit |
|---|---|
| `app.name`, `host.name`, section and result `label` | 40 characters |
| `app.version` | 32 characters |
| `title` (location) | 120 characters |
| result `detail` | 80 characters |
| badge `label` | 60 characters |
| `query` | 100 characters |
| paths | 2,048 characters (§9) |
| ids and tokens | `^[a-z0-9][a-z0-9._-]{0,63}$` |
| `requestId` | `^[A-Za-z0-9_-]{1,32}$` |
| sections | 8 |
| results | 20, or fewer when the manifest says so |
| `capabilities` | 16 |
| `supportedVersions` | 8 |
| surfaces in the manifest | 8 |
| surface names | ids and tokens, as above |
| `minHeight` | 0 to 2,000 (CSS pixels) |
| `height` (resize) | an integer from 0 to 100,000; the host clamps it (§8.3) |
| `accent` | `^#[0-9a-f]{6}$` |
| section `icon` (since 1.3) | A path (§9), at most 2,048 characters, with no query or fragment; must match the same section's manifest icon |
| `host.tab`, `host.tabPath` (since 1.3) | A string of at most 256 characters, checked as a host-relative reference (§9.1); `tabPath` contains the literal `{path}` exactly once |
| `fullApp` (since 1.3) | Boolean in `dock:hello` (the app's current per-host framing choice); in pairing returns, only the literal `1` means true, `0` means false, and missing or other values mean unknown |
| `status` ids | 100 a request |
| `subject.id` | By `kind` (§17). `user` and, since 1.4, `group`: the object's `objectGUID` in the 36-character form `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`, lower case, in the byte order Windows and .NET (`new Guid(byte[])`) use: the first three groups are little-endian. The stored bytes `01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10` are written `04030201-0605-0807-090a-0b0c0d0e0f10`. Since 1.2: `container`, the container's name as Docker shows it, without a leading `/`, case-sensitive (`^[a-zA-Z0-9][a-zA-Z0-9_.-]{0,127}$`), never its id, which changes whenever the container is recreated. A name is unique on one Docker host only: an app that sees it on several asks which one, inside the surface; `project`, an id as for ids and tokens above; `hostname`, a DNS name of at most 253 characters, lower case, without a trailing dot or a port, internationalised names in their `xn--` form, each label 1 to 63 of `a-z`, `0-9` and `-`, not starting or ending with `-`, and not an IP address (the last label isn't all digits) |
| `subjects` (a surface's, §8.3) | 4 kinds |
| badges in a badges read (§8.5) | 8 |

**Rates.** The receiver enforces these and drops anything over the limit silently.

| Direction | Limit |
|---|---|
| App → host, all messages | 20 a second, bursts of up to 40, per frame (the docked tab's, and each surface frame's) |
| `dock:hello` | 5 per document |
| `dock:badge` | 1 a second |
| `dock:location` | 10 a second |
| `dock:shortcut` | 2 a second |
| `dock:search` | 4 a second, with one in flight per app. The app MAY set a lower limit, but not below 2 a second |
| `dock:navigate` | 4 a second |
| `dock:resize` | 10 a second, per surface frame |
| `dock:open` | 2 a second, per app origin |
| `dock:changed` (since 1.5) | 2 a second, per frame. Unlike the other rows, what's limited beyond that is the host's reads, not the messages: §8.2 |
| `dock:dialog` (since 1.8) | 2 a second, per surface frame |

## 7. Handshake

1. **Hello.** On each document load in a frame, the app sends `dock:hello` to **each** host origin it's paired with.
   - The browser delivers it only to the real parent.
   - The app repeats it at 0, 500 and 1,000 ms until a `dock:welcome` arrives.
2. **Welcome.** The host answers **every** valid hello with `dock:welcome`.
   - It picks the highest common version.
   - It grants the intersection of the app's `capabilities`, the host's own, and the grants recorded at pairing on
     both sides.
   - A repeated hello gets the same answer.
   - Since 1.3, a host that opens status sign-in in the docked tab MUST remember a valid `fullApp` report for that
     exact paired origin (not as a grant), including explicit `false`; it ignores the field in surface frames. An omitted
     field in a hello leaves a previously known value alone, but never creates an opt-in if none is known. Unpairing
     clears it.
3. **No common version.** The host doesn't answer, and the app behaves as if framed by a host that doesn't dock it.
4. **After welcome**, the app:
   - applies `welcome.theme`, if `theme` was granted;
   - validates `host.tab` and `host.tabPath` (§9.1) if present; they are hints only, not a command to navigate;
   - hides any frame-only section row, but only if `sections` was granted (otherwise the host has no live sections to
     show, and the app keeps its own row);
   - sends its current `dock:location` and its live `dock:sections` straight away, if those were granted (an empty
     section list when signed out).
5. **No welcome.** If no `dock:welcome` arrives within 1.5 s of the first hello, the app MAY show its own compact
   section row.
6. **Host presentation.**
   - The host SHOULD keep the docked pane covered by its own loading state until the first `dock:location` arrives,
     for at most 1.5 s, so neither a wrong theme nor the app's frame-only row ever flashes.
   - A valid hello proves the app loaded, so no separate reachability check is needed, and the host SHOULD NOT show
     its own "not loading" hints for that document.
   - If no hello arrives within 4 s of the frame's `load` event, the host SHOULD offer "Open in a new window". The usual
     causes: framing was refused, pairing was removed, or the app doesn't dock.
7. **New documents.** Each new document in the frame repeats the handshake. The host resets that tab's sections and
   badge until new ones arrive.
8. **Surface frames** (§8.3) run their own handshake per document, as in steps 1 and 2, bound to that frame's `source`
   window. Several frames of one app on a host page never share a handshake, grants or messages.

## 8. Messages

### 8.1 Host → app

| Type | Fields | Capability | App behaviour |
|---|---|---|---|
| `dock:welcome` | `version` (integer), `host: { name, tab?: string, tabPath?: string }`, `granted: [token…]`, `theme?: { mode, accent? }`, `subject?: { kind: "user", id }` | always | <ul><li>Records the version and grants, and from then on sends only granted types.</li><li>Applies `theme` if `theme` was granted.</li><li>Sends `dock:location` and `dock:sections`.</li><li>`subject` (since 1.1) names the host's signed-in person by `objectGUID` (§6), as an **account-mismatch hint, never authorization**. When the app's own session belongs to someone else, the app says "You're signed in to <app> as <name>" with "Switch account", instead of showing that account inside the host. The host omits it for accounts that aren't from the directory, and sends it only when its admin chose to at pairing (§10.1).</li><li>`tab` and `tabPath` (since 1.3) are optional host-relative tab links (§9.1), sent only for a docked tab frame, never for a surface frame. The app MAY use them for its admin's explicit "open inside this host" preference. They are hints, not a grant or an instruction to navigate.</li></ul> |
| `dock:theme` | `mode`: `"light"` or `"dark"`; `accent?` (since 1.1) | `theme` | <ul><li>Applies the mode to this page only, without changing the app's stored preference.</li><li>The host resolves its own "system" setting before sending.</li><li>`accent` is the host's accent colour, `#rrggbb` in lower case (§6). The app derives its own accent tokens from it, keeping its contrast rules, and ignores a value that doesn't match. Without it, the app uses its own accent.</li></ul> |
| `dock:navigate` | `path` (§9) | `navigate` | <ul><li>Validates the path (§9), then navigates inside the app; otherwise ignores it.</li><li>The app MUST ignore host navigation to:<ul><li>its pairing approval page, including the page where it decides whether to frame the host (§10);</li><li>third-party sign-in the provider refuses to frame;</li><li>sign-out; this is a host-initiated action, not a ban on the app's own sign-out button in a frame;</li><li>an action parameter that opens a dialog or acts by itself (for example `?do=`);</li><li>without full-app framing (§12.2), all password-taking and other never-framed pages as in §12.2; with the 1.1 exception only, its own password-change and account pages are allowed, but sign-in, links that set a password and registration stay denied.</li></ul></li><li>With full-app framing, the app MAY navigate to its own sign-in, registration, password reset, setup, trust settings and session revocation, subject to its own authorization and the limits on host-initiated actions above.</li></ul> |
| `dock:search` | `requestId`, `query` | `search` | <ul><li>Searches **as the signed-in user, with their rights**, within the coverage the app's admin approved at pairing.</li><li>Replies with exactly one `dock:results` within the manifest's `search.timeoutMs`, or not at all.</li><li>MUST NOT log or store the query.</li></ul> |
| `dock:context` | `surface` (a surface name), `subject?: { kind, id }` | `surfaces` | <ul><li>Surface frames only (§8.3). The host sends it right after `welcome`, and again whenever the subject on screen changes.</li><li>`subject` names the object the host's admin page is about: for `admin.user`, the directory object, for example the user open in its user editor, by `objectGUID` (`kind: "user"`); since 1.4, for `admin.group`, the group, for example the one open in its group editor, by `objectGUID` (`kind: "group"`). Since 1.2, a surface that lists `subjects` in the manifest (§8.3) may get a subject of one of those kinds: `container`, `project` or `hostname` (§6, §17), for example the host name being added in the host's "Add app" panel.</li><li>The host sends a subject only of a kind the surface takes, and only from its admin pages; never to `account.*` surfaces, where the subject is whoever is signed in to the app.</li><li>It's a **hint, never authorization**: the app resolves it with the signed-in person's own rights.</li><li>The app re-renders. There's no reply, so the host learns nothing about the subject from it.</li></ul> |

### 8.2 App → host

| Type | Fields | Capability | Host behaviour |
|---|---|---|---|
| `dock:hello` | `supportedVersions: [integer…]`, `app: { id, name, version? }`, `capabilities: [token…]`, `fullApp?: boolean` | always | <ul><li>Answers with `dock:welcome` (§7).</li><li>`app` is for information only: the host labels the tab with the name its admin chose.</li><li>`version` is a release version only, with no build or commit details.</li><li>Since 1.3 an app MAY report whether it currently allows full-app framing for that exact paired host; it is a hint, not a host grant (§12.2).</li></ul> |
| `dock:location` | `path` (§9), `title?` | `navigate` | <ul><li>The app sends it on every navigation, including Back and Forward inside the app.</li><li>The host records the path and **replaces** its current history entry so it shows `<tab>/<path>`.</li><li>The host MUST NOT push a new entry: the frame's own navigation already added one to the browser's joint session history.</li><li>`title` goes into the window title.</li><li>The host's "Open in a new window" then goes to the app origin plus this path.</li></ul> |
| `dock:sections` | `items: [{ id, label, path, icon? }]` (at most 8), `current`: an id or `null` | `sections` | <ul><li>The **live** list for the signed-in user, already filtered by their rights; an empty list when signed out.</li><li>It's flat, with no nesting. Since 1.3, an item MAY carry `icon`: the same app-origin asset path declared for that section in the manifest (§11.2). The host ignores an undeclared or changed live icon, never fetching it, and retains the manifest icon for that section if the live field is absent. An icon never changes visibility or authorization.</li><li>The app sends it right after `welcome` and whenever it changes.</li><li>The host shows it after the tab's own name and icon, and highlights `current`. It MAY hide section icons by its own preference; when shown, they are decorative and the section label stays visible and is its accessible name.</li></ul> |
| `dock:badge` | `badge: { count?, tone, label, reason? }` or `badge: null` | `badge` | <ul><li>`count`: an integer from 0 to 999, or absent for a dot.</li><li>`tone`: `info`, `warning` or `danger`.</li><li>`label`: required; the tooltip and the accessible name.</li><li>`reason`: a token from §17.</li><li>`null` clears the badge.</li><li>The host shows it on that tab only, and MAY hide reasons it already covers itself, for example `password-expiry`.</li><li>Not persisted: it clears when the frame unloads.</li></ul> |
| `dock:results` | `requestId`, `items: [{ kind, label, detail?, path }]` | `search` | <ul><li>Exactly one reply per `dock:search`, possibly empty, with no streaming.</li><li>`kind` comes from an open token set (§17). The host groups results by it and labels each group "<tab name> · <kind>".</li><li>At most `min(search.maxResults, 20)` items.</li><li>Navigation only: no actions, and no secrets or sensitive attributes in `label` or `detail`.</li><li>The host drops replies that are late (§11.4) or that don't match its latest `requestId`.</li></ul> |
| `dock:shortcut` | `name`: `"search"` | `shortcuts` | <ul><li>The app sends it on Ctrl+K (Cmd+K on Apple systems) instead of opening its own palette. On Apple systems, plain Ctrl+K inside a text field is left alone.</li><li>The host opens its palette only while that frame has focus.</li></ul> |
| `dock:resize` | `height` (integer, CSS pixels) | `surfaces` | <ul><li>Surface frames only. The content height the surface needs.</li><li>The host sets the frame's height, clamped to at least the surface's `minHeight` and at most a maximum of its own (4,000 px RECOMMENDED).</li><li>It never changes the frame's width or position, so a surface can't grow over the host's own UI.</li></ul> |
| `dock:open` | `path` (§9) | `surfaces` | <ul><li>Surface frames only. "Show this page in the app's docked tab", for example from an "All security settings" link.</li><li>The host checks the path (§9) and opens the tab that docks this app origin at that path, the way it follows its own deep links: through `dock:navigate` when that tab is loaded and granted `navigate` (so the app's §8.1 denylist applies), otherwise by loading the tab's frame at that path.</li><li>The host ignores it when the person can't open such a tab. It never navigates the host's own window anywhere else.</li></ul> |
| `dock:dialog` | `open` (boolean) | `surfaces` | <ul><li>Since 1.8. Surface frames only. `true` when the surface opens a box that needs an answer before anything else, such as "Confirm it's you" or "Disable account?"; `false` when the last such box closes. Menus, tooltips and messages that go away by themselves don't count. The app sends at most 2 a second per frame: like `dock:changed`, it keeps the latest unsent value and sends it when it may, rather than dropping it, so the last value always arrives. The same value twice changes nothing.</li><li>An `open` that isn't a boolean drops the message. It carries no title, text, id or path.</li><li>The host dims only its own action buttons for that surface's box. They stay enabled, and a click on one ends the dimming. It never dims the box's label (the tab's name and icon) or its Close control, so the host's own marks stay plain while the app shows a box. Close, Esc and everything else work as before.</li><li>It changes nothing else: not the frame's size or place (`dock:resize` stays separate), focus, scrolling, other surfaces or the docked tab. The host doesn't keep a window open for it, sends no answer and never passes it to its server, so an app can neither learn nor trigger anything with it.</li><li>The dimming ends when the surface closes or its frame loads a new document (since 1.8.1, to be exact: every `load` of the frame, also of a page that never says hello, and also when the new page opened a box before its own `load`, which is dimmed again only if the app sends `true` again; failing toward not dimmed is the safe side), when the host welcomes that frame again, and 5 minutes after it started at the latest. After that cap the host ignores `true` from that frame until it loads a new document or is welcomed again, so the cap holds whatever the app sends. Until then only the look is wrong, because every button still works.</li><li>The host accepts at most 2 a second per frame and drops the rest. Hosts before 1.8 ignore it (§2.6).</li></ul> |
| `dock:changed` | `kind`: `"user"` or `"group"`; `id`: that object's `objectGUID` (§6) | `changes` | <ul><li>Since 1.5. The app sends it from the docked tab or a surface frame **only after a save has committed** in its directory. For a user or group that was created, changed, enabled, disabled, unlocked, had its password reset, or was deleted, it names that object. For a membership change it names the group. One message per save is enough, because the host's read covers every object that changed (below). The app sends at most 2 a second per frame: it keeps the latest unsent hint and sends it when it may, rather than dropping it, and it may fold several saves into one message. It never names who did it, what changed, or any value. An app whose directory has no `objectGUID` doesn't send it (§17).</li><li>App to host only. The host accepts it only under §6's receiving rules: from that frame's `contentWindow`, from the paired origin, after the handshake, with `changes` granted, and only while that frame belongs to the host's current signed-in session.</li><li>**Strict fields**, the one exception to §2.6 and §6: the message has exactly `dock`, `type`, `kind` and `id`. `kind` is exactly `user` or `group`, and `id` matches §6's `objectGUID` form. Anything else, an extra field included, drops the message silently. So `dock:changed` can never gain a field in 1.x without older hosts dropping it; a later need gets a new message type.</li><li>It's **a hint, never data or authorization**. The host never shows the message or trusts it. Its server treats a relayed hint as untrusted input from that signed-in user, who could send it without any frame. It reads the app's directory again with its own credential, and that read MUST pick up every object that changed since its last read, not only the hinted one (for example the directory feed's `changes`, OwnWaters C24, which has no per-object read) and follows that read's rules for deleted, missing or hidden objects.</li><li>**Reads are capped at the host's server, per app**, not per frame: it coalesces every pending hint for that app, from all frames, tabs and people, into one read, at most one every 2 seconds, and keeps the app's own read limits with room for its scheduled reads. A hint that arrives inside the window is never just dropped: it's folded into one trailing read when the window reopens.</li><li>**No existence leak.** What the person sees afterwards follows their own rights in the host, as any ordinary read would. Nothing visible (a toast, a refresh, a timing difference they can observe) depends on whether the hint matched an object.</li><li>**Fresh reads.** The first read that starts after the app sent the hint MUST return the committed state. An app that caches that read gets there by expiring the cache when the save commits, never by editing or removing cached entries, so deletion records and complete snapshots are kept. It MUST NOT offer callers a header, parameter or flag that skips the cache.</li><li>Without `changes` on either side nothing is sent, and the host reads again on its own schedule, for example when the frame closes.</li></ul> |

### 8.3 Surfaces

A **surface** is a small page of the app that the host shows inside one of its own pages, in a borderless frame, so
that the app's part of a task sits where people look for it. For example, the app's password card on the host's
account page.

- **Declared** in the manifest's `surfaces` (§11.2): a name, the path of the page, a `minHeight` and, since 1.2, the
  `subjects` it takes.
  - Standard names (§17): `account.profile` (the signed-in person's profile details), `account.security` (their
    password and sign-in security), `admin.user` (one person's directory actions, for the host's user editor) and, since
    1.4, `admin.group` (one group's directory actions, for the host's group editor).
  - **App-namespaced names** (since 1.2). Any other name starts with a label the app owns and a dot, such as
    Rigging's `rigging.wire` (wire an app up), never with `account.` or `admin.`, which stay for standard names.
  - A host shows a surface only where its own page has a place for that name, and ignores names it doesn't know. The
    host decides where a surface appears, never the app. For example, a host that knows `rigging.wire` may show it
    in its "Add app" panel, with the host name being added as the subject.
- **Subjects** (since 1.2). A surface entry MAY list `subjects`, the kinds of subject it takes (§17): `container`,
  `project` or `hostname`. `user` is taken only by `admin.user`, which takes it whether it lists it or not, `group`
  (since 1.4) is taken only by `admin.group`, which takes it the same way, and `account.*` take
  none. The host sends `dock:context` a subject only of a kind the surface takes (§8.1), and only a complete, valid
  value the page has settled on (a host name once the admin has finished typing it, say), never keystroke by keystroke.
- **Granted per surface** at pairing (§10): the `surfaces` capability, plus each surface the admins approved.
- **Who sees it.** The host shows a surface only to people who can open the app's docked tab, and `admin.user`, or
  `admin.group` (since 1.4), or any surface that gets a subject, only in its own admin pages.
- **The frame** has the same attributes as the docked tab's (§13.4): the same sandbox, extras, `allow`,
  `referrerpolicy` and `name`. It's loaded straight from the app origin plus the surface's `path`, with nothing added:
  the app knows which surface it is from its own route. The host labels the frame's box with the tab's name and icon.
- **Handshake.** Each frame runs its own handshake per document (§7.8). The welcome's `granted` lists `surfaces`, plus
  `theme` when granted, and since 1.5 `changes` when granted; the other capabilities don't apply in a surface frame, and the host ignores their messages
  from it. The host omits `host.tab` and `host.tabPath` for a surface frame. Then the host sends `dock:context`.
- **Size.** The frame starts at `minHeight`, and follows `dock:resize` within the host's clamp. It's as wide as the
  host's layout makes it.
- **No hello.** If no valid hello arrives within 4 s of a surface frame's `load`, the host removes that surface from
  its page, or replaces it with a compact "Open <tab name>" link, and MAY re-check the pairing (§10.7). It never
  leaves a box around a refused frame.
- **Signed out.** A surface MUST NOT show anyone's data without the app's own session. Without one, it shows a compact
  "Sign in to <app>" prompt: in the frame when full-app framing (§12.2) is enabled for that host and the sign-in
  can be framed, or when the 1.1 exception allows that sign-in surface; otherwise as a button that opens the app's
  sign-in at the top level (§12.2).
- **The app decides everything.** Who is signed in, what they may see and change, and what a `subject` resolves to are
  the app's own decisions. A subject the person can't read, or that doesn't exist, shows the same neutral "Not
  available here", so the surface never tells the two apart.

### 8.4 Status reads

With `status`, the host shows a few facts about directory accounts in its own UI, read-only, for example a "Locked"
column in its user list, or "Password expires in 12 days" on the person's own account page. It reads them from the
app, from the person's own browser, with the person's own rights in the app.

- **Declared** in the manifest as `status: { path }` (§11.2), and granted per pairing as the `status` capability
  ("Share account status with <host>"). The path has no query or fragment; a manifest whose `status.path` has one fails validation (§11.4).
- **The request.** Only from a host page in the browser, never from the host's server:

  ```js
  fetch(appOrigin + statusPath + '?ids=' + ids.join(','), {
    credentials: 'include', headers: { 'Dock-Request': '1' } })
  ```

  - `ids` is up to 100 `objectGUID`s (§6), comma-separated, or `self` for the signed-in person.
  - The `Dock-Request: 1` header makes the request preflighted, so the app's CORS answer decides before anything
    runs. GET only, with no body and no other parameters.
  - The host asks for the accounts its page shows, and only from its admin pages, or with `self` from the person's
    own account pages. It SHOULD batch, and keep to a few requests a minute.
- **The app MUST, for the preflight** (`OPTIONS`, which carries no cookies and no `Dock-Request` header): decide only
  from `Origin` (a paired host granted `status`), `Access-Control-Request-Method: GET` and
  `Access-Control-Request-Headers` naming only `dock-request`. If they fit, answer `204` with the exact origin,
  `Access-Control-Allow-Credentials: true`, `Access-Control-Allow-Methods: GET`,
  `Access-Control-Allow-Headers: Dock-Request` and `Vary: Origin`; otherwise answer without CORS headers.
- **The app MUST, for the GET:**
  - refuse one without `Dock-Request: 1`, or whose `Sec-Fetch-Site` is missing or anything but `same-site`, so
    `status` works only for a host on the same site, from that host's pages. Browsers send `Sec-Fetch-Site` only over
    https (and to localhost), so `status` needs an https app and host; the host doesn't offer it otherwise;
  - require its own session: without one, answer `401`. With one, answer `self` for anyone signed in. Return another
    account only when the app lets the signed-in person **manage** it (an admin console or helpdesk scope, say, not
    merely read it in a directory) **and** the app allows its admin areas for that host. Any other id is simply absent,
    so "doesn't exist" and "no rights" look the same. Reading rights aren't enough: many apps let everyone browse the
    directory, and status would then show everyone's MFA and recovery gaps;
  - rate-limit per session (`429` over the limit), and send `Cache-Control: no-store`;
  - send the same CORS headers on every answer to a granted origin, `401` and `429` included, so the host can tell
    them apart;
  - return only the fields below: never recovery addresses, phone numbers, security answers or authenticator
    details.
- **The answer** is JSON, `{ "users": [ … ] }`, one object per account it may show:

  | Field | Type | Meaning |
  |---|---|---|
  | `id` | `objectGUID` (§6) | The account; for `ids=self`, the signed-in person's |
  | `locked` | boolean | Locked out now |
  | `lockedUntil` | RFC 3339 UTC time, optional | When a lockout ends, if known |
  | `disabled` | boolean | The account is disabled |
  | `passwordExpiresAt` | RFC 3339 UTC time, or `"never"` | When the password expires; absent when unknown |
  | `mustChangePassword` | boolean | Must change it at next sign-in |
  | `recoveryReady` | boolean | Meets the app's recovery policy |
  | `mfaEnrolled` | boolean | Has a second factor in the app |
  | `lastSignIn` | `YYYY-MM-DD`, optional | Last sign-in, to the day, and approximate: Active Directory's `lastLogonTimestamp`, for one, can be up to 14 days behind. Hosts show it as "about" |
  | `protected` | boolean | A protected account: changes happen in the app itself |

  Only `id` is required. Any other field may be absent, which means "unknown, or not shown to you", and the host shows
  nothing for it. Unknown fields are ignored. An object with a field of the wrong type is dropped.
- **The host MUST:**
  - fetch and render the facts with its own page script, into its page, as text. On pages its server renders or
    drives (server-side interactive UI, say), the facts still go from the fetch straight into the page's DOM, which
    the server never reads back;
  - show them read-only, next to its own data, labelled as coming from the app;
  - for `self`, show the answer only when its `id` is the host's signed-in person's `objectGUID`. Otherwise the app's
    session is someone else's, and the host shows "You're signed in to <app> as someone else" instead. For accounts
    that aren't from the directory, the host doesn't read `self`;
  - on `401`, show "Sign in to <app> to see status" instead. It opens the manifest's `signin` link (§11.2), or the
    app origin plus `embed.url` without one. The default remains top-level in a new tab. Since 1.3, a host that
    implements in-tab status sign-in MAY instead open the docked tab at that path only when `fullApp` is explicitly
    true for this exact paired host (§7, §10); the app MUST replace an unframeable third-party sign-in with a
    top-level button. Explicit `false`, an unknown value, or a legacy host opens at the top level as before.
    The host reads status again when its page gets focus back or becomes visible;
  - keep the answers in the page: never send them to its own server, store them, or pass them to another app.
- **The host's server** never holds an app credential for `status` in 1.1.
- **The host's own CSP** needs `connect-src` to allow the app origin for the fetch (§13.3).

Informative, future work: once the app is the host's OpenID Connect provider, a later revision may define a
server-side read with the signed-in admin's own short-lived access token (an app-defined scope, such as SHIP's
`ship.status.read`), for server-side filters: a delegated token that ends with the admin's session, never a standing
service credential. The person's own status could then come as claims in their ID token or from userinfo. Until such a
revision, every rule above applies unchanged, and no status read comes from the host's server.

### 8.5 Badges without a frame

Since 1.2. Without this, a tab's badge (§8.2) arrives only while the app's frame is loaded or preloaded. With it, the
host's browser reads the app's badges over HTTP, so the tab can say "2 updates" before anyone opens it. It isn't
specific to gated docking (§13.7): any app may offer it.

- **Declared** in the manifest as `badges: { path }` (§11.2), with no query or fragment. It needs no capability of its
  own: a host reads it only for a pairing granted `badge`, and its pairing screen says so ("Show a marker on <app>'s
  tab, also while the tab isn't open").
- **The request.** Only from a host page in the browser, never from the host's server:

  ```js
  fetch(appOrigin + badgesPath, { credentials: 'include', headers: { 'Dock-Request': '1' } })
  ```

  GET only, with no body and no parameters.
- **When.** At most once every 60 seconds per app, and only while the host's navigation that shows the app's tab is
  visible (the page is visible and the tab's entry is on screen or in an open menu). The host doesn't read it while
  the tab's frame is loaded and has sent a valid hello: that frame's `dock:badge` is the live answer. It may read
  again once the frame unloads.
- **CORS, session and limits** are exactly §8.4's, with `badge` in place of `status`:
  - the preflight is decided only from `Origin` (a paired host granted `badge`), `Access-Control-Request-Method: GET`
    and `Access-Control-Request-Headers` naming only `dock-request`, with the same `204` answer;
  - the GET is refused without `Dock-Request: 1`, or unless `Sec-Fetch-Site` is `same-site`, so it needs an https app
    and host on the same site;
  - it needs the app's own session (`401` without one), is rate-limited per session (`429`), and is sent with
    `Cache-Control: no-store`;
  - every answer to a granted origin carries the same CORS headers, `401` and `429` included.
- **The answer** is JSON, the signed-in person's own badges, the ones the app would send them as `dock:badge`, never
  anything about other people:

  ```json
  { "badges": [ { "id": "updates", "count": 2, "tone": "info", "label": "2 updates available" } ] }
  ```

  | Field | Type | Meaning |
  |---|---|---|
  | `id` | token (§6) | Which badge, stable from one read to the next; unique within an answer |
  | `count` | integer from 0 to 999, optional | Absent for a dot, as in `dock:badge` |
  | `tone` | `info`, `warning` or `danger` | As in `dock:badge` |
  | `label` | text (§6), at most 60 characters | Required: the tooltip and the accessible name |
  | `reason` | a badge-reason token (§17), optional | As `dock:badge`'s `reason`: the host MAY hide reasons it already covers itself, for example `password-expiry` |

  At most 8 badges; the host ignores the rest. An item with a field of the wrong type, an unknown `tone`, a label
  that's empty after §6's text rules, or an `id` already seen is dropped. An unknown `reason` is ignored, and the badge
  kept. Unknown fields are ignored. An empty list means no badge.
- **The host MUST:**
  - show the badges only on that app's tab, as text only, like a `dock:badge`. Several badges show as one marker,
    RECOMMENDED at the most severe `tone`, with every label in its tooltip and accessible name;
  - show no badge from the read on anything but a `200` with a valid answer: `401` (no app session), `429`, a refused
    CORS answer or a network error all show nothing;
  - keep the answers in the page: never send them to its own server, store them, or pass them to another app.
- **Gated apps** (§13.7) are read the same way, through the host's gate, whose access rule applies. Until a page of
  the app has loaded in that browser (the gate's handshake runs on page loads only), the gate answers `401`, and the
  host shows nothing.

## 9. Paths

Both sides check every path in a message or in the manifest:

1. It's a string of 1 to 2,048 characters that starts with `/`.
2. The second character isn't `/` or `\`.
3. It contains no code unit at or below U+0020, no U+007F, and no `\` anywhere. Spaces are written as `%20`.
4. Resolved against the app origin (`new URL(path, appOrigin)`), its origin MUST equal the app origin. This catches the
   URL parser stripping tab and newline characters (`/\t/evil.example` becomes `//evil.example`).
5. The resolved pathname MUST NOT start with `//`. Dot segments can collapse into one (`/a/..//other.example/page`
   normalises to `//other.example/page`), which a router or a second resolution would treat as another origin.
6. Only the resolved pathname and query are used. The fragment is dropped.

A path that fails is ignored, together with the item that carries it.

**No secrets in reported paths** (since 1.3). Every path an app reports to a host (`dock:location`, including the
history hook's automatic reports, `dock:sections`, `dock:results` and the §9.1 references) MUST NOT carry
credentials, password reset or recovery tokens, authorization codes, one-time links or other secrets. Before
reporting, the app replaces such a path with a safe one (the page without the secret query values, or its section
root). The secret stays on the app origin, for example in the app's own session or a same-origin continuation, so the
operation can still finish in the frame. A host treats every reported path as visible to its users and its history.

How HomePort writes deep links (informative):
- `/#<url-encoded tab name>/<path>`. The tab name is percent-encoded, so its first literal `/` starts the path.
- `/tab/<tab name>?at=<path>`, which survives a sign-in redirect.

### 9.1 Host tab references (since 1.3)

`dock:welcome.host.tab` is an optional host-relative link to the host's docked tab. `host.tabPath` is an optional
template for a link to a specific app page in that tab. They are hints for an app admin's explicit preference to
open a top-level app visit inside its paired host, not a command to navigate and not an authorization. A host that
doesn't offer a stable link omits them. The field names are not capabilities or manifest fields.

- A reference is a string of at most 256 characters, starts with exactly one `/`, and MUST NOT contain `//`, `\`,
  a scheme, user info, a host name, raw control characters (including U+007F), percent-encoded backslashes or
  controls, or an encoded slash in place of the first character after the initial `/` (for example `/%2f`).
  The host may use a query or fragment (for example `/#SHIP`); an ordinary app path in §9 still drops fragments.
  A host that cannot fit its tab reference in 256 characters MUST omit it, never truncate it.
- Resolved against `event.origin` with `new URL(reference, event.origin)`, the origin MUST equal `event.origin`.
  A reference to another origin, port, host or scheme is ignored, not followed.
- `tabPath` is meaningful only when `tab` is also present. It MUST contain the literal `{path}` exactly once, in
  a query value or fragment, not in the URL's pathname or authority. The host MUST provide a template that opens
  that same tab; it MUST NOT provide an arbitrary redirect or a link to another tab or host. The app substitutes
  `encodeURIComponent(appPath)`, with `appPath` checked under §9, for `{path}`. It never interpolates a raw URL or
  an untrusted value. Example: `tab: "/tab/SHIP"`, `tabPath: "/tab/SHIP?at={path}"`.
- A welcome may send, for example, `{"dock":1,"type":"dock:welcome","version":1,"host":{"name":"HomePort","tab":"/tab/SHIP","tabPath":"/tab/SHIP?at={path}"},"granted":[]}`.
  The host may send `tab` alone (for example `"/#SHIP"`), without promising a per-page link.
- Invalid strings are ignored as fields; wrong field types drop the message as in §6. The app MUST NOT use these
  fields until `welcome` passes §7. It MAY remember a validated reference for that paired host for later top-level
  visits; if it does, it stores it only with that exact host origin and clears it on unpair or a host-origin change.
- The host MUST send them only in a docked tab frame for that app, not in a surface frame, to an unpaired origin,
  or to an ordinary tab that isn't docked. A host with stable tab links SHOULD send them for a docked tab, so an
  app doesn't need a manually typed host URL; a host that doesn't expose stable links omits them.
- The app MUST NOT put credentials, recovery or reset tokens, authorization codes or other secrets in the link. It
  MUST strip those values from the app path, or use only `tab` (the tab root) when it cannot safely preserve a path.
  It SHOULD preserve a safe app-side handoff when needed so the operation can still be completed in the docked app;
  it MUST NOT silently send the secret to the host as a deep link.
- An app MUST NOT return a top-level visit whose `Referer` origin is that same host, or send a visit to a page it
  keeps top-level (pairing approval, third-party sign-in that refuses framing, or a popup/tab opened from the frame)
  back into the host. These visits stay at the app. The app must not rely on `Referer` to decide authorization; it
  is only a loop guard. Hosts SHOULD use `noopener` but not `noreferrer` when opening a docked app in a new window.
- **Standalone escape.** `Referer` can be missing (`Referrer-Policy: no-referrer` or `same-origin` are allowed by
  §13.3), so it can't be the only guard. A host that opens a docked app outside the frame ("Open in a new window")
  MUST add the query parameter `dock_standalone=1` to the app path. An app MUST NOT redirect a top-level visit that
  carries it, and SHOULD remember that choice on its own origin for the rest of that browser session. An app that
  redirects top-level visits into the host MUST also show a visible "Stay here" option on the redirecting page.

## 10. Pairing

Pairing lets a host admin and an app admin both approve a docking, with no shared secret and no credentials.

**One docked tab per app origin** (since 1.1). The app keeps one approval per `host_origin`, so a host docks a given
app origin in at most one tab, and that tab's grants also govern the app's surfaces and status reads. Pairing that
origin again is re-approval of the existing tab (§10.9) only when the manifest's base path and `id` match that tab's
snapshot. Otherwise, including a second app under another sub-path of the same origin (§11.1), the host refuses and
tells its admin which tab already docks that origin.

1. **The host admin starts.** They enter the app's address. The host fetches the manifest (§11.4) and shows:
   - the app's name, icon, description and **origin**;
   - the requested capabilities, each with a sentence on what it shares and a checkbox;
   - with `surfaces`, each surface the host has a place for, with where it would appear and a checkbox;
   - with `status`, which pages would read account status from the app, and which facts (§8.4), with a checkbox;
   - a host-side option, "Tell <app> which directory account is signed in here", for `dock:welcome`'s `subject`
     (§8.1). It isn't a capability: the app doesn't approve it, and only the host's admin decides;
   - the requested browser permissions, each with a checkbox (only those on the host's allowlist, §17);
   - the requested extra sandbox tokens (`embed.sandbox`, §13.4): a checkbox only for allow-listed tokens
     (`allow-downloads`, `allow-modals`); any other token is shown as "not grantable" and ignored;
   - a same-site warning where it applies (§13.1);
   - since 1.7, for a host that offers it, the **wish for everything**: "Ask <app> to let everything work inside <host>".
     It isn't a grant, and the host says that the app's admin decides. The host MAY preselect it only when both origins
     are https and on the same site under §13.1's list rule;
   - any cookie-scope warning (§13.5);
   - for an app the host's own gate serves (since 1.2): the gated-docking notice with its acknowledgement checkbox
     (§13.7), or why the host can't dock it: the app's manifest doesn't allow it, the app isn't same-site on https at
     exactly the gate's host name, or a gate setting differs from what §13.7 needs.

   The admin ticks what to grant.
2. **The host sends the admin to the app.**
   - It creates `state`: at least 128 random bits, base64url.
   - It stores `state` server-side, bound to the admin and their session, the app origin, the manifest snapshot and the
     ticked capabilities, surfaces, permissions and sandbox tokens, the `subject` choice and whether the pairing is
     gated, for 10 minutes and single use.
   - It opens the manifest's `pairing.url` **at the top level**, never in a frame or a popup it controls:

   ```
   <pairing.url>?dock=1&host_origin=<origin>&host_name=<name>&return_uri=<origin>/<fixed path>
                &state=<state>&capabilities=<space-separated tokens>
                [&surfaces=<space-separated surface names>][&permissions=<space-separated tokens>][&gated=1]
                [&fullApp=1][&host_tab=<path>]
   ```

   `surfaces` is sent when `surfaces` is among the capabilities. `permissions` lists the browser features the host
   would delegate in the frame's `allow` (§13.4), so the app's admin sees them; the app doesn't return it, because
   its own `Permissions-Policy` decides what its pages may use. Both are new in 1.1, and a 1.0 app ignores them.
   `gated=1` (since 1.2) is sent exactly when the host's own gate serves the app's origin (§13.7). The host sends it
   only to an app whose manifest allows gated docking, which a 1.1 app's never does.

   Since 1.7 there are two more optional parameters. An app that doesn't know them ignores them, and a host that leaves
   them out pairs exactly as before.

   - **`fullApp=1`, the wish for everything.** The host's admin would like full-app framing (§12.2).
     - It's a **wish, never a grant or a setting**: only the app's admin turns the option on, on the app's page.
     - The host sends it only when its admin chose it, both origins are https and on the same site (§13.1's list rule),
       and the pairing isn't gated. Only the exact value `1`, sent once, is a wish. Anything else is no wish and no error.
     - The app never relies on the host having checked any of this (§12.2).
     - The host MUST go by what the app reports, never by what it wished for. The return's `fullApp` comes through the
       browser, so it stays a hint: the host shows the option as on only after its own check (step 4) passed and the
       app itself reported it, for example in the docked tab's `dock:hello` (§8.2). A wish that wasn't granted isn't an
       error, and the docking stands.
   - **`host_tab`, the tab's path.** Where the docked tab will be on the host, for example `/tab/SHIP`, so nobody has to
     type it in the app. It follows exactly the rule for a tab reference in §9.1 (`host.tab`): at most 256 characters, one
     leading `/`, no `//`, no backslash, no scheme, user info or host, no control characters, and no encoded slash right
     after the leading one. As there, a query or fragment is allowed (for example `/#SHIP`).
     - It's a **hint only**. A host that can't fill it within the rule leaves it out, and never cuts it. With no value, an
       invalid one or one sent twice, the app asks its admin as it would without this parameter, and the pairing goes on.
     - The app MUST show it only as escaped text next to `host_origin`, and MUST only ever join it onto the paired
       `host_origin`.
     - It MUST NOT be a security input: it decides no grant, default, check or warning. By itself it's never a redirect or
       a link target: opening top-level visits inside the host stays the app admin's own choice (§9.1). An app MAY accept less than this rule allows.
     - If the app keeps it, it keeps it with the approval for that exact `host_origin`, and clears it on unpair.

   **Parameters of another contract** (since 1.7). A host and an app that both implement another published contract MAY
   carry its parameters in the same start and return, so an admin approves once. The prefix `connect_` is registered for
   OwnWaters' Connect contract (C29, `docs/suite/connect-exchange.md` in the OwnWaters repository); a new prefix needs a
   revision of this document.
   - They never change what a Dock pairing grants, and a pairing MUST work the same without them.
   - They MUST NOT carry a password, key, client secret or anything else that's enough by itself to get access.
   - The app returns them only when the start carried that contract's parameters, and a host that didn't send any ignores
     them.

3. **The app's admin approves.** The app MUST:
   - serve its approval page with `frame-ancestors 'none'` and `X-Frame-Options: DENY`;
   - require a signed-in app admin with a recent sign-in;
   - show `host_origin` prominently;
   - show each requested capability with what it shares, and let the admin approve a subset; the same for surfaces;
   - warn when the host isn't on the same site, or uses http;
   - check `return_uri`: same origin as `host_origin`; no user info, query or fragment; https unless `host_origin` is
     http;
   - accept the decision only by POST, with protection against cross-site request forgery;
   - keep the approval form's action on the app's own origin. Its CSP `form-action` MUST include `'self'` and, when
     different from the app's origin, the exact validated `return_uri` origin on this page only, so browsers that
     check the 303 redirect can follow it back to the host (§13.3). It MUST NOT add an unvalidated origin or a
     wildcard, and MUST NOT submit the approval form to the host;
   - with `gated=1` (since 1.2): answer `result=denied` unless its own manifest's `embed.hostGate` is `"allowed"` and
     `host_origin` is https and on the same site. When it goes on, it shows, as prominently as the origin, that the
     host serves the app through its own gate and can see everything the app shows (§13.7), and records the pairing
     as gated;
   - without `gated=1`, when its manifest allows gated docking and it knows it's served through that host's gate (from
     its own configuration of the proxy it trusts, §13.7): treat the request as gated all the same, so a request
     that leaves the parameter out can't hide the trust level from its admin. An app that can't tell relies on
     `gated=1`.

   The app MAY offer more per-host options that the host never sees, for example how much `search` covers, or which
   parts of the app may be framed. Since 1.3 it MAY offer **full-app framing** for that paired host (§12.2); it
   MUST be the app's admin's choice, not a host grant or a manifest permission. The host may offer its tab address
   as a hint (§9.1), but that hint does not opt in to framing or a top-level redirect. Since 1.7 the host may also wish
   for it (`fullApp=1` in step 2), and §12.2 says when the option may then start ticked.

   On approval, the app:
   - adds `host_origin` to its `frame-ancestors` and to its list of paired hosts, with the approved capabilities and
     options;
   - audits the change;
   - redirects with 303 to `<return_uri>?state=<state>&result=allowed&capabilities=<approved tokens>`, plus
     `&surfaces=<approved surface names>` when `surfaces` was requested, and `&gated=1` when the pairing is gated.

   On `result=allowed` the app always sends `capabilities`, empty if it approved none, `surfaces` likewise when it
   was requested, and `gated=1` when it treats the pairing as gated, whether or not the request carried it. Otherwise
   it redirects with `result=denied` or `result=error` and none of them. It adds nothing else, except since 1.7 another
   contract's parameters as step 2 allows, and never approves automatically. Since 1.3 an app that implements full-app framing MUST report its current value on every allowed
   pairing return: `fullApp=1` when it is on, `fullApp=0` when it is off. The pairing request carries only wire
   version 1, so the app cannot detect host support for 1.3; older hosts ignore the extra parameter. Legacy apps
   may omit it; absent or unrecognized values are not opt-in. This lets a status read use it before the tab loads.
   An app that carries the request through its own sign-in keeps every parameter it understands, `fullApp` and
   `host_tab` included, and checks them again when the admin answers.
4. **The host finishes.** The host MUST:
   - consume `state`: same session, still an admin, not expired, used once, compared in constant time;
   - ignore every other parameter except `result`, `capabilities`, `surfaces`, `gated`, since 1.3 `fullApp` and, since
     1.7, those of another contract it sent parameters for in step 2;
     only `fullApp=1` means true; `fullApp=0` means false, and missing or other values mean unknown;
   - treat as `result=error`, granting nothing, an allowed return for a gated pairing without `gated=1`, and one with
     `gated=1` for a pairing that isn't gated (since 1.2). The app then hasn't acknowledged the trust level the host
     asked about;
   - grant only the **intersection** of what it asked for and what came back, so a forged return can only narrow
     grants. An allowed return without `capabilities` grants nothing, and one without `surfaces` grants no surface;
   - **verify**, with no credentials, that the app allows it: one GET of the embed URL whose CSP `frame-ancestors`
     allows the host origin. Apply §11.4's who, how and where rules and its 64 KiB read limit, except that redirects
     are followed only when they stay on the exact app origin (scheme, host and port), at most 3. Don't apply its
     format rules: the embed URL is a normal HTML page, so the host inspects only the response headers. The host MAY
     send `Sec-Fetch-Dest: iframe` and the other Sec-Fetch headers. The app MUST answer the same `frame-ancestors`
     either way, and the host judges the final response after redirects. For a gated app (since 1.2), this GET goes
     through the host's own proxy path instead (§13.7);
   - run the same check on each granted surface's `path`. A surface that fails isn't granted, and the docking itself
     still succeeds;
   - only then create or update the docked tab, with the permissions, sandbox tokens, `subject` choice and gated
     flag bound to `state`. Since 1.3 a host that opens status sign-in in the docked tab MUST remember an explicit
     `fullApp` value as an app-owned hint (§8.4): `1` is true, `0` is false, and a missing or invalid pairing
     return value is unknown, not opt-in. It MUST NOT treat it as a host grant or modify the app's choice.

   The return is a hint; the check is the proof. Since 1.7, "used once" means that one return is accepted: when the check
   on that accepted return gets no usable answer (a timeout, a connection error, a 5xx), the host MAY run the same check again until the
   10 minutes are over, without asking the app's admin again. These repeated checks MUST be **read-only**: the same
   credential-free GETs as above, which only read how the app answers and change nothing in the app, and until one passes nothing in the host either. They're
   **bound to the same browser session** and admin that started the pairing and got the accepted return: the host MUST
   refuse one from any other session, also of the same admin. What was approved stays as the accepted return said, and the host never accepts a second
   return for that `state`.
5. **Both sides enforce grants at runtime.**
   - The app knows what it approved for that host.
   - The host knows what it granted for that tab.
6. **Where the app keeps pairings.**
   - Apps SHOULD store paired hosts where the app's own admin authorization and audit apply.
   - The web tier still sends the `frame-ancestors` header, so a compromised web tier can widen it anyway. Where the
     pairing is stored buys authorization and audit, not containment.
7. **Unpairing.**
   - Either admin removes the pairing on their own side. There's no back channel.
   - A host that later finds framing refused (on a re-check, or when no hello arrives within 4 s) shows "<App> no
     longer allows being shown here" with "Open in a new window".
8. **Manual pairing.**
   - An app without a pairing page MAY be paired by configuration: its admin adds the host origin by hand.
   - The host then skips steps 2 and 3, but still runs the step 4 check.
   - The app SHOULD still record which capabilities it allows for that host.
   - A gated app (since 1.2) paired this way still needs the host admin's acknowledgement at the host (§13.7), and
     its admin records the pairing as gated by hand.
9. **Re-approval in place** (since 1.1). To change what an existing docking may do, for example to add a surface or a
   permission the app now asks for, a host MAY run steps 1 to 4 again for the same tab, without undocking it.
   - The app treats a request from a `host_origin` it's already paired with as a replacement: what its admin approves
     now replaces that origin's capabilities, surfaces, options and gated flag, which can also be fewer than before.
   - The app's approval page starts from that host's current approval. In particular, the §12.2 exception starts
     ticked only if it's on for that host now; full-app framing (§12.2, since 1.3) also starts as currently stored
     and is never turned on by a re-approval by default, also not when the host sends the 1.7 wish. An explicit migration
     from earlier app-admin grants is the only exception, as §12.2 describes.
   - On `denied` or `error`, the app keeps the previous approval unchanged.
   - The host keeps the tab's previous grants and `subject` choice until step 4 succeeds, then replaces them with the
     new intersection and choice. Since 1.3 a host that opens status sign-in in the docked tab MUST refresh `fullApp`
     from the return or a subsequent docked-tab hello; it never sets that option itself.
   - A change in whether the host's gate serves the app's origin (since 1.2) needs this re-approval: until it
     succeeds, the host doesn't dock the tab, and offers "Open in a new window" (§13.7).

## 11. The app manifest

### 11.1 Nature
- **Location.**
  - The manifest is served at `https://<app origin>/.well-known/dock-app.json`.
  - For an app under a sub-path, it's served under the app's base path, and the host asks the admin for that base.
    Since a host docks one app per origin (§10), two apps sharing an origin can't both be docked by one host.
- **Static, public and anonymous.**
  - It describes what the app **can** offer.
  - It MUST NOT contain secrets, per-user data, rights-specific data, or build and commit details beyond `version`.
  - The live, rights-filtered state arrives over the message channel after sign-in (§8.2).

### 11.2 Fields

| Field | Type and limits | Meaning |
|---|---|---|
| `manifestVersion` | `1` | The format of this file |
| `supportedVersions` | integers (1-8) | Wire versions (§4) |
| `id` | token. Reverse-DNS recommended | Stable app id. It grants nothing: a host uses it only to tell re-approval of its docked tab from a different app on the same origin (§10) |
| `name` | 1-40 characters | Suggested tab name |
| `version` | ≤ 32 characters, optional | The app's release version only |
| `description` | ≤ 200 characters | Shown on the host's connect page |
| `icons` | 1-4 of `{ src: path, sizes: "any" \| "NxN", type: "image/svg+xml" \| "image/png" }` | Each ≤ 256 KiB. The host copies them at connect time through its own image checks (for a gated app, through its proxy path, §13.7) |
| `embed.url` | path, default `/` | What the tab loads |
| `embed.sameSiteRequired` | boolean | `true` when the app's sign-in needs the host and the app to share a registrable domain (§13.1) |
| `embed.permissions` | tokens | Browser features requested. The host grants only those on its allowlist (§17) that the admin approved |
| `embed.sandbox` | tokens | Extra sandbox tokens the app needs. Hosts grant only `allow-downloads` and `allow-modals` (§13.4), when the admin approves; any other token is ignored, never an error |
| `embed.hostGate` | `"refused"` or `"allowed"`, optional | Since 1.2. Whether a host may dock the app while the host's own gate serves it (gated docking, §13.7). Absent, or any value other than `"allowed"` (including one the host doesn't know), means `"refused"`, the behaviour before 1.2. An app that must never be proxied by a host (SHIP, which takes passwords) never says `"allowed"` |
| `capabilities` | tokens | Everything the app can do (§5) |
| `sections` | ≤ 8 of `{ id, label, path, requires?, icon? }` | **Possible** sections. `requires` (for example `signed-in`, `admin`) is a **display hint, never authorization**. Until the live `dock:sections` arrives, a host shows only sections without `requires`. Since 1.3 `icon` is an optional, public, same-origin asset path (§8.2); it is not an authorization hint |
| `links` | ≤ 8 of `{ rel, path, label? }` | Well-known pages (`account`, `password`, `help`, `status`, and since 1.1 `signin`) a host may link to from its own UI |
| `search` | `{ maxResults: 1-20, timeoutMs: 100-1500, minQueryLength: 1-10 }` | Defaults: 10, 1,000, 2 |
| `surfaces` | object, ≤ 8 entries: `{ "<surface name>": { path, minHeight?, subjects? } }`. `minHeight`: 0-2,000, default 80. `subjects`: 1-4 subject kinds (§17), since 1.2 | The app's surfaces (§8.3). Display only: no `requires`, and the app decides what each shows. `subjects` lists the kinds of `dock:context` subject a surface takes. Since 1.1 |
| `manage` | object, ≤ 8 entries of `{ "<name>": "<template>" }`, since 1.4 | Where the host sends an admin to manage something in the app, as **links only** (§11.5). Names: `user` and `group` (each a template with `{id}` exactly once), and `users/new`, `groups/new` and `apps/connect` (each a plain path). Unknown names are ignored. It grants nothing: the app authorizes whoever arrives |
| `status` | `{ path }` | Where the host's browser reads account status (§8.4). Since 1.1 |
| `badges` | `{ path }`, no query or fragment | Where the host's browser reads the app's badges while its tab isn't loaded (§8.5). Since 1.2 |
| `pairing.url` | path | The approval page (§10) |
| `oidc` | `{ issuer?: https URL, redirectPath?: path }` | **Information only, for later.** A host never sets up trust from it automatically |
| `homepage` | https URL (any origin) | Shown to admins as text, never as a link inside the docked UI |
| `agent` | `{ mcp?: path, openapi?: path }` | **Discovery only, since 1.1.** Where the app describes itself to automation: an MCP endpoint and an OpenAPI document, on the app's own origin. A host MAY show them to its admin. It never connects to them, sends credentials to them or grants anything from them automatically |

- Unknown fields are ignored.
- Every `path` follows §9 against the app origin.
- An icon `src` is a path (§9), resolved against the app origin. Absolute URLs aren't allowed, so icons always come
  from the app's own origin. Since 1.3 a section's `icon` is likewise a same-origin path, with no query or fragment.
  A host MAY copy it at connect or "Check for updates" (never from a visitor's browser), using the same origin and
  fetch restrictions as manifest icons (§11.4), `image/svg+xml` or `image/png` only and at most 256 KiB. The host
  MUST render it as an image, never as inline SVG or HTML. The app SHOULD use a static, public, anonymous asset
  without scripts, event handlers, `foreignObject` or external references; a host MAY sanitize it. On failure the
  section still shows normally, without an icon; it MUST NOT fetch an icon path from a live message that is absent
  from that section's manifest snapshot. A host that doesn't implement section icons ignores the field.
- The JSON Schema is `dock-app.schema.json`, and `example-dock-app.json` is an illustrative example, including fields that are planned for SHIP rather than live.

### 11.3 Serving rules (app)
- The manifest response SHOULD send:
  - `Content-Type: application/json`;
  - `X-Content-Type-Options: nosniff`;
  - `Cache-Control: max-age=300`;
  - `Access-Control-Allow-Origin: *` (it's public, and this lets browser-based test hosts read it).
- **CORP: or icons break silently.** Icons and any other asset the manifest refers to MUST send
  `Cross-Origin-Resource-Policy: same-site`, or `cross-origin` if hosts on other sites may load them. Every other
  response of the app SHOULD send `Cross-Origin-Resource-Policy: same-origin` (§13.3). Hosts that copy icons
  server-side aren't affected, but browser-based hosts are.

### 11.4 Fetch rules (host)
- **Who and when.**
  - The host's server fetches the manifest, and only when an admin acts (connect, check again, check for updates).
  - Never from a visitor's browser.
  - Rate-limited per admin and audited, recording the host and port only.
- **Gated apps** (since 1.2). For an app the host's own gate serves, the host doesn't fetch the public address, which
  would only reach its own sign-in or handshake. It fetches the manifest, and copies the icons, through its own proxy
  path to the app's backend, as §13.7 says. "How" and "where to" below are then the gate's own for that backend (its scheme, certificate setting and
  address, which may be plain http on the LAN), except that it's still one GET, with no cookies or credentials, no
  redirects followed, and 5 s in all. The other rules apply as written to the manifest fetch; icon copies keep
  §11.2's image checks and 256 KiB limit instead of the size and format rules.
- **How.**
  - https only. http is allowed only when the host itself is on http and the app's address is private.
  - One GET, with no cookies, credentials or proxy.
  - **No redirects followed.**
  - 5 s in all, with certificates validated.
- **Where to.**
  - The connection refuses loopback, link-local, multicast and cloud-metadata addresses.
  - The check applies to the address actually dialled, so DNS can't get around it.
  - Private LAN addresses are allowed.
- **Size and format.**
  - Read at most **64 KiB**, then abort.
  - Require `application/json` and UTF-8, and parse strictly (no comments or trailing commas).
  - Validate against the schema and the limits. Since 1.4 there is one exception: each `manage` entry that fails
    §11.5 is dropped before validating, and the host still connects. A `manage` that isn't an object, or has more than
    8 entries, fails like anything else.
  - On any error, tell the admin and don't connect.
- **Caching.**
  - The host stores a **snapshot** at connect time and uses only that.
  - It ignores `Cache-Control` and never refreshes on its own.
  - "Check for updates" shows a diff.
  - A changed `id` or base path means a different app: the host doesn't take the update, and docking it means
    undocking the existing tab first.
  - New capabilities, new surfaces, new allow-listed permissions or sandbox tokens, or a change to `embed.url`'s
    origin, need approval again; for new capabilities or surfaces, that means pairing again, which a 1.1 host MAY do in
    place (§10.9). A changed surface `path` is checked again (§10.4) before it's used. Tokens and surface names the
    host ignores never trigger approval.
  - Since 1.2: a new or changed `badges.path` needs no approval, because it rides on the `badge` grant (§8.5). New
    `subjects` on a granted surface need approval again, like a new surface. An update whose `embed.hostGate` is no
    longer `"allowed"` ends a gated docking: the host stops docking the tab and offers "Open in a new window".
  - Since 1.3: a changed section `icon` needs no approval; it is a public asset under the existing `sections`
    capability. The host MAY copy it at an admin-initiated check, using the same asset rules as above.
  - Since 1.4: a new, changed or removed `manage` entry needs no approval, because it grants nothing, but the "Check
    for updates" diff shows it. The one exception (since 1.8) is a link that comes in the same update as its new,
    ungranted surface, which waits for it (§11.5).
- **Search timeout.** The host enforces `min(search.timeoutMs, 1500)` ms.

### 11.5 Manage links (since 1.4)

`manage` lets a host's admin pages link to the app's own pages for an object or a task, without knowing the app's URLs.
It is the manifest's answer to "where do I manage this?", and a link is all it is.

- **Templates.** Each value is an app path (§9) with no fragment. `user` and `group` MUST contain the literal `{id}`
  exactly once, in the pathname or the query. The other names take no placeholder: `users/new` (create a person),
  `groups/new` (create a group) and `apps/connect` (connect another app, for example to sign in with the app).
- **Substitute, then check.** The host finds `{id}` in the raw string, replaces it with the object's `objectGUID`, and
  only then checks the result under §9 and uses the resolved path and query. Checking the template first would turn
  `{id}` into `%7Bid%7D`. The only value it substitutes is a canonical lower-case GUID (§6):
  `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`, never a name or anything else. An object without
  one gets no link, and a result that fails §9 is ignored.
- **A host shows a link only where it has a place for it**, for example "Manage in SHIP" on its own user and group pages,
  or "New user" in its admin menu, and, as with surfaces (§8.3), only on its admin pages and only to people who can open
  the app's docked tab. It never fetches the link, and never sends the app anything but the visit itself.
- **In the tab or outside it.** The host opens the link in the app's docked tab, or in a new tab or window. Outside the
  docked tab it MUST add the query parameter `dock_standalone=1` (with `&` when the path already has a query), as §9.1
  says for every docked app it opens outside the frame, so the app doesn't send the admin straight back.
- **A page that can't be framed.** Some pages are never framed (§12.2), for example one that sets a password without
  full-app framing, and the host can't tell which from the manifest. To open a link in the docked tab the host sets the
  frame's `src`, never `dock:navigate`, which the app ignores for such a page (§8.1). When no `dock:hello` arrives from
  the new document as §7.6 describes, the host MUST NOT leave a blank frame: it shows a clear message with "Open in a
  new window" for the same path, with `dock_standalone=1`.
- **A hint, never authorization.** A visit is a normal visit: the app signs the person in and decides, with their own rights,
  whether to show anything. An `{id}` the person can't read, or that doesn't exist, looks the same as no rights.
- **Visiting changes nothing.** The host chooses the id and loads the address, so opening a `manage` page MUST NOT change
  or submit anything by itself. Any change needs an explicit action by the person on the page, protected against
  cross-site requests.
- **Surfaces still do the in-place work.** A host that shows `admin.user` or `admin.group` (§8.3) for the object shows
  the surface for quick actions and the `manage` link for "everything else".
- **Links that come with new grants** (since 1.8). When an updated manifest brings new links together with a new
  surface or capability, the links that belong to the part not yet approved wait until a re-approval (§10.9) grants
  it, for example a new `group` link that comes with `admin.group`. A host MAY always ask its admin again before it
  shows a new link. Since 1.8.1, to be exact:
  - Only these pairs tie a link to a part: `user` to `admin.user`, and `group` to `admin.group`. `users/new`,
    `groups/new` and `apps/connect` belong to no surface and need only the docked tab. A host never guesses other pairs.
  - Only a link that arrives in the same update as its surface, while that surface is new and not granted, waits. It
    shows once the surface is granted, or once the manifest no longer offers it. Every other new, changed or removed
    link follows §11.4 and needs no approval: one that arrives alone in a later update, and every link at a first
    pairing, also when the admin leaves that surface unticked.
  - A link the host already showed never disappears because a new part wasn't approved.
- **The same page from several apps** (informative). When several docked apps offer a link with the same name, a
  host shows one link per app, named after that app's tab, for example "Manage in SHIP".
- A host ignores an entry that fails these rules, and the rest of the manifest still counts (§11.4).

## 12. Security requirements

### 12.1 Host MUST
- Refuse to dock an app on the host's own origin, and refuse an opaque (`null`) origin.
- Load the app straight from its origin: never proxied, never injected. The one exception is a gated docking (§13.7),
  where the host's own gate already serves the app and changes nothing in its responses beyond what §13.7 lists.
- Frame it with the attributes in §13.4.
- Never send the user's identity, the host's session data, other tabs' names, or other apps' messages to an app. The
  exceptions are both called `subject`:
  - `dock:context`'s (§8.1) names the object an admin page of the host is about, and goes only to a granted surface
    frame that takes its kind, never to `account.*` surfaces. For `admin.user` it's a directory object's `objectGUID`
    (§6), which may be the admin's own account; since 1.2 it may also be a `container`, `project` or `hostname` id
    for a surface that lists that kind. Since 1.4, for `admin.group` it's a directory group's `objectGUID`;
  - `dock:welcome`'s names the host's signed-in person by `objectGUID`, as an account-mismatch hint, only for
    directory accounts and only when the host's admin chose it at pairing.

  Since 1.4, a `manage` link (§11.5) puts one person's or group's `objectGUID` in the app's URL, only when an admin
  opens it.

  A `status` read (§8.4) sends the `objectGUID`s on an admin page of the host, from the admin's browser to an app
  granted `status`. For a gated docking (§13.7), the gate names the signed-in person to the app in `Remote-*`
  headers only when that gate app's own identity-headers setting is on; Dock never turns it on.
  The host's own tab reference (§9.1) is a route hint only, never an identity, credential or grant. The host
  MUST NOT put a token or other secret in it.
- Keep each app's effects to its own tab, and label app content with the tab's name and icon.
- Render app text as text only, in a bounded area of its chrome. Never in account, admin or banner areas. Surfaces
  (§8.3) aren't app text in the host's chrome: they're the app's own framed pages, each in a bounded box labelled
  with the tab's name and icon, which the app can't draw outside of.
- Never ask for the host's own password inside a tab pane. The host's sign-in is only ever top-level: every response
  that carries a form for the host's credentials leaves the host's own origin and `'self'` out of its
  `frame-ancestors` (so `'none'`, with `X-Frame-Options: DENY`, unless other sites are explicitly configured to embed
  the host), so not even a docked app that points its own frame at it gets a form. To a request with
  `Sec-Fetch-Dest: iframe` the host MAY answer with the "Sign in to <host>" page of §13.7 instead, which is friendlier
  than a refused frame. That includes the host's gate pages in a gated app's frame (§13.7).
- Since 1.3 a host SHOULD NOT draw anything over a docked frame after `dock:welcome`: hints, banners, toasts or other
  overlays. They can cover a guarded button and break the app's click guard. Keep noncritical notices outside the
  frame or in the host chrome; a modal the user explicitly opens can still cover it. The host's own loading cover
  (§7.6) is the one exception: it may cover the frame until the first `dock:location` or 1.5 s, whichever comes first.
- Not let its session, or any credential it accepts, reach the app's host. If a parent-domain cookie would, the host
  MUST say so at connect and require explicit acceptance (§13.5). §13.5 says how this reads for a gated docking.

### 12.2 App MUST
- Accept host messages only from `window.parent` and a paired host origin, and only after `welcome`.
- Never execute, evaluate, or render as HTML anything that comes from the host.
- Validate every path (§9), and ignore host navigation to the targets listed in §8.1.
- **Never take a password inside a frame**, except as below.
  - Every **page that takes a password** opens at the top level, in a popup or a new tab, at the app's own address.
    That covers sign-in (including any second step), change password, set a new password, registration, and links
    that set a password for someone else.
  - Inside the frame, such a page is replaced by a button that opens it.
  - When the user finishes, the top-level page tells the frame, and the frame reloads.
- **Exception: framed passwords, per paired host** (since 1.1). A host that hasn't opted in to full-app framing
  retains its prior rules: this exception only where the app's admin explicitly enabled it, otherwise the 1.0
  top-level baseline above.
  - An app MAY take passwords and run sensitive actions inside a frame for a paired host, only when the app's own
    admin explicitly enabled it for that host, at the app. It's decided host by host. The app MAY offer it pre-ticked
    when pairing a same-site https host, but never for a cross-site or http host.
  - The app then MUST:
    - send in `frame-ancestors` of its password pages only the hosts it's enabled for, so the browser enforces it;
    - on pages that other paired hosts may also frame (an admin page with a reset button, say), decide whether a
      sensitive action runs in the frame from the origin of the `dock:welcome` it received: only for a host the
      exception is enabled for, and at the top level (§12.3) until a welcome from such a host arrives;
    - guard sensitive submits against clickjacking: a trusted pointer or keyboard event, the document focused, and the
      frame visible for at least 500 ms; otherwise the submit doesn't go through. "Visible" means IntersectionObserver
      v2 reporting `isVisible` throughout. Where the browser can't report that (it can't see what covers the frame),
      the app MAY use intersection and page visibility instead, and then MUST ask for step-up on that submit even
      where it otherwise wouldn't, whatever its own step-up setting says. That step-up is a new one for that submit:
      an earlier confirm, however recent, doesn't count. In a browser that never reports `isVisible`, every framed
      sensitive submit therefore asks; an app SHOULD say so once, so people know why;
    - since 1.6, apply these guard rules to every framed sensitive submit, in every browser: the element the app
      observes contains both the control and the words that say what it does and to whom, fully in view (observing
      the button alone isn't enough); for a pointer submit, the pointer has been over the control for 500 ms (a touch
      tap can't show that, which stays a residual risk); for a keyboard submit, the control has had focus for 500 ms;
      and no sensitive control is autofocused or the form's default button;
    - require step-up exactly when it would at the top level for the same person and action, under the app's own
      step-up setting (since 1.6: an app MAY let its admin turn step-up off, or set it per group of actions, and the
      frame follows that setting). Being framed MUST NOT remove a step-up the app would ask for at the top level, and
      need not add one beyond the visibility fallback above; an app MAY still ask more in a frame. The app decides on its server whether a step-up is needed, from its own setting and record of confirms, never from
      what the page or host holds. The guard can only be observed in the page: the server acts on a framed sensitive
      submit only with the app's own page script reporting that the guard passed, bound to that one submit (for example a
      single-use token), treats a missing report as a failed one, and never takes the result from the host, the URL or a
      stored client value. A per-action step-up the app chooses under §12.3,
      and the independent proof §13.7 requires, are unaffected. Changing the step-up setting to a weaker choice, or
      turning it off, and widening which hosts may frame the app or what they may do there (pairing, adding a site,
      turning full-app framing on, giving a host anything more), are themselves sensitive submits that always ask for
      a new step-up for that change, in a frame and at the top level. Since 1.8, a change that only tightens follows
      the app's own step-up setting like any other sensitive action. The app judges that on the stored result, never
      on the kind of edit: it only tightens when, afterwards, every host may do a subset of what it could before, and
      no new host may frame the app. A list, grant or restriction that becomes empty or missing counts as widening
      wherever empty or missing means unrestricted, and so does removing a per-host restriction. A change the app
      can't judge this way counts as widening, and so does hiding the in-frame identity cue. A step-up uses a second factor where the person has one. With only
      this 1.1 option, when that factor can't run in the frame (a passkey or security key, §17), the action falls
      back to the top-level flow; full-app framing instead follows the 1.3 factor rule below;
    - keep its pairing approval page never framed; without full-app framing, also keep the settings that change
      framing, admin trust or step-up (since 1.6), first-run setup and session-revocation links never framed;
    - still ignore host `dock:navigate` to sign-in, links that set a password, registration, pairing, the other
      never-framed pages above, and sign-out (§8.1);
    - inside a frame, replace each never-framed page with a button that opens it at the top level, also when the app
      reaches it by client-side routing, where `frame-ancestors` isn't checked again.
  - Where this list says "top level" elsewhere in this document (§12.3, §13.3, §16), the exception applies for that
    host only.
- **Full-app framing, per paired host** (since 1.3).
  - An app MAY offer an explicit, app-admin-controlled option for each paired host: **everything the app can do on its
    own origin can also be done when docked**. The host or its scripts cannot set this option, and a host tab hint
    (§9.1) never enables it. The app MUST store it separately per exact `host_origin`, audit every change, and
    enforce it on the app origin from the `dock:welcome` origin, not from `window.name`, a query parameter or a
    client-side hint. Until a welcome from a host opted in arrives, the app uses its 1.1/1.2 rules; missing or
    invalid state never widens access.
  - An app implementing the option MUST default it off for a new pairing, except as the next bullet allows since 1.7,
    and keep it off when the existing host hasn't opted in. An existing pairing that previously had both explicit, app-admin-approved account/password and
    console framing MAY migrate to full-app framing without another pairing, if the app records that migration and
    tells its admin how to turn it off. A stored app-admin approval that showed both grants qualifies even if the
    boxes were pre-ticked; a default alone, an implicit grant or a host-side tick doesn't qualify. A re-approval
    that leaves the option untouched keeps its existing value;
    turning it off is effective for that host and MUST NOT change another host.
  - **Starting ticked** (since 1.7). On the approval page of a **new** pairing the option MAY start ticked, only when all
    of these MUSTs hold. If any doesn't, or the app can't tell, it starts unticked:
    - the request carried the wish, `fullApp=1` (§10.2), and isn't gated, by its parameter or by what the app knows
      (§10.3);
    - `host_origin` and the app's own public origin are both https;
    - they're on the same site by the app's **own** check under §13.1's list rule. It never takes the host's word for it,
      and a missing, unreadable or outdated list means unticked;
    - the option has its own line on the page, next to the other choices and not behind a "details" control. The line
      says in plain words what it means: everything in the app, passwords, admin pages and settings included, works
      inside that host, so somebody who takes over the host gets further into the app;
    - the admin can untick it there, and everything else they approve stands without it.

    When the option needs other per-host options of the app (its password pages, its admin pages), they start ticked with
    it under these same conditions, and the line names them. The app stores the option only when the admin's own answer
    carried it, and audits whether it was on. Starting ticked changes nothing about what guards the framed app
    afterwards: the click guard, the visibility fallback, step-up and the second factor below apply in full, and so does
    1.6's rule that turning it on later asks for a new step-up.
  - With the option on, the app's own sign-in, registration, password reset and change, recovery, setup, trust
    settings, admin console, delegation, imports, secret reveals, and session revocation MAY all be framed. The app
    MUST NOT impose a blanket top-level rule on them merely because they are sensitive. Only its pairing approval
    page (§10) and sign-in flows a third-party provider refuses to frame (for example Microsoft) are still top-level.
    The app MUST present a top-level button for that pairing page and only for an actually unframeable third-party
    flow; it MUST NOT mislabel its own sign-in or an action it can frame as unframeable. For a framed third-party
    flow the provider must allow it and it must work; the app otherwise falls back to top-level and returns to the
    frame where possible.
  - The same guards as the 1.1 exception apply to sensitive submits: a trusted click or keyboard event, a focused
    document and 500 ms of visibility, with the step-up fallback where visibility can't be proven; and step-up
    exactly when the app would ask at the top level (since 1.6, under its own setting), with a second factor where the
    person has one.
    An app MUST NOT bypass its own MFA requirement merely because a host is opted in. If the chosen factor can't
    run in that browser/frame, it MUST offer another enrolled factor when possible (passkeys can be granted as in
    §17), or clearly refuse that operation rather than lower security. It MUST enforce CSRF and its normal
    authorization for every action, and never change state on a host-initiated GET. A host can't grant itself
    rights or trigger an action through `navigate`.
  - Trust and account-management pages (including framing, admin trust and revocation) SHOULD have a distinct
    in-frame identity cue from the app, for example an admin-chosen security phrase, and an explicit indication
    of the paired host when its security settings are changed. The app's admin MAY turn off the cue for that exact
    host (on by default), and MUST retain the choice separately from the host's own settings; the host cannot
    turn it off. If shown, the cue SHOULD not be dismissible while the sensitive action is in progress; it may
    be hidden for the host by the app's admin. The click guard, and step-up with a second factor (when enrolled)
    wherever the app's setting or the visibility fallback asks for it, still protect these actions and MUST NOT be
    weakened when the cue is hidden.
  - For a gated app (§13.7), the proxy can see and change anything it serves; an in-frame UI or click guard cannot
    prove an approval against it. Without full-app framing for that host, the 1.2 rule is unchanged: approve-and-apply
    actions stay at the top level, and independent proof is a SHOULD. A gated app that enables full-app framing for
    that host MAY frame an approval UI, but then MUST NOT accept a click in that frame as proof of approval or
    execution: it requires an independent executor or out-of-band proof (for example a host CLI or a separately
    delivered, plan-bound check code). The frame may show the decision and status, but MUST NOT be the only
    authority. For other apps, existing
    out-of-band approval rules still apply; full-app framing is not approval authority.
  - An app that also offers a top-level "open inside this host" preference (§9.1) MAY use a remembered tab link for
    a host the app's admin explicitly picked. It MUST NOT redirect a visit just because it saw a host hint or an
    arbitrary URL, nor redirect while already framed. A normal top-level visit MAY return to the docked tab if
    the app's preference is on; a link that carries a credential MUST NOT place it in the host URL (§9.1).
    Without a hint or an equivalent app-admin setting the app keeps standalone behavior.
- **Not rely on `window.opener`** for that signal. With COOP on either side, `window.opener` is null (§13.2).
  - Use a same-origin `BroadcastChannel`, or `storage` events. They work because the frame and the popup share an origin
    and, when host and app are same-site, a storage partition.
  - `opener.postMessage` to the app's own origin MAY be tried as an optional fallback.
  - If no signal arrives, the frame offers "Finished? Reload".
- Serve its pairing approval page unframeable (§10).
- In a surface (§8.3), show nobody's data without its own session, and treat `dock:context` as a hint resolved with
  the signed-in person's own rights.
- Answer `status` reads (§8.4) only as that section says: CORS for granted host origins only, same-site, a session,
  `self` plus only accounts the person may manage where the app allows its admin areas for that host, and only the
  listed fields. Answer badges reads (§8.5) the same way, with the person's own badges only.
- With `embed.hostGate: "allowed"` (since 1.2), accept a gated pairing only as §10.3 says, record it as gated, and
  follow §13.7's approve-and-apply rules. The UI may be framed under full-app framing; the click itself never proves
  approval.
- Keep `dock:results` to names and kind-level details, with no secrets (passwords, keys, recovery data) and no sensitive
  attributes.

### 12.3 App SHOULD
- Prefer phishing-resistant sign-in (passkeys). Since 1.3 an app MAY use passkeys inside a frame when the browser
  and host explicitly grant the permission (§17); older hosts keep the legacy top-level behavior. An app that
  cannot frame a required factor MUST NOT silently lower security.
- **Run sensitive actions only at the top level** unless a §12.2 exception is enabled for that host, with its click
  guard, step-up and second factor. With full-app framing (since 1.3), those actions SHOULD be available in the frame
  too; the app MAY require a separate, deliberate per-action step-up or independent proof, but MUST NOT blanket
  reserve them for a standalone window. Examples: resetting someone else's password, revealing secrets, changing
  delegation, importing or saving security settings. A compromised host can still cover the frame and steer clicks,
  so an app SHOULD use an anti-phishing cue and audit the host origin for sensitive operations (§12.2).
- Treat `search` as a read path a compromised host could use. Let the app's admin choose at pairing how much it covers.
- Never change state on a GET. Sign-out and every action need a POST with CSRF protection, or an explicit
  confirmation, because a compromised host can load any app URL into the frame directly, bypassing `dock:navigate`.
- List paired hosts with their last handshake time, and audit pairing changes.

### 12.4 Privacy of search
- The host sends a query only:
  - to apps granted `search`;
  - while its palette is open;
  - after a 200 ms pause in typing;
  - once it's at least `minQueryLength` characters long.
- Hosts SHOULD offer each user a "Don't search inside apps" preference.
- Neither side stores queries or results, and the host discards results when the palette closes.

## 13. Isolation

Host and app may trust each other in general, but each is built so that a compromise of one doesn't hand over the
other. Gated docking (§13.7) is the exception the admins acknowledge: there the host is already the app's proxy, so a
compromised host has the app's traffic either way; a compromised app still doesn't get the host.

### 13.1 Origins, sites and processes
- **Separate origins.** Host and app MUST be different origins.
  - A docked app MUST NOT live on a path of the host's origin. Path mode would share cookies, storage and DOM access.
  - Separate subdomains are RECOMMENDED.
- **Same site, for apps that take passwords in popups.**
  - Apps with `embed.sameSiteRequired: true` need host and app to share a registrable domain (for example
    `homepage.example.com` and `ship.example.com`).
  - Only then do the app's `SameSite=Lax` cookies reach the frame, and do the frame and its popup share a storage
    partition (§12.2).
  - Hosts SHOULD check this with a heuristic (the last two DNS labels, or three under well-known two-level suffixes)
    and ask the admin to confirm. Since 1.7 a host that has the list below SHOULD use it instead, and then needs to ask
    only when the answer is no.
- **The list rule** (since 1.7). Where this document lets a default depend on the same site (the wish in §10.1 and §10.2,
  and starting ticked in §12.2), the heuristic isn't enough. Each side decides for itself, with the full
  [Public Suffix List](https://publicsuffix.org/), its ICANN **and** private sections:
  - Both origins are https. The port doesn't matter.
  - Host names are compared in lower case, as punycode. A name with a trailing dot, an empty label or a single label, and
    any IP address, is never on the same site as anything, itself included.
  - The public suffix of a name is found by the list's own algorithm, wildcard and exception rules included, with its
    default rule `*` when nothing matches, as browsers do. The **site** is that suffix plus one label. A name that is
    itself a public suffix has no site.
  - Two origins are on the same site when both have a site and the two are equal.
  - The list ships with the app or is refreshed by its server, never by a visitor's browser. Its **date** is
    the one in its own `VERSION` line, as in the copy on publicsuffix.org. For a copy without that line, such as the one
    in the list's GitHub repository, it's the date of the pinned upstream commit, which the app or host MUST ship together with the
    list. It's never the date of a build, a download or a file. The list is **outdated** when its date is more than
    **365 days** ago, or there's no date at all. From 180 days on, the
    app or host that uses it MUST show its own admin a warning that the list is getting old and an update brings a new
    one; until 365 days it still counts. A missing, unreadable or outdated list
    answers "not known", which everywhere counts as **not** the same site. That can untick a box or leave out a wish, and
    never blocks a pairing.

  | Host | App | Same site? |
  |---|---|---|
  | `https://home.example.com` | `https://ship.example.com` | Yes |
  | `https://example.com` | `https://ship.example.com:8443` | Yes |
  | `https://home.example.co.uk` | `https://ship.example.co.uk` | Yes |
  | `https://one.co.uk` | `https://two.co.uk` | No: `co.uk` is a public suffix |
  | `https://one.github.io` | `https://two.github.io` | No: `github.io` is in the private section |
  | `https://home.one.github.io` | `https://ship.one.github.io` | Yes |
  | `https://home.example.com` | `https://home.example.net` | No |
  | `http://home.example.com` | `https://ship.example.com` | No: not both https |
  | `https://home.example.com.` | `https://ship.example.com` | No: trailing dot |
  | `https://192.0.2.10` | `https://192.0.2.10:8443` | No: an IP address |
  | `https://home` | `https://home` | No: a single label |
- **`Origin-Agent-Cluster: ?1`.** Host and app SHOULD send it on **every** response.
  - Browsers isolate by *site*, so same-site subdomains can share a renderer process and an agent cluster.
  - The header asks for origin-keyed agent clusters. That disables `document.domain`, so two same-site pages can never
    agree to script each other synchronously. It also lets the browser place them in separate processes where it can.
  - It doesn't change cookie or storage scoping, which stay site- or host-based.

### 13.2 COOP and the password popup
- **Recommendation.** Host and app SHOULD send `Cross-Origin-Opener-Policy: same-origin` on their top-level pages.
  - COOP has no effect on documents inside iframes, so the docked frame isn't affected.
  - With §12.2's no-opener rule, every combination below keeps the popup flow working.

| Host top-level COOP | App popup page COOP | `window.opener` in the popup | Frame's `BroadcastChannel` (same-site) | Popup flow |
|---|---|---|---|---|
| `unsafe-none` | `unsafe-none` | Set | Works | Works |
| `unsafe-none` or `same-origin-allow-popups` | `same-origin` | `null` (new browsing-context group) | Works | Works |
| `same-origin` | any | `null` or unreliable (a popup opened from a cross-origin frame doesn't share the host's group) | Works | Works |
| any | any, **host cross-site** | — | **Fails** (partitioned) | Doesn't work in the frame: the app opens in a new tab instead |

- **Practical consequences.**
  - The frame's handle to the popup may report `closed` straight away, so apps MUST NOT poll it.
  - `window.open` must run directly in the click handler, or popup blockers interfere.
  - On phones the popup opens as a tab. `BroadcastChannel` still works there.
- **COEP.** Hosts SHOULD NOT send `Cross-Origin-Embedder-Policy: require-corp`. It would force every framed app, and
  every tab icon from other origins, to opt in, and nothing in Dock needs cross-origin isolation.

### 13.3 Response headers

| Header | Host | App |
|---|---|---|
| CSP `script-src 'self'` (no inline script, no `unsafe-eval`), `object-src 'none'`, `base-uri 'self'`, `form-action 'self'` | MUST | MUST: `'self'` for all forms; only the pairing approval page MUST also include the exact validated `return_uri` origin when it differs from the app's origin, for the server's 303 redirect (§10.3), never a wildcard. The form itself still submits to `'self'` |
| CSP `frame-ancestors` | MUST: `'self'` plus any explicitly configured origins. Since 1.2, pages with a form for the host's credentials: without `'self'` or the host's own origin (§12.1) | MUST: `'self'` plus paired host origins; a surface's page lists only hosts granted that surface. Pairing approval stays `'none'`. A third-party sign-in the provider refuses to frame stays `'none'`; other pages use the hosts allowed by §12.2 (the 1.1 exception or 1.3 full-app framing). Password pages: `'none'`, or `'self'` plus only hosts enabled for one of those options |
| CSP `frame-src` | SHOULD: limited to its tabs' origins where it can. With a gated docking (§13.7), MUST include `'self'`, because the gate's handshake passes through the host's own origin inside the frame | As the app needs |
| CSP `connect-src` | SHOULD: `'self'`, plus only the origins of apps granted `status` (§8.4) on the pages that read it, and of apps granted `badge` that declare `badges` (§8.5) on the pages that read those | As the app needs |
| `X-Frame-Options` | SHOULD: `SAMEORIGIN` when nothing else may frame it. Since 1.2, `DENY` on pages with a form for the host's credentials when nothing else may frame them (§12.1) | SHOULD: `DENY` on pairing approval and third-party sign-in that refuses framing, and on password pages unless a §12.2 option applies. Leave it out where paired hosts may frame |
| `X-Content-Type-Options: nosniff` | MUST | MUST |
| `Origin-Agent-Cluster: ?1` | SHOULD (every response) | SHOULD (every response) |
| `Cross-Origin-Opener-Policy: same-origin` | SHOULD (top-level pages) | SHOULD (top-level pages) |
| `Cross-Origin-Resource-Policy` | SHOULD: `same-origin` | SHOULD: `same-origin`. MUST: `same-site` or `cross-origin` on manifest-referenced assets (§11.3) |
| `Referrer-Policy` | SHOULD: `strict-origin-when-cross-origin` or stricter | SHOULD: `strict-origin-when-cross-origin` or stricter; `no-referrer` on pages with tokens in the URL |
| `Permissions-Policy` | SHOULD: least privilege, delegating to a docked origin only the features granted to it | SHOULD: least privilege, turning off every feature the app doesn't use |
| Trusted Types (`require-trusted-types-for 'script'`) | SHOULD where feasible (start in report-only) | SHOULD where feasible (start in report-only) |
| `Strict-Transport-Security` | SHOULD (often set at the reverse proxy) | SHOULD |
| `Cache-Control: no-store` on authenticated pages | SHOULD | SHOULD |

For a gated docking (§13.7), the app's column is what reaches the browser, exactly as the app sent it: the host's
gate adds none of its own headers to the app's framing, and changes none of the app's.

### 13.4 The iframe

| Attribute | First-party app (the host's admin marks "I run this app and trust it") | Third-party app |
|---|---|---|
| `sandbox` | MAY be omitted. RECOMMENDED anyway, because it takes top-level navigation away from a compromised app | MUST be the base set `allow-scripts allow-same-origin allow-forms allow-popups allow-popups-to-escape-sandbox`, plus only the extra tokens from `embed.sandbox` that the admin approved |
| | Same base set and extras when sandboxed | `allow-popups-to-escape-sandbox` is required: without it the password popup inherits the sandbox. `allow-same-origin` is required so the app keeps its own origin; without it the origin is `null` and Dock refuses it |
| Extra sandbox tokens | The manifest's `embed.sandbox` lists extras the app needs, from this allow-list only: `allow-downloads` (file exports, recovery-code downloads) and `allow-modals` (`window.print()`, `alert`). The host shows them at Connect next to the permissions, and adds only the approved ones. Any other token in `embed.sandbox` is ignored | Same |
| `allow-top-navigation*` | Never added | MUST NOT be present |
| `allow` | The manifest's `embed.permissions`, intersected with the host's allowlist (§17) and the admin's approval. Every feature the host restricts that isn't granted is listed as `'none'` | Same |
| `referrerpolicy` | `no-referrer` | `no-referrer` |
| `name` | `dock-v1` (§3) | `dock-v1` |

Surface frames (§8.3) use the same attributes as the docked tab of their app.

### 13.5 Cookies
- **Session cookies SHOULD be host-only** (no `Domain` attribute), and MUST be `HttpOnly`, `Secure` and
  `SameSite=Lax` or, since 1.2, `SameSite=Strict` (a host only where "A host that pairs apps on another site" below
  allows). A host session cookie with a `Domain` attribute MUST NOT reach a
  docked app's host (for example `Domain=.homepage.example.com` while the app is `ship.example.com`), unless the
  host's weaker-isolation exception below applies, which an admin must accept explicitly, or the docking is gated and
  the host's gate strips that cookie both ways (the "Gated docking" bullet below, §13.7).
  - They SHOULD use the `__Host-` prefix (which also requires `Path=/`). A sibling subdomain can't set or overwrite a
    `__Host-` cookie, so this also stops cookie tossing and session fixation by a compromised neighbour.
  - `SameSite=Lax` works in same-site frames. So does `Strict`, as long as every frame ancestor and every redirect
    hop on the way is on the same site (§13.7), but `Strict` signs people out when they arrive from a link on another
    site, which only some apps (an admin tool, say) want.
  - **A host that pairs apps on another site MUST keep its session cookie `SameSite=Lax`.** The return from the app's
    approval page (§10.3) is a top-level navigation from that other site, and the browser leaves a `Strict` cookie
    off it, so §10.4 couldn't match `state` to the admin's session. A host MAY use `Strict` only if it pairs apps on
    its own site alone, and then refuses to start pairing an app on another site. (An app's `Strict` session only
    means its admin may have to sign in again on the approval page.)
- **No cross-delivery.**
  - A host MUST NOT let a cookie that authenticates to the host reach a docked app's host.
  - An app MUST NOT let a cookie that authenticates to the app reach the host's host.
  - A parent-domain (`Domain=`) cookie covering the other's host violates this.
  - **Gated docking** (§13.7): the host's gate keeps its own host-only cookie on the app's host, which it already did
    before docking, and with a shared cookie domain the host's parent-domain sign-in cookie reaches that host too.
    Both are `HttpOnly`, and both authenticate only to the gate there: the gate removes them from every request before
    the app and drops any `Set-Cookie` the app sends for them, so neither the app's server nor its scripts get them.
    That's how this rule and §12.1's read for a gated pairing, and such a pairing isn't "weaker isolation". A host
    credential the gate would forward isn't a weaker-isolation case: the host refuses the gated pairing (§13.7). A
    host credential that isn't `HttpOnly` reaching the app's host still needs the weaker-isolation acceptance.
  - **Cookie tossing in a gated docking.** The gate can't stop the app's scripts from writing a parent-domain cookie
    under the name of a host sign-in cookie, and the host's own cookie scope doesn't change that. So a gated docking
    requires that nothing which would land an admin in a session of the host's accepts a sign-in cookie without the
    `__Host-` prefix: not the host's own pages, not its gate's handshake, and not the gated app's own gate entry. The
    host refuses to pair, and pauses docking, while that doesn't hold (§13.7). In HomePort: **Where the Organizr cookie
    signs people in** in effect only for forward auth (**Only for forward auth**, or **Automatic** with a shared cookie
    domain set; **Automatic** without one means everywhere, which fails), **Host-only cookie** on for that gate app,
    and no fallback to the pre-migration `homeport_session` cookie, which HomePort still reads from older versions:
    HomePort's 1.2 support has to turn that fallback off, or retire every such ticket, before it pairs gated. Other
    gate apps that still read the shared cookie are listed on the pairing screen
    as a warning: a tossed cookie could sign someone in to those apps as someone else, never to the host.
  - **Exception, weaker isolation:** a host MAY pair despite its own cookie reaching the app's host, only if the admin
    explicitly accepts, at connect, that the app receives the host's sign-in (§12.1). That pairing doesn't have the
    isolation guarantee in §13.6: a compromised app could reuse the host session. The host MUST show such pairings as
    "weaker isolation" until the cookie scope is fixed. The app's own MUST above has no exception.
- **Parent-domain cookies a feature needs** SHOULD be *sealed hand-offs*:
  - encrypted and `HttpOnly`;
  - bound to the issuing session and naming the target host;
  - redeemable only together with a host-only credential on that target host.

  A host that receives one by accident can't use it.

### 13.6 What a compromise gives (with this design)

| If this is compromised… | …it can | …it can't |
|---|---|---|
| **The app** (server or scripts) | <ul><li>Write text into its own tab's sections, title, badge and palette group.</li><li>Change the host's `#<tab>/…` address with `replaceState`.</li><li>Ask for the palette while focused.</li><li>Show anything inside its own pane, including a fake "host sign-in" (users learn that the host never asks for its own password in a pane, §12.1).</li><li>With no `sandbox` (first-party), navigate the host's top window after a click.</li><li>With surfaces: show anything inside its surface boxes on the host's account and admin pages (each labelled with the tab's name), resize them within the host's clamp, and open its own docked tab at a path.</li><li>With `changes` (since 1.5): make the host read the app's directory again, within the host's per-app cap (§8.2). It learns nothing from that read.</li><li>With `surfaces` (since 1.8): dim the host's own action buttons under one of its surfaces, for at most 5 minutes per document (§8.2). They still work, and the label and Close are never dimmed.</li></ul> | <ul><li>Read the host's DOM, storage or other tabs (cross-origin, `Origin-Agent-Cluster`).</li><li>Receive the host's session cookie (§13.5), unless the admin accepted the weaker-isolation exception at connect.</li><li>Toss cookies into the host, if the host uses `__Host-` cookies (§13.5).</li><li>Run code in the host, open windows through it, or reach other apps' messages.</li></ul> |
| **The host** (server or scripts) | <ul><li>Point the frame at any app page by setting its `src` directly. The §8.1 denylist only governs `dock:navigate` messages. Pairing approval stays safe because the app makes it unframeable. Password and sensitive pages stay unframeable unless the app's admin enabled a §12.2 option for this host; with it, the click guard stands between steered clicks and a change, with step-up and a second factor wherever the app's setting or the visibility fallback asks for them (§12.2). Sign-out and other actions are safe only if the app requires a POST with CSRF protection or a confirmation (§12.3).</li><li>Send any `subject` to an `admin.user` or `admin.group` surface. The app resolves it with the signed-in admin's own rights, so it learns nothing the admin couldn't see in the app.</li><li>With `status` granted, read the §8.4 facts about the person in front of it, and about the accounts they may manage in the app where the app allows its admin areas for this host, while they have an app session.</li><li>Run `search` as the signed-in user, within the coverage the app's admin approved at pairing.</li><li>Cover the frame and steer clicks on non-sensitive pages.</li><li>Swap the pane for a look-alike of the app. Without a §12.2 option, a password prompt there stands out. With it, a look-alike password form in the pane is believable, and what's typed into it goes to the host, not the app: the option trades that cue away, which is why it's per host and the app's admin decides.</li></ul> | <ul><li>Read the app's pages, cookies or storage.</li><li>Receive the app's session (§13.5 no cross-delivery, which has no exception for apps; host-only `__Host-` recommended).</li><li>Make the app take a password in a frame, or run sensitive actions there, unless the app's admin enabled a §12.2 option for it.</li><li>Even with an option: read what's typed in the frame, or get past the app's click guard, or the step-up and second factor where the app asks for them.</li><li>Pair with the app by itself (top-level approval by the app's admin).</li><li>Change the app's pairing list.</li></ul> |
| **The pairing return** (forged) | Narrow grants, or start a check | Widen grants, or dock without the app's `frame-ancestors` |
| **The host, in a gated docking** (§13.7, since 1.2) | <ul><li>Everything in the host row above.</li><li>Everything its gate could already do as the app's proxy, before any docking: read and change every page, request and response of the app, see the app's cookies and whatever is typed into its pages, in the frame or at the top level, and act as anyone who uses the app through it.</li><li>That includes the app's own approval page, which also passes through it: a compromised host server can hide the gated notice there, or approve a pairing as an app admin who uses the app through it.</li></ul> Gated docking adds nothing to that. | <ul><li>Get anything from docking it didn't already have as the proxy.</li><li>From its page scripts alone (a script injected into the host's pages, not its server): pair with the app, hide the trust level from an app's admin when the app knows which gate serves it (§10.3), or steer the app's top-level-only actions. A script that runs with an admin's host session and changes the gate's settings (to make the app framable, say) is as good as the host's server; the host stops docking the app when those settings change (§13.7), but the gate then serves it as configured.</li></ul> |
| **The app, in a gated docking** | Everything in the app row above. | <ul><li>Receive the host's session or gate cookies, or plant them from its server: the gate strips them both ways (§13.5). That holds while the gate is really in its path; an app the outside proxy reaches directly gets the browser's cookies anyway, and could relay the gate proof (§13.7) to hide it. Its scripts can still toss a cookie under the name of a host sign-in cookie that has no `__Host-` prefix, as any sibling host can; that's harmless only where nothing of the host accepts such a cookie as a sign-in (§13.5).</li><li>Learn who's signed in from the gate, unless that gate app's identity headers are on, as before docking.</li><li>Get past the gate's access rule, which still applies to every request, or get anonymous requests through it.</li></ul> |
| **The gate's pages inside a gated frame** | Show the host's handshake, refusal, maintenance and error pages inside the host's own pages | <ul><li>Be framed by any other origin, so another site can't steer clicks on the handshake.</li><li>Ask for a credential inside the frame: without a host session they show "Sign in to <host>", which signs in at the top level.</li></ul> |
| **An admin's reading of a gated pairing** | The new risk gated docking brings: an admin may read "docked" as "kept apart from the host", and trust the app's pages as if the host couldn't see them | Go unnoticed: the host admin acknowledges the plain words at pairing (§13.7), the app's admin sees the same fact on its approval page, and the app may show "Docked in <host> (proxied)" |
| **A look-alike approval page in the pane** (since 1.2) | A compromised host, or just a script on its pages, can show a look-alike of the app's approval page inside the pane and collect clicks or typed codes there. With full-app framing (§12.2), a look-alike is believable, as for passwords | <ul><li>Get a real approval from an app whose independent proof is bound to the operation and cannot be supplied by the host. For a gated app with full-app framing for that host, that proof MUST be outside the host's proxy path: another device/channel or a host-local executor such as Rigging's CLI, and it never accepts a frame click or a proxy-controlled response as proof (§13.7). Without full-app framing, a gated app keeps approvals at the top level as in 1.2; top level alone does not stop a host that proxies the app, so such apps SHOULD use the same independent proof.</li><li>From a script on an ungated host's pages: alter a genuine approval protected by an independently verified factor; for apps that keep approvals top-level, an approval inside the pane is still a tell.</li></ul> Rigging v1 approves agent plans only on its host's command line, from the agent's own copy; HomePort's steps are approved in HomePort. A later web approval still needs independent proof |

### 13.7 Gated docking (since 1.2)

Some apps are served by the host's own access gate on purpose: the host is their reverse proxy and decides who
reaches them. HomePort's gate serves Rigging, for example, to Admins only. §2.3 refuses to dock such an app, because
docking promises that the host can't read the app's pages, and a host that proxies the app already sees every byte.
Gated docking is an honest second trust level for that case, not a way round §2.3: it docks the app as it's already
served, says plainly that docking adds no separation, and keeps the gate from changing anything the app sends.

**When a docking is gated.** The host's own gate serves the app's origin: the app's origin is exactly
`https://<host name>`, on the default port, where the host name is that of one of the gate's enabled apps, and the
gate is on (proxying). The host refuses to dock any other scheme or port on a host name its gate serves, because it
couldn't check what it would frame. Apps on a path of the host's own origin stay refused (§13.1). Everything else in
this document applies to a gated docking, except where this section says otherwise.

**Proof that the gate is in the path.** Configuration alone doesn't show that browsers reach the app through the
gate: the outside reverse proxy might send that name straight to the app. So at pairing, and on every re-check, the
host's server sends a request to the app's public address, through the network as a browser would, for a path only
its gate answers, carrying a fresh random value. The proof passes only if the answer carries a separate value the
host derives from that one with a secret it holds (never an echo), and the gate itself saw that request under the
app's host name. It sends no cookies or credentials, and the gate needs no exception for it. HomePort's
`/.homeport/probe/` wildcard test is a starting point, not this proof: today it answers on any name, with a random
secret, and doesn't note the host name, so HomePort needs a variant that only the gate's handler for that app answers,
binding the host name into the derived value.
- A different answer (someone else answers that name) means the gate doesn't serve the address: the host refuses the
  gated docking, or for a docked tab treats it as a change of gated status (below), and tells its admin. It never
  falls back to an ordinary docking on its own.
- A timeout or network error proves nothing either way: the host pauses docking that tab, offering "Open in a new
  window", until the proof passes again.
- The proof catches a misrouted proxy, not a hostile app: an app the outside proxy already reaches directly could
  relay the probe to the gate. That's covered in §13.6.

**Who allows it.**
- **The app, in its manifest.** `embed.hostGate: "allowed"` (§11.2). Without it, or with `"refused"`, a host whose
  gate serves the app refuses to dock it, as before 1.2, and tells its admin why. Apps that must never be proxied by
  a host, such as SHIP, never allow it.
- **The site.** Host and app are on the same site, both on https (§13.1). The host refuses a gated docking otherwise.
- **The host's admin, at pairing** (§10.1). They tick an acknowledgement next to these words, with the names filled
  in: "HomePort serves <app> through its own gate, so HomePort can see everything <app> shows. Docking adds no
  separation between them." The screen also says whether the gate names the signed-in person to the app (identity
  headers, below).
- **The app's admin, at the app's approval page** (§10.3), which shows the same fact from the app's side.

**What both sides record.** The pairing URL carries `gated=1` (§10.2), and the app refuses a gated pairing unless its
manifest allows it (§10.3). The app answers `gated=1` on approval, and the host treats an approval without it as an
error (§10.4). Both sides store `gated: true` with the pairing.
- The app MAY show "Docked in <host> (proxied)" wherever it shows the pairing, including its docked layout.
- The host SHOULD mark the tab as gated in its own admin pages.
- If the host's gate starts or stops serving a docked origin (the gate app is added, removed, enabled or disabled,
  the gate as a whole is turned on or off, or the proof above gets a different answer), that's a new trust level: the
  host doesn't dock the tab until it has paired again (§10.9), and offers "Open in a new window" meanwhile.

**The gate changes nothing in the app's responses.** For a gated docked app's host, the gate:
- injects nothing: no bar or other script (the host keeps its bar off for that host), and no body rewriting of any
  kind;
- passes the app's `Content-Security-Policy` (`frame-ancestors` included), `Content-Security-Policy-Report-Only` and
  `X-Frame-Options` exactly as the app sent them, and adds none of its own. It doesn't rewrite the app's redirects or
  validators either (in HomePort: "Showing inside HomePort" stays on "Let the app decide", or since 1.8 "Let the app decide, or else
  only HomePort", and "Fix http:// redirects" is off);
- sends no `Remote-*` identity headers unless that gate app's own identity-headers setting (`identityHeaders` in
  HomePort) is on. Pairing never turns it on;
- still strips the host's own cookies both ways: the host's session and gate cookies never reach the app, and a
  `Set-Cookie` from the app for one of them never reaches the browser (§13.5). A gated docking passes the app no
  credential that authenticates to the host or its gate: a gate setting that would forward one (HomePort's **Pass the
  Organizr cookie**, for example) has to be off. Cookies the host set for other apps (single sign-on into a media
  server, say) are a different matter: with a shared cookie domain the browser sends them to every gated host. The
  host SHOULD pass a gated docked app only the cookies it names (HomePort's **Cookies the app gets**), which keeps
  them from the app's server; but the app's own scripts can still read any of them that aren't `HttpOnly`, so only
  keeping such cookies off the parent domain (or no shared cookie domain) keeps them from the app altogether;
- may make caching stricter, never looser (HomePort's `Cache-Control: private, no-cache` where the app didn't send
  `no-store`), so a browser checks access again before reusing a page;
- never adds CORS headers to the app's own answers: the app sends its own, for granted origins only. The gate's
  own preflight answers and refusals below are the gate's, not the app's.

Since 1.8 the gate MAY use a second setting for an app it serves (in HomePort: "Let the app decide, or else only
HomePort"): to a response of that app that carries no `frame-ancestors` and no `X-Frame-Options`, it adds a
`frame-ancestors` that lists only the host's own origin. Two limits keep this from ever standing in for the app's
consent:
- it adds nothing to any response of an app that's docked gated, exactly as with "Let the app decide";
- the host's own server-side requests (the pairing check, re-approval and every re-check, below) never get the added
  header, for any app, docked or not yet docked. This is the one exception to judging the headers a browser actually
  gets: the check sees the app's response as if the gate were on "Let the app decide", so only what the app's backend
  sent can pass it.

Apart from these, the gate changes only what any HTTP proxy does in transit (hop-by-hop headers, transfer coding),
and passes WebSocket upgrades through (an app whose UI runs over a WebSocket, such as Blazor Server, needs that). On
the way in, it sets `X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Host`, replacing what the browser sent;
the app believes them only from the gate's address, which it lists as its trusted proxy. The gate's access rule still
applies, unchanged: docking lets in nobody the gate wouldn't.

**Gate settings a gated docking needs.** The host checks these itself. It refuses to pair while one of them differs,
and stops docking the tab while one does, offering "Open in a new window" until it's set back:
- the gate app sends the public host name, injects no bar, leaves framing to the app, rewrites no redirects and
  forwards no credential of the host's or its gate's (in HomePort: **Send the public host name** on; **HomePort bar**
  off; **Showing inside HomePort** on **Let the app decide** or, since 1.8, **Let the app decide, or else only
  HomePort**; **Fix http:// redirects** and **Pass the Organizr
  cookie** off);
- the gate app reads no shared sign-in cookie, and the host accepts none without the `__Host-` prefix as a sign-in of
  its own (§13.5; in HomePort: **Host-only cookie** on for that gate app, **Where the Organizr cookie signs people
  in** in effect only for forward auth, and no fallback to the pre-migration `homeport_session` cookie, as §13.5
  says).

The pairing screen also shows, without blocking:
- which cookies the gate passes the app (HomePort's **Cookies the app gets**). Naming them is RECOMMENDED, and the app's
  own cookies have to be on the list or the app breaks: Rigging, for one, needs `__Host-rigging*`, `rigging_theme`
  and `.AspNetCore.Antiforgery.*`;
- other gate apps that still read the shared sign-in cookie (§13.5).

The host SHOULD treat changing one of the required settings, or the gate app's backend address, on a gated docked app
as a high-risk change, with the confirmation or fresh sign-in it asks for its other high-risk gate changes, and audit
it.

**Fetching the manifest, its icons and checking framing.** An anonymous GET to a gated app's public address would
only reach the host's own sign-in or handshake. So for a gated app, the host's server sends the manifest fetch
(§11.4), the connect-time icon copies (§11.2), the framing check and each surface check (§10.4) through its own proxy
path, straight to the gate app's backend:
- with `Host` set to the app's public name, as the gate sends on live requests (a gated docking needs the gate app to
  send the public host name), and the forwarded headers the gate sets on live requests;
- with no cookies, no credentials and no identity headers;
- through the gate's own response handling, so the host judges the headers a browser actually gets.

Only a response the app's backend sent counts as proof. A page the gate generates itself (unavailable, maintenance,
refusal or handshake) carries the gate's own `frame-ancestors`, which says nothing about what the app allows. So the
host never judges one: at pairing the check fails with "couldn't reach <app>", and on a re-check it's inconclusive,
like a timeout, so docking pauses until a real answer comes back.

§11.4's who-and-when, size, format and caching rules apply. Its "how" and "where to" are the gate's own for that
backend (the scheme, certificate setting and address the gate uses for live requests), with one GET, no cookies or
credentials and 5 s in all. For icon copies, the host's image checks and §11.2's 256 KiB limit take the place of
§11.4's size and format rules. The manifest fetch and the icon copies follow no redirects. The checks follow only those to the exact app
origin, at most 3, each sent through the proxy path again, never to the address a `Location` names. The gate gets no
anonymous exception: the public can't reach any page or file of the app without passing the gate's access rule.

**The gate's pages inside the frame.** A gated app's docked frame can show the host's gate pages: the handshake page
on the host's own origin, and the refusal (`403`), maintenance and error pages the gate serves on the app's host. For
a gated docked app:
- those pages MAY be framed by the host's own origin, and by nothing else;
- they never show a sign-in form or take a credential inside a frame (§12.1). Where the gate would send someone to
  sign in, a framed request (`Sec-Fetch-Dest: iframe`) gets a "Sign in to <host>" page instead, on the host's own
  origin, never on the app's host. The frame can't navigate the top window, so its button opens the host's sign-in at
  the top level in a new tab (the frame's `allow-popups-to-escape-sandbox` lets it out of the sandbox), which returns
  to the docked tab at the page the person was on (§9). The framed page listens on a same-origin channel of the
  host's own (`BroadcastChannel` or `storage` events, as in Appendix A) and, when the sign-in says it's done, loads
  the app's page again in its own frame; with no signal it offers "Finished? Reload". It needs no message to the
  host's top page, so §6's rules stay as they are;
- the whole handshake stays same-site: every frame ancestor and every redirect hop (the app's host, the host's
  origin, the app's host again) is on the same registrable domain, so the app's `SameSite=Strict` cookies and the
  gate's `SameSite=Lax` cookies keep working in the frame.

**The app's own pages.** Gated docking changes nothing in §12.2 and §12.3:
- the app's own sign-in, second factor, token and approval pages MAY stay `frame-ancestors 'none'` if it has not
  opted into full-app framing for the host. The top-level button of §12.2 applies in that case; signed out in the
  frame, the app shows it and comes back to the docked tab after sign-in;
- with full-app framing, the UI for all these pages MAY be framed when the app opts in for that host. Pairing
  approval always stays top-level, and a third-party sign-in provider that refuses framing still does too;
- without full-app framing for that host, actions that approve or apply changes, such as Rigging's plans, stay at the
  top level only, as in 1.2, and apps SHOULD make them unforgeable by the host with independent proof;
- with full-app framing for that host, a frame is not proof for approve-and-apply operations: the gated host can see
  and change top-level traffic as well. The app MUST get independent approval from a different device/channel or executor
  (for example Rigging's host CLI), bound to the exact plan; a click in the frame, or a response generated through
  the proxy, is never sufficient. The frame may show the operation and its status;
- a gated host sees top-level and framed traffic anyway. Full-app framing therefore hides nothing from its proxy;
  the app's admin still decides per host and must acknowledge that trust level (§10).

**The app's own check** (informative). A gated app can check that it's served as it was paired: every request should
come from the host's gate, the proxy it trusts, with `X-Forwarded-Host` naming its public name. A request that arrives
any other way (straight to the app's port, past the gate) means the gate isn't the only way in, and the app warns its
admin. It's a warning, not a protection.

**Status and badges reads** (§8.4, §8.5) for a gated app go through the gate like any request, carrying the gate's
cookie for the app's host, and the gate's access rule applies to the GET. Their CORS preflight carries no cookies, so
the gate would refuse it. For a gated docked app the gate answers the preflight itself, from its pairing: an `OPTIONS`
to exactly the snapshot's `status.path` or `badges.path`, with `Origin` exactly the host's own origin,
`Access-Control-Request-Method: GET` and `Access-Control-Request-Headers` naming only `dock-request`, for a pairing
granted `status` or `badge` respectively, gets §8.4's `204` with its CORS headers. Any other preflight gets the gate's
usual answer, and no preflight reaches the app. When the gate itself refuses the GET that follows (`401` before the
handshake has run in that browser, or `403`), it sends the same CORS headers for that origin and path, so the host can
tell a refusal from a network error: §8.4's "Sign in to <app> to see status" opens the app in the docked tab only
when `fullApp` is explicitly true; false or unknown opens at the top level, as §8.4 says. The gate's own handshake still never takes a host
credential in a frame (§12.1). The app's answer to the GET still decides: it sends CORS headers only to a granted
host origin, so the browser reads nothing the app didn't allow.

## 14. Recommended deployment (informative)

- **Addresses.**
  - Give host and app their own subdomains of one registrable domain: `homepage.example.com` and `ship.example.com`.
  - Never put a docked app on a path of the host.
- **Headers.** Both send:
  - the §13.3 set;
  - `script-src 'self'`, with no inline script (a small same-origin `<head>` script is fine for the `window.name`
    hint);
  - `Origin-Agent-Cluster: ?1`;
  - COOP `same-origin` on top-level pages;
  - CORP `same-origin`, except `same-site` on the app's icons;
  - `nosniff`;
  - `Referrer-Policy: strict-origin-when-cross-origin`;
  - a deny-by-default `Permissions-Policy`.

  Turn Trusted Types on in report-only mode first.
- **Iframe.** Use the §13.4 third-party set even for first-party apps that work with it. Allow only
  `clipboard-write` unless more is needed.
- **Cookies.**
  - Both apps use host-only `__Host-` session cookies.
  - A host that shares cookies with sibling subdomains (for a forward-auth gate, or single sign-on into other apps)
    SHOULD keep its *session* cookie host-only anyway.
  - It SHOULD give each sibling host its own host-only credential through a short code exchange (a gate hand-shake).
  - It SHOULD put only sealed hand-offs on the parent domain.
  - If it can't yet, it SHOULD narrow the cookie domain so the docked app's host is outside it. For example,
    `.homepage.example.com` for gated apps at `<name>.homepage.example.com`, while `ship.example.com` stays same-site
    but out of scope.
- **Pairing storage.** The app keeps paired hosts behind its own admin authorization and audit (§10.6). Pairing
  approval is never framed; other pages follow the per-host §12.2 options.
- **Signing out together.** Once the app is the host's OpenID Connect provider, the host (the relying party) ends the
  app's session on sign-out through RP-initiated logout at the app, and the app (the provider) ends the host's through
  back-channel logout when someone signs out of the app. Until then, a docked app keeps its own "Sign out of <app>"
  inside its account page, and the host's sign-out leaves the app's session alone.
- **Framed passwords and full-app framing.** Turn the §12.2 options on only for a same-site https host you run
  yourself, and plan to move the host's own sign-in to the app as its identity provider, so the host holds no
  directory password at all. Full-app framing is for app admins who intentionally want everything in that host.
- **Gated docking** (§13.7). Keep it for apps the host's gate serves anyway, such as admin tools only the host's
  admins reach. Keep the gate app's identity headers off unless the app needs them, keep the app reachable only
  through the gate, and serve every other docked app straight from its own origin.
- **Approvals.** Pairing approval stays top-level on the app's own origin. For other approvals, the UI may stay in
  the frame when full-app framing is enabled; where a forged approval would cost a lot, require independent proof
  (another device/channel or an executor), not a frame click. A check code sent out of band and a per-admin phrase
  make a look-alike easier to spot.

## 15. Adoption kit

- **`dock.js`.** A dependency-free helper under Apache-2.0. Each release states its version and SHA-256.
  - It MUST be **CSP-safe and Trusted Types-safe**: no `innerHTML`, `outerHTML`, `insertAdjacentHTML`,
    `document.write`, `eval`, `new Function`, string `setTimeout`/`setInterval` or other string-to-code sinks, and no
    inline styles. Apps can then turn on `require-trusted-types-for 'script'`.
  - It validates the envelope, origins, sources, sizes, text, paths (§9) and rates, and repeats `hello` (§7).
  - Its optional history hook sends `dock:location` on each navigation.
- **Vendoring.** Apps **MUST vendor a pinned copy** of `dock.js`, check its SHA-256, and serve it from their own
  origin. They MUST NOT load it, or anything else, from a host or a CDN at runtime.
- **Typical use**, in the app's own script file (never inline):

```js
import { Dock } from './vendor/dock-1.0.0.js';              // pinned copy, served from this app's origin
const dock = Dock.connect({
  hosts: window.APP_CONFIG.dockHosts,                         // this app's paired host origins
  capabilities: ['theme', 'navigate', 'sections', 'badge'],
  onTheme: mode => { document.documentElement.dataset.theme = mode; },
  onNavigate: path => router.navigate(path),                  // already checked by dock.js
  trackHistory: true,                                         // sends dock:location on each navigation
});
dock.sections([{ id: 'me', label: 'My profile', path: '/me' }], 'me');
dock.badge({ tone: 'info', label: 'Recovery not set up', reason: 'recovery-missing' });
```

- **Testing.** A static test host page, and the host's "Test a docked app" page, show every message (accepted or
  rejected, with the rule it broke) and check the §13.3 headers.

## 16. Conformance checklist

**App**
- A1. Sends `dock:hello` only when framed, only to paired host origins, at 0, 500 and 1,000 ms (§7).
- A2. Accepts only `window.parent` with a paired origin, after `welcome`. Never `null`, never `*` (§6).
- A3. Sends only granted types, within the size, text and rate limits (§6).
- A4. Every path passes §9. Ignores navigation to the targets listed in §8.1. Since 1.3 no reported path (`dock:location`,
  the history hook, `dock:sections`, `dock:results`) carries a secret; the app reports a safe path instead (§9).
- A5. Sends `dock:location` on every navigation. Sends the live, rights-filtered `dock:sections` right after `welcome`,
  and an empty list when signed out. Since 1.3 an optional section icon is a same-origin path declared for that
  section in the manifest; a runtime icon MUST NOT be used to grant access or to load an undeclared asset.
- A6. Sends exactly one `dock:results` per search, within the timeout, with navigation items only and no secrets.
- A7. With `shortcuts` granted, forwards Ctrl+K and doesn't open its own palette.
- A8. Applies `theme` to the page only. Leaves `theme` out of its capabilities if it opts out.
- A9. Its manifest is static, public, anonymous and valid. Its icons send a suitable CORP.
- A10. Its pairing page is unframeable, needs an admin, shows the origin and capabilities, checks `return_uri`, echoes
  `state` and returns the approved capabilities. The approval form submits to the app itself; only that page must
  also include the exact validated return origin in CSP `form-action` when it differs from the app's origin, for the
  303 redirect (§10.3, §13.3).
- A11. Every page that takes a password opens at the top level, unless a §12.2 option is enabled for that host
  with all its conditions. Full-app framing (since 1.3) also permits the app's own sign-in when it can frame it;
  a third-party provider's refusal is still top-level. It never relies on `window.opener`.
- A12. Sensitive actions run only at the top level, unless a §12.2 option is enabled for that host, with its
  click guard, step-up and second factor. With full-app framing (since 1.3), trust settings, setup, revocation,
  delegation, imports and secret actions are available in the frame with those guards. Pairing approval stays
  top-level; a gated app with full-app framing for that host still needs independent proof for approvals (§13.7).
  Since 1.6, step-up in the frame follows the app's own setting exactly as at the top level, except the visibility
  fallback (A26).
- A13. Never loads host code. `dock.js` is vendored and pinned.
- A14. Sends the §13.3 headers. Its session cookie is `HttpOnly`, `Secure` and `SameSite=Lax` or `Strict`, and never reaches the host's host (§13.5); host-only `__Host-` is recommended.
- A15. Standalone, and when framed without a Dock host, works as before.
- A16. With `surfaces`: each surface page lists only hosts granted it in `frame-ancestors`, does its own handshake,
  sends `dock:resize` and `dock:open` only within the limits, shows nobody's data without a session, and treats
  `dock:context` as a hint (§8.3). Since 1.8 it MAY send `dock:dialog` (§8.2) for boxes that need an answer, sends
  `false` when the last one closes, and within the rate limit keeps the latest unsent value rather than dropping it. Tests cover open and close, two boxes on top of each other, a reload with a box
  open, and a host that doesn't know the message.
- A17. With `status`: CORS only for granted host origins, `Dock-Request` and same-site required, `401` without a
  session, `self` plus only accounts the person may manage where admin areas are allowed for that host, rate limits,
  `no-store`, and only the §8.4 fields.
- A18. Treats `dock:welcome`'s `subject` as a hint, and shows "signed in as" with "Switch account" when its session is
  someone else's. Validates a theme `accent` before deriving anything from it.
- A19. With `badges` (since 1.2): §8.4's CORS, same-site, session and rate rules, `401` without a session, `no-store`,
  only the person's own badges, and at most 8 within the `dock:badge` limits (§8.5).
- A20. With `subjects` on a surface, and for `admin.user` and `admin.group` whether they list any: lists only the kinds it takes, treats a subject as a hint resolved with the
  person's own rights, and shows the same "Not available here" for missing and forbidden subjects (§8.3).
- A21. With `embed.hostGate: "allowed"`: refuses a gated pairing for an http or cross-site host, treats a pairing from
  a host whose gate it knows serves it as gated even without `gated=1`, answers `gated=1`,
  records the pairing as gated, keeps its approve-and-apply actions at the top level (SHOULD add independent proof)
  unless full-app framing is on for that host, in which case it MUST require independent proof that is never a frame
  click or a proxy-controlled response, and inside the frame shows the open-at-top-level button for every page it
  keeps unframed (§10.3, §13.7). Apps that must never be proxied leave it out.
- A22. Since 1.3: `host.tab` and `host.tabPath` are validated against the paired welcome origin (§9.1), never
  trusted as a redirect target without the app's own preference, and never contain app secrets. Full-app framing
  is stored per host by the app's admin; it doesn't weaken the pairing approval exception or MFA. The app MAY
  report `fullApp` in a docked-tab hello; an app implementing full-app framing MUST send `fullApp=1` or
  `fullApp=0` in every allowed pairing return, only for that exact host; older hosts ignore the extra field.
  Legacy apps may omit it. An app that redirects top-level visits into the host never redirects one carrying
  `dock_standalone=1`, remembers that choice for the browser session, and shows a visible "Stay here" option (§9.1).
- A23. Since 1.3: an opted-in host can reach every app-owned feature from the frame, including setup, revocation,
  trust changes, delegation, imports and secret actions, with the §12.2 guards. Pairing approval stays unframeable;
  only a third-party sign-in flow that actually refuses framing stays top-level. The app decides this from what it
  can check: its own admin's per-origin full-app setting and a valid `dock:welcome` from that origin. Without both,
  it applies the legacy rules; a gated approval never trusts a frame click as proof.
  The app's admin may hide the in-frame identity cue per host; that does not relax click guard, step-up or MFA.
- A24. Since 1.4, with `manage`: each `user` and `group` template has `{id}` exactly once, the other values have no
  `{id}`, and no value has a fragment. Opening a `manage` page changes and submits nothing by itself; any change needs an
  explicit action on the page. The app authorizes every visit with the person's own rights, so a missing object and no
  rights look the same (§11.5).
- A25. Since 1.5, with `changes`: sends `dock:changed` only after the save committed, with exactly `dock`, `type`, `kind`
  (`user` or `group`) and a lower-case `objectGUID`, after every committed save, either on its own or folded into a later hint, at most
  2 a second per frame, keeping the latest unsent hint instead of dropping it, and not at all without `objectGUID`; and the first directory read that starts after the hint returns the committed
  state, by expiring any cache and never editing it, with no caller-controlled way to skip the cache (§8.2).
- A26. Since 1.6, with a §12.2 option on for a host: every framed sensitive submit has the click guard (a trusted
  event, a focused document and 500 ms of visibility) and refuses the submit without it, whatever the step-up setting.
  Where the browser can't report IntersectionObserver v2 `isVisible`, that submit asks for a new step-up even with
  step-up off; an earlier confirm, however recent, doesn't count. Weakening or turning off the step-up setting always
  asks for a new step-up for that change, and so does widening which hosts may frame the app or what they may do (since 1.8, a change that only tightens,
  judged on the stored result as §12.2 says, follows the step-up setting; tests cover a mixed change, a removal that
  leaves a list empty where empty means unrestricted, and removing a per-host restriction, which all still ask). The observed element holds the control
  and its explanation, a pointer submit needs 500 ms over the control, and a keyboard submit needs 500 ms of focus with
  no autofocused or default sensitive control. Every framed sensitive submit goes through the guard (a test checks every control that can make one, not only samples), a group the app
  sets to always ask still asks in the frame, and the app decides on its server. Tests show each case: a covered frame, a clipped explanation, a frame
  visible for less than 500 ms, a pointer over the control or keyboard focus for less than 500 ms, an unfocused document, an untrusted event, and a browser without `isVisible` both
  with step-up off and with a recent confirm that doesn't count. With step-up off,
  a framed sensitive submit in a browser that reports `isVisible` asks for nothing more than the top-level page would.
- A27. Since 1.7, with full-app framing: the option starts ticked only for a new, ungated pairing whose request had
  `fullApp=1`, with both origins on https and on the same site by the app's own full list (§13.1), on its own line with
  the consequence, and it can be unticked with the rest still approved (§12.2). Tests show it starts **unticked** for each
  of: no wish, `fullApp` with another value or sent twice, http on either side, another site, a shared suffix from the
  list's private section, an IP address, a missing or unreadable list, one without any date, one more
  than 365 days old (one of 180 to 365 days still counts, with the warning in A30), a gated request, and a
  re-approval where it was off. An answer without the option stores it off, whatever the wish said.
- A28. Since 1.7, with `host_tab`: ignores a value that fails §9.1's rule, or that was sent twice, asks its admin
  instead, and still pairs. Accepts a query or fragment, such as `/#SHIP`. Shows it only as escaped text next to `host_origin`, joins it only onto that origin, decides nothing
  about access with it, and never redirects or links to it because it was sent. Tests cover `//other.example`, `https://other.example/`, `/\other.example`, `/%2fother.example`,
  a control character, 257 characters, and markup in the value (§10.2).
- A29. Since 1.7: returns another contract's parameters only when the start carried that contract's own, and grants the
  same docking with and without them (§10.2).
- A30. Since 1.7, when it uses the list rule: at 179 days old the list counts without a warning, from 180 to 365 it
  counts and the app's admin sees a warning, and from 366 it's outdated and counts as not known. Tests cover a list dated by its `VERSION` line, one without that
  line dated by its shipped upstream commit date, and one with neither, which counts as not known (§13.1).

**Host**
- H1. Checks both origin and source for each tab. Never `null`, never `*`. Keeps effects to that tab (§6).
- H2. Enforces the size, text, rate and timeout limits, and renders text only.
- H3. Uses only `replaceState` on `dock:location`. Deep links survive refresh and sign-in.
- H4. Grants are the intersection of what the app offers, what the host implements, and what both admins approved.
  Ungranted messages are ignored.
- H5. Follows the manifest fetch rules (§11.4). Keeps a snapshot, and asks for approval again only on the §11.4
  re-approval triggers.
- H6. Pairing: `state` is bound to the admin and session, used once and short-lived. The credential-free framing check is
  the proof.
- H7. Iframe attributes as in §13.4. Never the host's own origin.
- H8. Sends no user identity or other tabs' data to apps, apart from the `subject`s, `status` reads and, since 1.4,
  the `objectGUID` in a manage link an admin opens, as §12.1 allows.
  Search queries go only to granted apps (§12.4).
- H9. Its session cookie is `HttpOnly`, `Secure` and `SameSite=Lax`, or `Strict` only if it pairs apps on its own site alone (§13.5), and never reaches the app's host (§13.5), or the
  admin accepted the weaker-isolation exception explicitly at connect and the pairing is shown as "weaker isolation",
  or the docking is gated and its gate strips the cookie both ways (§13.5, §13.7).
- H10. Sends the §13.3 headers. Never asks for its own password inside a pane.
- H11. "Open in a new window" is always available for a docked tab.
- H12. With `surfaces`: shows only granted surfaces, only to people who can open the docked tab, with the §13.4
  attributes, a handshake bound to each frame, a clamped height that never changes width or position, and a label
  with the tab's name and icon (§8.3). Since 1.8, on `dock:dialog` it only dims that box's own action buttons, which
  still work, never its label or Close, and ends the dimming on a click on a dimmed button, `false`, a new document,
  a new welcome, the box closing or 5 minutes; after the 5 minutes it ignores `true` until a new document or welcome
  (§8.2). Tests cover a
  missing `false`, a wrong type and more than 2 a second.
- H13. Docks one app per origin, in one tab at most; pairing it again is re-approval only for the same base path and
  `id`. Re-approval in place keeps the old grants until the new pairing's check succeeds (§10.9).
- H14. With `status`: reads only from its pages in the browser, at most 100 ids a request, shows the answers
  read-only and keeps them in the page, shows `self` only when it's the host's own person, and shows "Sign in to <app>
  to see status" on `401` (§8.4).
- H15. With `badges` (since 1.2): reads only from its pages in the browser, for pairings granted `badge`, at most once
  a minute per app while its navigation is visible and not while the tab's frame has said hello, shows the answer as
  text on that tab only, shows nothing on anything but a valid `200`, and keeps the answers in the page (§8.5).
- H16. Sends a `dock:context` subject only of a kind the surface takes, only from its admin pages (§8.1, §8.3).
- H17. Gated docking (§13.7): docks an app its gate serves only at exactly `https://<gate host>` on the default port,
  with the gate on and proven in the path at pairing and on every re-check, when the manifest allows it, on the same
  site, after its admin acknowledged the plain words; sends `gated=1` and
  requires it back; fetches the manifest, copies its icons and runs the checks through its own proxy path; its gate
  injects nothing,
  passes the app's framing headers as sent, adds no identity headers unless that gate app's setting is on, strips its
  own cookies both ways, forwards no credential of its own or its gate's, and keeps its access rule; it refuses to
  pair, and stops docking, while a gate setting §13.7 needs differs; its gate pages in the frame are framable only by its own origin and
  never take a credential there, and its `frame-src` includes `'self'`; it answers only the listed status and badges
  preflights itself, with CORS headers on its own refusals of those reads; and it stops docking the tab when the
  gated status changes until it has paired again.
- H18. Since 1.3: for a docked tab it MAY send `host.tab` and `host.tabPath` in `dock:welcome`. It omits them for
  surfaces and ordinary tabs. It sends only a same-origin reference to that tab, validates the template, and never
  sends an arbitrary URL, an origin, another tab or a secret (§9.1). When it opens a docked app outside the frame it
  MUST add `dock_standalone=1` to the app path (§9.1). A host opening status sign-in in the docked tab
  MUST remember an app's valid `fullApp` report per exact paired origin and open the frame only for true; false
  and unknown stay top-level. It never sets the option itself.
- H19. Since 1.3: when a host displays section icons, it uses only public assets declared for that section in the
  manifest snapshot, fetches them under §11.4 and renders them as images, never inline SVG or HTML. It keeps labels
  visible and may hide icons by preference; missing or invalid icons never hide the section itself.
- H20. Since 1.4, with `manage`: shows links only on admin pages and only to people who can open the docked tab;
  substitutes only a canonical lower-case `objectGUID` into the raw template, then checks the result under §9; never
  fetches the link; adds `dock_standalone=1` when it opens one outside the docked tab; in the tab, sets the frame's
  `src` and offers a new window with a clear message when the page doesn't come up; drops a bad entry without
  refusing the manifest; and shows a changed `manage` in the update diff without asking for approval (§11.4, §11.5).
- H21. Since 1.5, with `changes`: accepts `dock:changed` only from that frame's window and paired origin in the current
  session, at most 2 a second per frame; drops it silently for any other `kind`, a malformed `id` or an extra field;
  never shows or trusts it, and treats it on its server as untrusted input from that person; coalesces hints per app at
  its server into at most one read every 2 seconds that picks up every changed object, not only the hinted one, with a trailing read instead of a drop, within the app's read
  limits; and shows nothing that depends on whether the hint matched (§6, §8.2).
- H22. Since 1.7, with the wish: sends `fullApp=1` only when its admin chose it, for an ungated pairing with both origins
  on https and on the same site by the full list (§13.1), and preselects it only then. Shows the option as on only after its
  own check passed and the app itself reported it, never from the wish or the browser's return alone, and docks normally when it wasn't granted (§10.2).
- H23. Since 1.7, with `host_tab`: sends only the docked tab's own reference, within §9.1's rule, and leaves it out when
  it doesn't fit, never cut (§10.2).
- H24. Since 1.7: accepts one return per `state`, and repeats only its own read-only check, in the same browser session
  (H25). It ignores another contract's parameters unless it sent that contract's
  own (§10.4).
- H25. Since 1.7: after a check without a usable answer it repeats only that check, within the 10 minutes. The repeats are
  read-only GETs without credentials, and only the browser session that started the pairing can ask for them. Tests show
  that another session of the same admin, another admin, and a repeat after the 10 minutes are refused, that a failed
  repeat leaves the tab and its grants as they were, and that a repeat can't widen what the return approved (§10.4).
- H26. Since 1.7, when it uses the list rule: warns its admin once the list is 180 days old, and counts it as
  outdated after 365 or without a date (§13.1).

## 17. Registered tokens

These are open sets. New values arrive with a document revision.

| Set | Values in 1.2 |
|---|---|
| Capabilities | `theme`, `navigate`, `sections`, `badge`, `search`, `shortcuts`; since 1.1 `surfaces` and `status`. Since 1.2 `badge` also covers the badges read (§8.5). Since 1.5 `changes` |
| Surface names (since 1.1) | `account.profile`, `account.security`, `admin.user`; since 1.4 `admin.group`. Hosts ignore names they don't know. Since 1.2, names outside this set are app-namespaced (§8.3), and `account.` and `admin.` stay reserved for standard names. Known so far: `rigging.wire` (Rigging: wire an app up; takes `container`, `project` and `hostname`) |
| `subject.kind` (since 1.1) | `user` (`id`: the directory object's `objectGUID`, §6). Since 1.4, `group` (`id`: the group's `objectGUID`, for `admin.group`). A host whose directory has no `objectGUID` (OpenLDAP's `entryUUID`, say) doesn't send a `user` or `group` subject, and shows no `user` or `group` manage link (§11.5). Since 1.2, for surfaces that list them (§8.3): `container` (a container's name, never its id), `project` (a project's name) and `hostname` (a DNS name), with the forms in §6 |
| `embed.hostGate` (since 1.2) | `refused` (the default) and `allowed` (§13.7) |
| Result `kind` | `page`, `person`, `user`, `group`, `device`, `document`, `media`, `item`. Unknown kinds are grouped under the token itself. **`action` is reserved and MUST NOT be used in 1.x** |
| Badge `reason` | `password-expiry` (`warning` while inside the app's notice window, `danger` once expired); `recovery-missing` (`info`); `mfa-setup`; `approvals`; `updates`; `other` |
| Section `requires` (a hint) | `signed-in`, `admin`. Apps MAY use others. Hosts treat unknown values as "don't show before the live list" |
| Link `rel` | `account`, `password`, `help`, `status`; since 1.1 `signin` (the app's sign-in page; top-level for legacy or actually unframeable third-party sign-in, in the docked tab when full-app framing is known to be on and the app can frame it, since 1.3) |
| Shortcut `name` | `search` |
| Pairing parameters (§10) | The start: `dock`, `host_origin`, `host_name`, `return_uri`, `state`, `capabilities`; since 1.1 `surfaces` and `permissions`; since 1.2 `gated`; since 1.7 `fullApp` and `host_tab`. The return: `state`, `result`, `capabilities`; since 1.1 `surfaces`; since 1.2 `gated`; since 1.3 `fullApp` |
| Prefixes for other contracts' pairing parameters (since 1.7, §10.2) | `connect_` (OwnWaters C29, Connect) |
| Browser permissions a host MAY grant | `clipboard-write`, `fullscreen`; since 1.3 `publickey-credentials-get` and `publickey-credentials-create` are optional (see below). Granted per pairing and delegated in the frame's `allow` only (§13.4) |
| Browser permissions for framed passkeys (since 1.3) | `publickey-credentials-get` and `publickey-credentials-create`. An app MUST declare them in `embed.permissions`; the host MUST explicitly grant them for that pairing and delegate them to the exact app frame origin (for example `allow="publickey-credentials-get 'src'"`). The app MUST honor the browser's same-site/https and relying-party constraints and its own MFA policy. A host does not automatically restore a grant stored under 1.0; an app cannot assume it is granted. An older host ignores these tokens as it did in 1.1; the app offers another enrolled factor or clearly refuses an operation if its policy requires a factor unavailable in that frame. These are browser permissions, not a grant to a third-party sign-in page that itself refuses framing |

## 18. Implementer notes for the first pair (informative)

- **SHIP** advertises:
  - capabilities: all six of 1.0 today; `surfaces` and `status` are planned for SHIP 1.2 and later;
  - result kinds: `page`, `user`, `group`, `device`;
  - `search`: `{ "maxResults": 15, "timeoutMs": 500, "minQueryLength": 2 }`.

  It always replies within 500 ms, including the broker round trip. If the directory misses SHIP's internal 400 ms,
  the reply holds page results only.
- **SHIP's pairing** happens at `/connect/dock`.
  - It offers "pages only" or "pages and directory" for `search`, and "Also allow the admin console in <host>" (the box
    starts ticked).
  - Pairings are stored in broker policy (`settings.update`): origin, name, approved capabilities, the console flag,
    paired at and paired by.
  - The CSP is the union of `Ship__Hosting__FrameAncestors` and the paired hosts. `Ship__Hosting__FrameScope` stays a
    global ceiling.
  - Without full-app framing (since 1.3), these always run at the top level: resetting someone else's password,
    revealing LAPS or BitLocker secrets, delegation writes, and Settings saves. With it, these are available in
    the frame with the §12.2 guards.
- **SHIP 1.2 (planned)** implements the §12.2 exception as a per-host option, "Account and password pages", next to
  the console flag. At pairing it starts ticked for same-site https hosts and unticked otherwise; existing pairings
  start off.
  - With it on, the password pages and `/me` with its tabs are framed for that host; for hosts that also have the
    console, admin password resets, new or copied users, family accounts and most of `/settings` too.
  - Without full-app framing, never framed for any host: `/connect/dock`, the `/settings` panels that change trust
    (embedding and Dock, admin access networks, Entra sign-in, hosting and the broker connection), `/setup`,
    `/secure-account`, delegation, bulk import, BitLocker key search, and the Microsoft sign-in start and callback.
    With full-app framing, only pairing approval and Microsoft's external sign-in remain top-level.
  - SHIP decides in-frame or top-level from the welcome's origin, and stays top-level until a welcome arrives from a
    host with the option; never-framed pages reached by client-side routing become the top-level button.
  - Sensitive submits carry SHIP's click guard; without IntersectionObserver v2, SHIP asks for step-up on every guarded
    framed submit. Framed changes ask for an authenticator code where the person has one,
    and every framed sensitive action is audited with the host origin.
- **SHIP with full-app framing (since 1.3, opt-in per paired host)** can expose everything from its standalone UI
  in HomePort, including trust settings, setup, revocation, delegation, imports and secret actions, with the guards
  in §12.2. Pairing approval remains top-level; Microsoft sign-in stays top-level while it refuses framing.
  An app-side preference MAY send top-level SHIP visits into the paired HomePort tab; it uses `host.tab` and
  `host.tabPath` as hints, never as permission to redirect or frame by themselves.
- **OwnWaters policy** (informative here): suite apps MUST offer the full-app option, and SHIP and Rigging must not
  reserve their own features for standalone use once it is on for a paired host. Other apps may implement it
  optionally; this protocol does not require a host or app to grant it.
- **SHIP's surfaces (planned)** are `account.profile`, `account.security` and `admin.user`. For `admin.user`, SHIP
  accepts only an `objectGUID` subject. Protected accounts show their status read-only, with "Manage in SHIP" for
  changes, which opens SHIP at the top level.
- **SHIP copies** recovery codes, authenticator keys and set-password links, so it asks for `clipboard-write`.
- **SHIP is never gated.** It takes passwords and must never be proxied by a host, so its manifest leaves
  `embed.hostGate` out (or says `"refused"`). It may declare `badges` (planned) for its tab's markers.
- **Rigging (planned)**, the OwnWaters app that wires the other apps up, is served by HomePort's gate on purpose, to
  Admins only, on its own subdomain of HomePort's site on port 443, and docks gated (§13.7).
  - Its 1.2 manifest adds `embed.hostGate: "allowed"`, `badge` with `badges`, and `surfaces` to `theme`, `navigate`
    and `sections`. It doesn't declare `status` in v1. It pairs by configuration until it has a pairing page (§10.8),
    and records the gated flag from its own settings, treating a pairing from HomePort as gated when HomePort's gate
    lists Rigging's own public host name.
  - **`rigging.wire`** (`minHeight` 160) shows an app's wiring status and a "Wire this app" button that opens Rigging's
    docked tab at its Wire form (`dock:open`), or Rigging at the top level. It never changes anything by itself and
    never approves. HomePort may show it in its gate's "Add app" panel, with the host name being added, and in an
    existing gate app's panel, with that app's host name. It takes `hostname` first, and `container` (by name) and
    `project` when HomePort knows them, for example from the app's upstream. Its check goes through the proxy path,
    like the tab's.
  - Without full-app framing its sign-in, second factor and tokens stay `frame-ancestors 'none'`. With it, Rigging
    can frame its own pages, including token creation, if it opts in for that host; external Entra sign-in stays
    top-level if it refuses framing. Agent plans are approved only with `rigging-agent plans approve` on the host,
    and HomePort's steps on HomePort's own page; the pane has no approval authority (§13.6).
  - Its cookies (`__Host-rigging`, `__Host-rigging-pending`, the antiforgery cookie) are `HttpOnly` and
    `SameSite=Strict`, and its gate entry passes `__Host-rigging*`, `rigging_theme` and `.AspNetCore.Antiforgery.*`.
    It builds absolute URLs from its own public URL, and believes `X-Forwarded-*` only from the gate's address.
  - It shows "Docked in HomePort (proxied)" in its list of paired hosts, and as a chip in its docked header.
- **HomePort** hides `password-expiry` badges while its own password-expiry banner shows.

## 19. Where this document lives

- **Now.** The canonical copy is this repository, [joshlove007/OwnWaters-Dock](https://github.com/joshlove007/OwnWaters-Dock).
  Implementations link here rather than keep their own copy (a pinned copy may remain only as test data), and each
  records the revision it implements in its own contract file.
- **Before.** Through revision 1.2.0, the canonical copy was HomePort's `docs/dock/` folder. After 1.2.0 merged, it
  moved here unchanged on 2026-12-22. HomePort's copy is now a link here, and SHIP's is to follow. OwnWaters' own docs
  live in `joshlove007/OwnWaters`.
- **Later.**
  - Here it gets tagged releases of the spec and schema, `dock.js` when it first ships (with SHA-256 and Subresource
    Integrity values for vendoring), the static test host, a conformance test suite, and the provisional IANA
    registration of the `dock-app.json` well-known URI.
  - HomePort and SHIP then point to a tagged release.
- **Stable identifiers.** The schema's `$id` is a URN, so it doesn't change when the folder moves.

## Changes

- **1.8.1** (2027-01-02). Clarifications only, from HomePort's host work: no new message, field or token.
  - §11.5: only `user` with `admin.user` and `group` with `admin.group` tie a link to a surface. Only a link that comes
    in the same update as its new, ungranted surface waits, as 1.8.0 said, and it shows when the surface is granted or
    no longer offered. Everything else stays as §11.4 says, and a link already shown never disappears.
  - §8.2: every `load` of a surface frame ends `dock:dialog`'s dimming, also of a page that never says hello.

- **1.8.0** (2027-01-01). One new optional message, one relaxation for apps and three clarifications. Wire version 1
  and manifest format 1 unchanged. Older hosts ignore the new message, and older apps keep asking for every framing
  change.
  - §8.2: `dock:dialog` `{ open }`, surface frames only, under `surfaces`. The host dims that box's own action buttons, which
    still work, never its label or Close, and ends the dimming within 5 minutes, after which it ignores `true` until a
    new document or welcome. The app keeps its latest unsent value within the rate limit. Nothing else changes, and
    the app learns nothing.
  - §12.2, §4: a framing change that only tightens, judged on the stored result (every host ends with a subset of what it
    had, and empty or missing state that means unrestricted counts as widening), follows the app's own step-up
    setting. Anything else, including hiding the in-frame identity cue, still always asks.
  - §11.5: links that come with a new surface or capability wait for its re-approval; several apps offering the same
    link each get their own, named after their tab (informative).
  - §13.7: a gated docking's gate may also be set to "Let the app decide, or else only HomePort", which adds nothing for
    a gated-docked app and never reaches the host's own pairing checks and re-checks, so it can't stand in for the
    app's consent. §13.6 lists the new dimming under what an app can do.

- **1.7.0** (2026-12-31). Two optional pairing parameters and one relaxation for apps. Wire version 1 and manifest format 1
  unchanged. Older hosts and apps pair exactly as before.
  - §10: the pairing start may carry `fullApp=1`, a wish that everything works inside the host, and `host_tab`, the docked
    tab's path. Both are hints: the app's admin decides the first, and
    the second follows §9.1's rule for tab references and is never a security input.
  - §12.2 and §4: with that wish, full-app framing may start ticked on the approval page of a new pairing, only for an
    ungated https host on the same site by the app's own full Public Suffix List, on its own line with the consequence,
    and it can be unticked. A re-approval still never turns it on. The click guard, step-up and the second factor are as in
    1.6.
  - §13.1: what "same site" means where a default depends on it, with the full list, an age limit (a warning from
    180 days on, outdated after 365), where the list's date comes from, and examples.
  - §10.2 and §17: other published contracts may carry parameters in the same start and return, under a registered prefix.
    `connect_` is the first. They never change what a pairing grants, and never carry a secret.
  - §10.4: "used once" is about the return. The host may repeat its own check on an accepted return within the 10 minutes,
    read-only and only for the same browser session.
  - §16 adds A27 to A30 and H22 to H26.

- **1.6.0** (2026-12-31). One relaxation and a stricter click guard for apps. Wire version 1 and manifest format 1
  unchanged. No host change.
  - §12.2: stricter guard for every framed sensitive submit. The observed element holds the control and its words,
    a pointer submit needs 500 ms over the control, a keyboard submit needs 500 ms of focus, and no sensitive control
    is autofocused or the default button.
  - §12.2: in a frame, step-up follows the app's own step-up setting exactly as at the top level. An app may let its
    admin turn step-up off or set it per group of actions. Being framed never removes a step-up, and need not add one beyond the
    existing visibility fallback, which still asks whatever the setting says; an app MAY ask more in a frame.
  - §12.2: the click guard (trusted event, focused document, 500 ms of visibility) stays on every framed sensitive
    submit in every setting.
  - §4: a revision may change an app-side rule the host can't observe that only governs when the app asks its user to
    confirm. §16 adds A26, and A12 follows.

- **1.5.0** (2026-12-31). Additive, wire version 1 and manifest format 1 unchanged.
  - §5, §8.2, §8.3 and §17: a `changes` capability and an app → host `dock:changed { kind, id }` from the docked tab or
    a surface frame, a hint that the app saved, deleted or changed the membership of a user or group. The app paces
    itself to 2 a second per frame and keeps its latest unsent hint.
  - §8.2: the host never trusts or shows it, reads again with its own credential, coalesces hints per app at its server
    with a trailing read, and shows nothing that depends on a match. The first read after the hint returns the
    committed state; a cache is expired, never edited, with no cache-skip option for callers.
  - §2.6 and §6: `dock:changed` is the one message with strict fields. §6 Rates, §13.6 and §16 (A25, H21) follow.

- **1.4.0** (2026-12-30). Additive, wire version 1 and manifest format 1 unchanged.
  - §6, §8.1, §8.3, §12.1 and §17: a standard surface `admin.group` (one group's actions, for a host's group editor),
    taking a `group` subject, an `objectGUID` like `user`'s.
  - §11.2 and §11.5: an optional manifest `manage` object with link templates: `user` and `group` (with `{id}` = the
    object's `objectGUID`), `users/new`, `groups/new` and `apps/connect`. Links only; the app authorizes.
  - §11.4: a bad `manage` entry is dropped, not a reason to refuse the manifest, and a changed `manage` needs no new
    approval. §12.1 and H8 allow the `objectGUID` in a manage link. §16 adds A24 and H20.
  - §12.2: the gated bullet now points to §13.7's approve-and-apply rules.
  - §11.5: opening a `manage` page changes nothing by itself, and a page that doesn't come up in the docked tab gets a
    message with "Open in a new window". The schema refuses a fragment or `{id}` in the plain links.

- **1.3.0** (2026-12-23). Additive, wire version 1 and manifest format 1 unchanged.
  - §12.2: optional full-app framing per exact paired host, decided by the app's admin. It exposes all ordinary and
    sensitive app actions in the frame with click guard, step-up and a second factor where available; only pairing
    approval and third-party sign-in that refuses framing stay top-level. The legacy 1.1 exception and 1.0 defaults
    stay unchanged for hosts that haven't opted in. An existing host may migrate only when its app admin explicitly
    approved both account/password and console framing before the change. The in-frame identity cue is recommended
    and on by default, but the app's admin may turn it off per host without weakening the other guards.
  - §8.1 and §9.1: optional `host.tab` and `host.tabPath` in `dock:welcome` for a top-level app visit to return to
    that host tab. They are host-relative hints; the host never supplies an absolute URL, and the app never sends
    a secret in a host deep link. The app's own preference is required to redirect top-level visits. §7, §8.2 and
    §10 let it report `fullApp` as a hint so a host can choose in-frame sign-in from a status read without guessing.
  - §13.6, §13.7 and §14: a gated app that enables full-app framing for a host may frame approval UI there, but then
    must have independent proof (for example a host CLI or a separate channel) for approve-and-apply. Without the
    opt-in, the 1.2 rule is unchanged: approvals stay at the top level and independent proof is a SHOULD.
  - §9 and §9.1: no secrets in any path the app reports to a host, including the history hook; a host opening a
    docked app outside the frame adds `dock_standalone=1`, which an app never redirects back, with a "Stay here"
    option on any redirecting page, so the loop guard no longer depends on `Referer`. §12 lets the host's own
    loading cover stay over the frame until the first `dock:location` or 1.5 s. The host avoids other overlays
    after welcome, and an app never loops a visit back from the same host's `Referer`.
  - §17 optionally enables passkey permissions for supported same-site https frames; older hosts still ignore them.
    §16 adds A22, A23 and H18, and A4, A22 and H18 carry the reported-path and standalone-escape rules.
  - §8.2 and §11.2: optional, same-origin section icons, declared per section in the manifest and echoed in live
    `dock:sections`. Hosts can hide them without hiding labels or affecting access; §16 adds H19.
- **1.2.2** (2026-12-22). Clarification: §10.3 and §13.3 reconcile the approval page's CSP with its server-side
  303 return to the validated host origin. The form still posts to the app; other pages keep `form-action 'self'`.
  No wire or manifest change.
- **1.2.1** (2026-12-22). Editorial, no normative change: the header and §19 record that the spec now lives in this
  repository, and 1.2.0 is no longer marked a draft.
- **1.2.0** (2026-12-22). Additive: every new field is optional, wire version 1 and manifest format 1 are
  unchanged, and 1.1 apps and hosts keep working as before.
  - Gated docking (§13.7): an app the host's own gate already serves may be docked when its manifest allows it
    (`embed.hostGate: "allowed"`, §11.2; absent means `"refused"`, as before). The host's admin acknowledges at
    pairing that the host can see everything the app shows; pairing carries `gated=1` both ways and both sides record
    it (§10.1 to §10.4, §10.8, §10.9). The gate injects nothing, passes the app's framing headers as sent, adds
    identity headers only where its own setting says so, strips the host's cookies both ways and keeps its access
    rule. The manifest fetch, the connect-time icon copies and the checks go through the host's own proxy path
    (§11.4, §13.7). The gate's pages in the
    frame are framable by the host only and never take a credential there, and the handshake stays same-site. The
    app's sensitive pages and approve-and-apply actions stay at the top level. §2.3, §2.7, §12.1, §12.2, §13, §13.3,
    §13.5, §13.6, §14, A21 and H17 follow it.
  - Badges without a frame (§8.5): the manifest's `badges: { path }`, read by the host's browser with §8.4's CORS
    rules under the `badge` grant, at most once a minute while the host's navigation is visible. A19, H15.
  - Typed surface subjects (§8.3): `dock:context` may carry `container`, `project` and `hostname` subjects to surfaces
    that list them in the manifest's new `subjects`; names outside the standard set are app-namespaced, such as
    `rigging.wire` (§6, §8.1, §12.1, §17). A20, H16.
  - §13.5: session cookies may be `SameSite=Strict` as well as `Lax`, a host's only if it pairs apps on its own site
    alone, because a cross-site pairing's return needs the `Lax` cookie (A14, H9).
  - §13.6, §14: a look-alike approval page in the pane: a top-level approval on the app's own origin is the tell
    against the host's page scripts, and against a host that proxies the app only an approval on another device or
    channel holds, so apps should make approvals unforgeable by the host.
  - §19 and the header: planned the move, unchanged, to `joshlove007/OwnWaters-Dock` once 1.2.0 merged, with HomePort's
    and SHIP's copies becoming links to it (the move is done, see 1.2.1).
  - §12.1: the host's pages that take its own credentials refuse to render in a frame, so no docked frame, gated or
    not, can show the host's sign-in form. §13.3: the host's `connect-src` covers badges reads, and its `frame-src`
    includes `'self'` when it has a gated docking.
- **1.1.0** (2026-12-22). Additive, except one withdrawn browser permission (§4, §17); wire version 1 and manifest
  format 1 are unchanged.
  - §2.8: one product when docked, two when not. A docked app SHOULD render a docked layout after a valid welcome and
    its full layout otherwise; surfaces always use the docked layout; navigation stays in the dock; and the host shows
    the app's title and sections in its chrome, drops its "not loading" hints after the hello and lifts its loading
    cover as §7.6 says.
  - §12.2: an exception lets an app take passwords and run sensitive actions inside a frame for a paired host, when
    the app's own admin enabled it for that host, with a click guard, step-up and a second factor, and with
    pairing, trust settings, setup and session-revocation pages still never framed. §8.1's navigate denylist, §12.3,
    §13.3, §13.6, §14 and A11 and A12 follow it.
  - §8.1, §12.2: the pages the exception keeps never framed are also off-limits to `dock:navigate`, and are replaced
    by a button inside a frame, client-side routes included.
  - Surfaces (§8.3): the `surfaces` capability and manifest field, standard names `account.profile`,
    `account.security` and `admin.user`, the messages `dock:resize`, `dock:context` and `dock:open`, one handshake per
    surface frame, and a sign-in prompt instead of data without a session. Pairing asks for and returns `surfaces`, and
    the host checks each surface page's framing (§10). A16, H12.
  - Re-approval in place (§10.9): a host may pair an already docked tab again, and the app replaces that host's
    approval. A host docks an app origin in one tab at most (§10). H13.
  - `dock:theme` and `welcome.theme` take an optional `accent` (`#rrggbb`), so the host's accent carries into the app
    (§8.1, §2.1).
  - `dock:welcome` may carry `subject`, the host's signed-in directory person, as an account-mismatch hint, when the
    host's admin chose it at pairing (§8.1, §10.1, §12.1). A18.
  - Status reads (§8.4): the `status` capability and manifest field, a credentialed, preflighted browser GET of up to
    100 accounts or `self` (other accounts only where the person may manage them and the app allows its admin areas for
    that host), with fixed read-only fields, CORS only for granted hosts on the same site, and `401`
    shown as "Sign in to <app> to see status", with a new `signin` link `rel` for where that goes. A17, H14.
  - §14: signing out together, once the app is the host's identity provider (informative).
  - The manifest's optional `agent: { mcp, openapi }` field, for discovery only (§11.2).
  - Pairing may send `permissions`, the browser features the host would delegate, so the app's admin sees them (§10).
    `clipboard-write` and `fullscreen` stay grantable per pairing. `publickey-credentials-get` and `-create` are
    reserved until a revision defines passkeys in frames, and a host drops a stored `publickey-credentials-get` grant
    (§17). That's the one narrowing in 1.1, agreed with the only app that asked for it, which never used it.
- **1.0.1** (2026-12-22). Clarifications from the first host and app; no wire change.
  - §6 Text: tab, LF and CR become a space before whitespace collapses (`a\nb` reads `a b`); other control characters
    are still removed.
  - §10.3 and §10.4: an allowed return always carries `capabilities`, possibly empty, and one without it grants
    nothing. Denied and error returns carry none.
  - §10.4: the framing check MAY send `Sec-Fetch-Dest: iframe` and the other Sec-Fetch headers, the app answers the
    same `frame-ancestors` either way, and the host judges the final response after redirects.
- **1.0** (2026-12-21). Final text for version 1.

---

## Appendix A. Password popup flow (informative)

```
Frame (app origin, inside the host)            Popup or tab (app origin, top level, COOP same-origin)
-----------------------------------            ------------------------------------------------------
click "Sign in" -> window.open('/signin?popup=1')  (in the click handler)
listen: BroadcastChannel('app-auth'), 'storage'
                                               sign-in, second step -> host-only __Host- session cookie
                                               new BroadcastChannel('app-auth').postMessage({ signedIn: true })
                                               (optional: opener?.postMessage(..., appOrigin))
                                               window.close(); if refused: "You're signed in. Close this tab."
on message -> location.reload()
(no message after a while -> "Finished? Reload")
```

The frame and the popup share the app's origin. When the host is on the same site, they also share a storage
partition and the `SameSite=Lax` session cookie. That's why the channel and the reload both work.
