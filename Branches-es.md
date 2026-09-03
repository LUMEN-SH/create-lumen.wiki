# Ramas

> **🌐 Idioma / Language:** [Español](#) · [English](./Branches)

Esta página explica las ramas del repositorio [`create-lumen`](https://github.com/Its-JrDev/create-lumen).

### `main` — estable

La rama por defecto. Siempre es estable y publicable. Es de donde instala la mayoría de los usuarios. `main` solo recibe **fixes**, no funciones nuevas.

### `release/vX.Y.Z` — releases y funciones

Cada próxima release se prepara en su propia rama, p. ej. `release/v1.2.0`. **Las funciones nuevas** parten de una rama de release. Una vez finalizada la release, se fusiona en `main` y se publica la etiqueta correspondiente.

| Rama | Propósito |
|---|---|
| `main` | Estable, siempre publicable. Recibe fixes. |
| `release/vX.Y.Z` | Preparación de la release y origen de las funciones nuevas. |

### Dónde van los cambios

- **Funciones nuevas** → una rama de release (`release/vX.Y.Z`).
- **Correcciones de errores** → pueden ir directamente a `main`.

> Reporta errores y solicita funciones vía [GitHub Issues](https://github.com/Its-JrDev/create-lumen/issues) — consulta [Reportar errores](./Report-Bugs-es) y [Solicitudes de funciones](./Feature-Requests-es).

---

⬅️ [Uso](./Usage-es) · **Ramas** · [Rollback](./Rollback-es) ➡️
