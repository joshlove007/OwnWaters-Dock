# Dock protocol

**How an app docks into a host so the two feel like one product.** Part of [OwnWaters](https://github.com/joshlove007/OwnWaters).

A docked app opens inside the host (HomePort is the first host), but its sections sit in the host's top bar, it follows
the host's light or dark mode, its badges and search results show up in the host, and its cards can appear inside the
host's own pages (account, users). It stays a separate site: the host can't read it, and it can't read the host.

## Where the spec is today

The canonical text is still in HomePort's [`docs/dock/`](https://github.com/joshlove007/HomePort/tree/main/docs/dock)
(wire version 1, revision 1.1.0), with an identical copy in SHIP. Revision 1.2.0 (docking an app that sits behind the
host's own gate) is being drafted there. Once it's merged, the whole folder moves here unchanged, and the copies in
HomePort and SHIP become links to this repo.

## Implementations

| Role | Project |
|---|---|
| Host | [HomePort](https://github.com/joshlove007/HomePort) |
| App | [SHIP](https://github.com/joshlove007/SHIP); [Rigging](https://github.com/joshlove007/Rigging) from 1.2.0 |

## Licence

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
