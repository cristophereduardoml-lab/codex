# Auditoría de GitHub — cuenta `cristophereduardoml-lab`

**Fecha:** 2026-05-31
**Objetivo del usuario:** "Nunca he utilizado GitHub, quiero que sea privado."

---

## Resumen ejecutivo

Tu cuenta es nueva y casi no tiene actividad, así que la superficie de riesgo es
muy pequeña. El **único punto importante** es que tu repositorio `codex` está
**público** y tú quieres que todo sea **privado**.

| Punto | Estado | Acción |
|-------|--------|--------|
| Repo `codex` visibilidad | 🔴 Público | Cambiar a privado (manual, ver abajo) |
| Repo `codex` contenido | 🟢 Vacío | Sin código expuesto = no hay fugas |
| Repo `codex-test` visibilidad | 🟢 Privado | Ninguna, ya está bien |
| Autenticación en dos pasos (2FA) | ⚠️ Sin verificar | Activar 2FA (muy recomendado) |
| Colaboradores externos | 🟢 Ninguno | Ninguna |

---

## Hallazgos detallados

### 1. El repositorio `codex` es público (prioridad alta)
- URL: https://github.com/cristophereduardoml-lab/codex
- Visibilidad actual: **público** → cualquiera en internet puede verlo.
- Buena noticia: el repo está **vacío** (sin commits ni archivos), así que
  ahora mismo no hay nada sensible expuesto.
- Recomendación: cambiarlo a **privado** antes de subir cualquier código.

### 2. El repositorio `codex-test` ya es privado (correcto)
- Es privado, tiene contenido y 1 issue abierto. No requiere acción de privacidad.

### 3. Autenticación en dos pasos (2FA)
- No se pudo verificar desde aquí. Si aún no la tienes activada, es la medida de
  seguridad más importante para proteger tu cuenta.

### 4. Higiene general
- 0 colaboradores externos, 0 seguidores: superficie de ataque mínima. Bien.
- Recomendado a futuro: añadir `README.md`, `.gitignore` y `LICENSE` a tus repos,
  y nunca subir contraseñas, tokens ni claves dentro del código.

---

## Cómo poner `codex` en privado (pasos manuales)

1. Entra a https://github.com/cristophereduardoml-lab/codex/settings
2. Baja hasta la sección **"Danger Zone"** (zona de peligro), al final.
3. Haz clic en **"Change visibility"** → **"Make private"**.
4. Confirma escribiendo el nombre del repo cuando te lo pida.

## Cómo activar el 2FA

1. Entra a https://github.com/settings/security
2. En **"Two-factor authentication"** haz clic en **"Enable two-factor authentication"**.
3. Sigue los pasos con una app como Google Authenticator, Authy o similar.
4. **Guarda los códigos de recuperación** en un lugar seguro.

## Consejo extra: repos privados por defecto

Para que tus próximos repos nazcan privados:
1. https://github.com/settings/repositories
2. En **"Repository default visibility"** elige **Private**.
