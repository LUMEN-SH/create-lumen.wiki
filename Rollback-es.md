# Rollback

> **🌐 Idioma / Language:** [Español](#) · [English](./Rollback)

Esta página cubre cómo desinstalar, degradar de versión o revertir un cambio en **create-lumen**.

### Desinstalar el CLI global

Si instalaste `create-lumen` globalmente con `npm link` o `npm install -g`:

```bash
npm uninstall -g create-lumen
```

Si usaste `npm link`, elimina también el enlace simbólico:

```bash
# desde la carpeta del repositorio del scaffolder
npm unlink -g create-lumen
```

### Eliminar un proyecto generado

Simplemente borra la carpeta generada:

```bash
rm -rf mi-app
```

Como cada proyecto es autocontenido, no hay nada más que limpiar.

### Usar una versión anterior

Para generar un proyecto con una versión publicada anterior, puedes apuntar a ella explícitamente:

```bash
npm create lumen@<version> mi-app
# ejemplo:
npm create lumen@1.1.4 mi-app
```

Las etiquetas publicadas disponibles figuran en la [página de releases](https://github.com/Its-JrDev/create-lumen/releases).

### Revertir cambios locales en el repositorio del scaffolder

Si contribuyes al scaffolder y quieres descartar cambios locales en una rama:

```bash
git checkout main
git reset --hard origin/main
```

> ⚠️ `git reset --hard` descarta permanentemente los cambios locales sin confirmar. Úsalo con cuidado.

---

⬅️ [Ramas](./Branches-es) · **Rollback** · [Reportar errores](./Report-Bugs-es) ➡️
