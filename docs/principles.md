# Design principles

The rules below apply to every product in the AtmosBoost ecosystem. They
are constraints, not aspirations: a design that breaks one of them does
not ship.

## 1. One account

Every product is opened by the same AtmosBoost account. A user registers
once; products never keep separate credential stores, and a product can
rely on the account for identity instead of inventing its own. When a
product needs profile data, it reads the shared profile — with the
user's consent — rather than asking the same questions again.

## 2. Security first

Security work is sequenced before the functionality it protects. A
wallet does not move real funds before its security program is complete
and reviewed. An integration does not go live before its failure modes
are understood. This makes some releases slower; that is accepted.

## 3. Self-custody

Atmos Wallet is in development. The custody principles below are design requirements the product must meet before any release — they describe the target, not a shipped guarantee.

Where money or keys are involved, the design goal is that no single
service — including ours — can move a user's assets on its own. Services
act as coordinators and watchers. Signing authority stays with the user,
on the user's side, and large actions require an explicit action by the
user at the moment they happen.

## 4. Data belongs to the user

Records a user creates in a product are the user's records. A driver who
changes carriers keeps their history. A company that stops using a
product can export its data. Products are designed so that leaving is
possible without losing the past.

## 5. Fail safely, report honestly

Components are expected to break. When one does, it must stop in a safe
state, must not silently invent data, and must surface the problem to
the operator in plain language. A dashboard that shows a wrong "all
good" is worse than one that shows an honest error.

## 6. Small, observable services

The ecosystem is a set of small services with narrow responsibilities
rather than one monolith. Each service exposes its own health, keeps its
own logs, and can be restarted or replaced without taking the rest down.
Operational tooling (health checks, watchdogs, backups) is part of the
product, not an afterthought.

## 7. Local first where it matters

Sensitive work is processed as close to the user as the design allows.
Cloud services are used deliberately, per feature, with the data sent
limited to what that feature actually needs.
