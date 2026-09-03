# Rollback

> **🌐 Language / Idioma:** [English](#) · [Español](./Rollback-es)

This page covers how to uninstall, downgrade, or revert a change in **create-lumen**.

### Uninstall the global CLI

If you installed `create-lumen` globally with `npm link` or `npm install -g`:

```bash
npm uninstall -g create-lumen
```

If you used `npm link`, remove the symlink as well:

```bash
# from the scaffolder repository folder
npm unlink -g create-lumen
```

### Remove a generated project

Just delete the generated folder:

```bash
rm -rf my-app
```

Because each project is self-contained, there is nothing else to clean up.

### Use a previous version

To generate a project with an older published version, you can target it explicitly:

```bash
npm create lumen@<version> my-app
# example:
npm create lumen@1.1.4 my-app
```

Available published tags are listed on the [releases page](https://github.com/Its-JrDev/create-lumen/releases).

### Revert local changes in the scaffolder repository

If you contribute to the scaffolder and want to discard local changes on a branch:

```bash
git checkout main
git reset --hard origin/main
```

> ⚠️ `git reset --hard` permanently discards uncommitted local changes. Use with care.

---

⬅️ [Branches](./Branches) · **Rollback** · [Report Bugs](./Report-Bugs) ➡️
