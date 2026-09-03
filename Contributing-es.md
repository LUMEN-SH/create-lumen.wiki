# Contribuir

> **🌐 Idioma / Language:** [Español](#) · [English](./Contributing)

Gracias por contribuir a **create-lumen**.

### Formas de contribuir

- **Reportar un error** → [Reportar errores](./Report-Bugs-es)
- **Solicitar una función** → [Solicitudes de funciones](./Feature-Requests-es)
- **Enviar feedback** → [Feedback](./Feedback-es)
- **Contribuir código** → sigue el flujo siguiente.

### Flujo sugerido

1. Identifica la rama objetivo:
   - **Función nueva** → rama desde `release/vX.Y.Z`.
   - **Corrección de errores** → rama desde `main`.
2. Mantén los cambios enfocados en una sola cuestión.
3. Ejecuta las pruebas antes de abrir un PR.
4. Abre el PR con contexto claro y referencia el issue relacionado.

### Desarrollo local

```bash
npm install
node bin/cli.js
```

### Pruebas

```bash
npm test
```

Verificaciones adicionales opcionales:

```bash
node --import ./register.js tests/smoke/install.mjs
node --import ./register.js tests/e2e/exhaustive.mjs
```

> TODO: agregar la política oficial de ramas, commits y revisión una vez que el equipo la defina.

---

⬅️ [FAQ](./FAQ-es) · **Contribuir**
