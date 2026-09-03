# Contributing

> **🌐 Language / Idioma:** [English](#) · [Español](./Contributing-es)

Thanks for contributing to **create-lumen**.

### Ways to contribute

- **Report a bug** → [Report Bugs](./Report-Bugs)
- **Request a feature** → [Feature Requests](./Feature-Requests)
- **Send feedback** → [Feedback](./Feedback)
- **Contribute code** → follow the flow below.

### Suggested flow

1. Identify the target branch:
   - **New feature** → branch from `release/vX.Y.Z`.
   - **Bug fix** → branch from `main`.
2. Keep changes focused on a single concern.
3. Run the tests before opening a PR.
4. Open the PR with clear context and reference any related issue.

### Local development

```bash
npm install
node bin/cli.js
```

### Tests

```bash
npm test
```

Optional extra checks:

```bash
node --import ./register.js tests/smoke/install.mjs
node --import ./register.js tests/e2e/exhaustive.mjs
```

> TODO: add official branch, commit, and review policy once the team defines one.

---

⬅️ [FAQ](./FAQ) · **Contributing**
