# Dock protocol

**How an app docks into a host so the two feel like one product.** Part of [OwnWaters](https://github.com/joshlove007/OwnWaters).

A docked app opens inside the host (HomePort is the first host), but its sections sit in the host's top bar, it follows
the host's light or dark mode, its badges and search results show up in the host, and its cards can appear inside the
host's own pages (account, users). It stays a separate site: the host can't read it, and it can't read the host.

## The spec

- [protocol.md](protocol.md): the Dock protocol, wire version 1, revision 1.8.0.
- [dock-app.schema.json](dock-app.schema.json): the JSON schema for an app's `/.well-known/dock-app.json` manifest.
- [example-dock-app.json](example-dock-app.json): an example manifest.

This is the canonical copy. It moved here unchanged from HomePort's `docs/dock/` once revision 1.2.0 merged
([HomePort #187](https://github.com/joshlove007/HomePort/pull/187)). Planned here: tagged releases, the `dock.js`
helper, a static test host and a conformance suite.

Revision 1.3.0 adds per-host full-app framing (opt-in by the app's admin) and optional `dock:welcome` hints for
returning a top-level app visit to its docked host tab. Pairing approval stays top-level; third-party sign-in does
too only when the provider refuses framing. The manifest format and wire version do not change.

Revision 1.4.0 adds the `admin.group` surface and an optional manifest `manage` object, so a host's admin pages can link to the app's own user, group and new-object pages. The manifest format and wire version do not change.

Revision 1.5.0 adds the `changes` hint, and 1.6.0 lets framed step-up follow the app's own setting. Revision 1.7.0 adds
two optional pairing parameters: a wish that everything works inside the host, which the app's admin decides, and the
docked tab's path. Older hosts and apps pair as before.

Revision 1.8.0 adds `dock:dialog`, a surface's hint that a box is open so the host can dim its own buttons, and lets
a framing change that only tightens follow the app's own step-up setting.

## Implementations

| Role | Project |
|---|---|
| Host | [HomePort](https://github.com/joshlove007/HomePort) |
| App | [SHIP](https://github.com/joshlove007/SHIP); [Rigging](https://github.com/joshlove007/Rigging) from 1.2.0 |

## Licence

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
