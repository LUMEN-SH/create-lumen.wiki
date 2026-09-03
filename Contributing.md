# Contributing

> **🌐 Language / Idioma:** [English](#) | [Español](./Contributing-es)

Thanks for contributing to **create-lumen**.

### Suggested flow

1. Create a branch.
2. Keep changes focused.
3. Run tests before opening a PR.
4. Open the PR with clear context.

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
