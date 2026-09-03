# Branches

> **🌐 Language / Idioma:** [English](#) · [Español](./Branches-es)

This page explains the branches of the [`create-lumen`](https://github.com/Its-JrDev/create-lumen) repository.

### `main` — stable

The default branch. It is always stable and releasable. This is what most users install from. `main` only receives **fixes**, not new features.

### `release/vX.Y.Z` — releases and features

Each next release is prepared on its own branch, e.g. `release/v1.2.0`. **New features** start from a release branch. Once the release is finalized it is merged into `main` and a tag is published.

| Branch | Purpose |
|---|---|
| `main` | Stable, always releasable. Receives fixes. |
| `release/vX.Y.Z` | Release preparation and the source of new features. |

### Where changes go

- **New features** → a release branch (`release/vX.Y.Z`).
- **Bug fixes** → can go directly to `main`.

> Report bugs and request features via [GitHub Issues](https://github.com/Its-JrDev/create-lumen/issues) — see [Report Bugs](./Report-Bugs) and [Feature Requests](./Feature-Requests).

---

⬅️ [Usage](./Usage) · **Branches** · [Rollback](./Rollback) ➡️
