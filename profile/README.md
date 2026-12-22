## Open source game backend tools for [s&box](https://sbox.game)

**[s&box Network Storage](https://sboxns.com)** is a self-hosted backend for s&box games: saves,
inventories, purchases, rewards, leaderboards and server-side rules your players cannot fake.
One binary, SQLite or PostgreSQL, no signup, no mandatory telemetry.

```sh
curl -fsSL https://github.com/sbox-cool/sbox-network-storage-server/releases/latest/download/install.sh \
  | sudo env SBOX_NS_PROJECT="My Game" SBOX_NS_TUNNEL=1 sh
```

| Repository | What it is |
| --- | --- |
| [sbox-network-storage-server](https://github.com/sbox-cool/sbox-network-storage-server) | The server and `sbox-ns` CLI. .NET, AGPL-3.0 |
| [sbox-network-storage](https://github.com/sbox-cool/sbox-network-storage) | Client library and editor Sync Tool. [Install guide](https://github.com/sbox-cool/sbox-network-storage/blob/main/docs/getting-started.md#install). MIT |
| [sbox-ns-js](https://github.com/sbox-cool/sbox-ns-js) | JS/TS SDK for building custom backends (in development) |
| [sboxns.com](https://github.com/sbox-cool/sboxns.com) | Website and docs |
| [basic-chat-networking-for-s-box](https://github.com/sbox-cool/basic-chat-networking-for-s-box) | Example game: chat box backed by Network Storage |

**Get involved:** [Docs](https://sboxns.com/docs/) · [Discord](https://sboxns.com/discord-invite) ·
[Good first issues](https://github.com/search?q=org%3Asbox-cool+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues) ·
[Help wanted](https://github.com/search?q=org%3Asbox-cool+is%3Aissue+is%3Aopen+label%3A%22help+wanted%22&type=issues)

If Network Storage is useful for your game, a star on the
[server repo](https://github.com/sbox-cool/sbox-network-storage-server) helps other s&box developers find it.
