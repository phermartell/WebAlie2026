# Protocolo Estándar de Mantenimiento de Seguridad — Proyectos Next.js (Alié Digital)

Este protocolo estandariza la respuesta ante vulnerabilidades de dependencias y los controles preventivos continuos para aplicaciones Next.js de Alié Digital desplegadas desde `main` con implementación automática.

---

## 1. Principios operativos

1. **Mantenimiento aislado:** toda intervención de seguridad se ejecuta en una rama y worktree dedicado desde `main` actualizado, sin mezclar código de producto, refactorizaciones ni actualizaciones mayores no autorizadas.
2. **Respaldos previos (`AGENTS.md`):** crear copias `.bak` antes de modificar archivos críticos (`package.json`, `package-lock.json`), conservándolas hasta confirmar el despliegue final y eliminándolas únicamente tras la aceptación.
3. **Paridad de entorno:** reproducir localmente la versión exacta de Node.js y npm configurada en producción (p. ej. `Node.js 22.x` y `npm 10.9.9`).
4. **Sin auto-merge:** cuando `main` dispara despliegues automáticos a producción, ningún bot ni workflow debe fusionar cambios sin revisión humana.

---

## 2. Flujo de atención a vulnerabilidades (SEG-00 a SEG-04)

1. **SEG-00 — Diagnóstico:** confirmar commit en `origin/main` y en el panel de producción, verificar Node/npm de producción, ejecutar `npm audit --json` y `npm audit --omit=dev --json`, inspeccionar árbol (`npm ls`, `npm explain`) y contrastar avisos por repositorio (p. ej. GitHub Security Advisories cuando aún no aparecen en `npm audit`).
2. **SEG-01 — Framework principal (`next` y `eslint-config-next`):** actualizar al patch mínimo seguro estable en la misma línea mayor preservando React, compiler configurado (Webpack) y configuración de `next.config.*`.
3. **SEG-02 — Dependencias transitivas:** priorizar actualizaciones compatibles en `package-lock.json` (`npm update <pkg>`) sin promover dependencias transitivas a directas; usar `overrides` únicamente cuando sea necesario y preservar líneas mayores distintas cuando corresponda (p. ej. `semver` 6.x y 7.x, o `minimatch` 3.x vs 11.x).
4. **SEG-03 — Pruebas y regresión:** validar `npm ci`, `npm ls`, `npx tsc --noEmit`, `npm run lint` (comparado contra línea base identificable), `npm run build`, `npm audit`, pruebas funcionales, SEO, integración con CMS/APIs mediante rechazos controlados (sin leads falsos, analítica ni cargos) y verificación visual.
5. **SEG-04 — Despliegue controlado:** abrir PR hacia `main`, verificar CI en verde, confirmar despliegue automático y logs de ejecución, re-auditar `main` y mantener el procedimiento de reversión inmediato (rollback en panel de hosting y `git revert -m 1 <merge-sha>`).

---

## 3. Controles preventivos reutilizables en GitHub

### A. Dependabot (solo alertas y parches de seguridad)
* Activar **Dependabot Alerts** y **Dependabot Security Updates** en `Settings > Code security`.
* No activar auto-merge y evitar actualizaciones periódicas masivas salvo necesidad explícita.

### B. CI obligatorio para Pull Requests hacia `main`
Replicar `.github/workflows/ci-nextjs.yml` junto con `.github/security/eslint-baseline.json` (si el proyecto arrastra deuda previa de ESLint):
* `Node.js 22` + `npm ci`
* `npx tsc --noEmit`
* `npm run build`
* `npm audit --omit=dev --audit-level=high` (bloqueante) + reporte transparente de `npm audit --json`
* Comparación de ESLint contra línea base identificable por firma `(archivo, regla, severidad, mensaje)` para reportar la deuda existente sin ocultarla y bloquear únicamente errores nuevos.

### C. Auditoría semanal automática
Replicar `.github/workflows/security-audit.yml`:
* `schedule` semanal (`0 14 * * 1`, lunes 08:00 CST) + `workflow_dispatch`.
* Node.js 22, sin compilación innecesaria, sin commits automáticos y sin despliegues.
* Falla únicamente ante vulnerabilidades `high` o `critical` en dependencias de producción (`--omit=dev`), generando resumen por gravedad en GitHub Actions.

### D. Protección de rama `main` (repositorio individual / equipo pequeño)
* Requerir Pull Request antes de fusionar (`required_approving_review_count: 0` si opera un solo administrador).
* Requerir las comprobaciones de CI de PR (`Build, TypeScript & Dependency Audit` y `ESLint New Error Gate`).
* Bloquear `force push` y eliminación de la rama (`allow_force_pushes: false`, `allow_deletions: false`).
* Mantener `enforce_admins: false` y sin `auto-merge` para permitir al propietario ejecutar procedimientos de recuperación autorizados cuando sea indispensable.
