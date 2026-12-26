# arta-node

Architecture and design specifications for a proposed Arta Blockchain node client.

## Status

📐 **Architecture stage (no released code).** This repository contains design documents and specifications only; no node client source is published yet, and no implementation timeline is committed. Contents are subject to change.

## Planned Architecture

The Arta node is designed around the following components:

| Component | Responsibility |
|---|---|
| P2P layer | Peer discovery, block/transaction propagation |
| Consensus module | Block validation and finality |
| State database | Account balances, contract state |
| RPC/API server | JSON-RPC interface for wallets and dApps |
| Smart contract runtime | Planned execution environment; compatibility target under internal review |

See [`docs/architecture.md`](./docs/architecture.md) for details.

## Related Repositories

- [arta-core](https://github.com/artablok/arta-core) — ecosystem overview and specifications
- [arta-sdk](https://github.com/artablok/arta-sdk) — client SDK

## Contributing

This project is in early-stage development. Issues and design discussions are welcome via the
[Issues](https://github.com/artablok/arta-node/issues) tab.

## License

MIT
