# AtmosBoost — Architecture

**One account. A connected ecosystem of products and services.**

AtmosBoost LLC builds software for trucking, trading and everyday work.
This repository describes how the ecosystem is put together: the products,
the principles behind them, and the rules every service in the ecosystem
follows. There is no product code here — this is the map, not the engine.

It started with trucks. Every product in the ecosystem grew out of real
work in the trucking industry, and the architecture reflects that: it is
built to be operated by a small team, to fail safely, and to keep user
data where it belongs — with the user.

## Ecosystem map

```mermaid
flowchart TD
    A["AtmosBoost Account<br/>one sign-in for everything"] --> D["Atmos Drive"]
    A --> S["StateDesk"]
    A --> T["Atmos Trader"]
    A --> W["Atmos Wallet"]
    A --> SE["Atmos Search"]
    A --> H["Dog Health"]
    AI["Atmos<br/>assistant inside the products"] -.-> D
    AI -.-> S
    AI -.-> T
    AI -.-> W
    AI -.-> H
```

One account opens every product. The products share context through the
account instead of each keeping its own copy of the user.

## Principles

- **One account** — a single identity and sign-in across all products.
- **Security first** — the security program ships before the features it
  protects, not after.
- **Self-custody** — for anything involving money, keys stay with the
  user. Our services coordinate; they do not take possession.
- **Data belongs to the user** — a driver's history is the driver's, even
  when the employer changes.
- **Fail safely** — when something breaks, the system stops in a safe
  state and says so, instead of guessing.

Details: [docs/principles.md](docs/principles.md) ·
Products: [docs/products.md](docs/products.md)

## Security

See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

## Links

- Website: [atmosboost.com](https://atmosboost.com)
- Contact: [atmosboost.com/contact](https://atmosboost.com/contact)

---

© 2026 AtmosBoost LLC. All rights reserved. See [LICENSE](LICENSE).
