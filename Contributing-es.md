# Contribuir

> **🌐 Idioma / Language:** [Español](#) | [English](./Contributing)

Gracias por contribuir a **create-lumen**.

### Flujo sugerido

1. Crea una rama.
2. Mantén los cambios enfocados.
3. Ejecuta las pruebas antes de abrir un PR.
4. Abre el PR con contexto claro.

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
