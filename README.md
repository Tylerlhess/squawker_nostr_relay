# squawker-nostr-relay

Python Nostr relay with optional Squawker storage (Ravencoin + IPFS).

This is a fork of [nostr_relay](https://code.pobblelabs.org/fossil/nostr_relay) by Dave St.Germain. The import package name stays `nostr_relay`. The PyPI distribution name is `squawker-nostr-relay` so it does not collide with upstream `nostr-relay`.

## Install

```bash
pip install squawker-nostr-relay
```

## Run

```bash
squawker-nostr-relay serve
# or: nostr-relay serve
```

To change the database path and other settings, create a YAML config (see [`nostr_relay/config.yaml`](nostr_relay/config.yaml)) and run:

```bash
squawker-nostr-relay -c /path/to/config.yaml serve
```

Then add `ws://127.0.0.1:6969` to your relay list. Use TLS in production.

## Squawker / Ravencoin storage

Optional extras:

```bash
pip install 'squawker-nostr-relay[rvn]'
```

In the config, set the storage backend to `nostr_relay.storage.rvn.RVNStorage` and enable the Ravencoin / IPFS options. The default config ships with Squawker recording `active: false`.

## Features (from upstream)

* Stores data in LMDB, SQLite or Postgresql
* Scalable to thousands of concurrent clients
* Dynamic allow/deny lists
* Configurable garbage collector and event validators
* Full-text indexing
* NIP-05 identity provider support
* NIP-42 authentication
* Rate limiting
* NIPs: 1, 2, 5, 9, 11, 12, 15, 20, 26, 33, 40, 42, 50, 65

## Fork changes (1.13.1)

* SQLAlchemy 2.x async engines: `NullPool` for file/Postgres; `StaticPool` for SQLite `:memory:`
* Tests updated for the current aionostr key API
* PyPI package renamed to `squawker-nostr-relay`

## License

BSD 3-Clause. Copyright (c) 2022, Dave St.Germain. Fork maintained by Tyler Hess.

Upstream docs: https://code.pobblelabs.org/fossil/nostr_relay
