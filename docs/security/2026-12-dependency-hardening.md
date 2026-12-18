# Registro de Cierre — Mantenimiento de Seguridad (Diciembre 2026)

- **Fecha de cierre:** 2026-12-18
- **Sitio / Repositorio:** `aliedigital.com` — `phermartell/WebAlie2026`
- **Infraestructura de producción:** Hostinger (`Node.js 22.x`, `npm 10.9.9`, Next.js con compilador Webpack, WordPress en `wp.aliedigital.com`)
- **Commit base en `main`:** `f8bd7bf` (`f8bd7bf9d997c9059e4564b2c681c1d1a0512033`)
- **Rama y commit de seguridad:** `security/dependency-hardening-2026-12` → `fe9f37d129941b91c02d110429d85fdb418e46b0`
- **Pull Request #9:** https://github.com/phermartell/WebAlie2026/pull/9 (`Security: December 2026 dependency updates`)
- **Commit final en `main`:** `c309c688404d3de276b436681887c883bd3b1cce` (`c309c68`)
- **Despliegue de producción en Hostinger:** ID `01a28b18-30a5-7dce-8fb1-afad0a23f3db` (`Actual`, completado el `2026-12-18 15:41`, duración `2m 16s`)

---

## 1. Versiones anteriores y actuales

| Dependencia | Tipo | Versión anterior | Versión actual | Mecanismo |
|---|---|---|---|---|
| `next` | Directa (prod) | `16.4.6` | `16.5.3` | `package.json` + `package-lock.json` |
| `eslint-config-next` | Directa (dev) | `^16.4.6` | `16.5.3` | `package.json` + `package-lock.json` |
| `cross-spawn` | Transitiva (prod/dev) | `7.0.6` | `7.1.2` | Resolución en `package-lock.json` |
| `protobufjs` | Transitiva (prod) | `7.6.5` | `7.6.6` | Resolución en `package-lock.json` |
| `js-yaml` | Transitiva (dev) | `4.3.2` | `4.3.3` | `overrides.js-yaml` |
| `flatted` | Transitiva (dev) | `3.4.2` | `3.6.1` | Resolución en `package-lock.json` |
| `semver` (6.x) | Transitiva (dev) | `6.3.1` | `6.3.2` | Resolución independiente 6.x |
| `semver` (7.x) | Transitiva (dev/prod) | `7.8.5` | `7.8.6` | Resolución independiente 7.x |
| `minimatch` (11.x) | Transitiva (dev) | `11.0.8` | `11.0.18` | `overrides.@typescript-eslint/typescript-estree.minimatch` (`^11.0.14`) |

> Se preservaron sin cambios `react` (`19.2.8`), `react-dom` (`19.2.8`), `sharp` raíz (`0.35.5`), `three` (`0.185.1`), `tailwindcss` (`4.3.3`) y `minimatch@3.1.5` en raíz. No se modificó el código fuente del sitio.

---

## 2. Inventario de vulnerabilidades corregidas

* **Next.js (`16.5.3`, mínimo parcheado `16.5.2`):**
  * `GHSA-7v27-pfr2-q832` (High — DoS en Image Optimization self-hosted)
  * `GHSA-8887-pcm3-cj28` (High — DoS en Image Optimization vía TIFF)
  * `GHSA-88fg-wmqf-r2vf` (High — DoS en manejo automático `HEAD` de Route Handlers)
  * `GHSA-rq6j-fh97-5944` (High — Exposición de artefactos/llaves vía `distDir`)
  * `GHSA-4f2j-f7g9-g3gf` (High — Divulgación de credenciales vía cadenas de redirección en Server Actions)
  * `GHSA-ccxq-p9j9-rxm5` (Moderate — Turbopack font fetching)
  * `GHSA-v3w4-h9c5-whmh` (Moderate — Bypass de autorización en middleware por query params duplicados)
  * `GHSA-v7pf-f7p7-pj9g` (Moderate — XSS vía prefetch cross-origin)
* **`cross-spawn` (`7.1.2`):** `CVE-2026-137199` (`GHSA-ghv9-86vm-4v8m`, Critical), `CVE-2026-137198` (`GHSA-m6qr-m48x-3xhh`, High/Medium), `CVE-2026-137197` (`GHSA-w3gc-668g-rf8f`, High).
* **`protobufjs` (`7.6.6`):** `CVE-2026-137194` (`GHSA-vr58-973w-rrxh`, Moderate), `CVE-2026-137193` (`GHSA-85hq-9rm8-3w8q`, Low).
* **`js-yaml` (`4.3.3`):** `GHSA-2xrw-5p2q-h55j` (High).
* **`flatted` (`3.6.1`):** `GHSA-362p-2g6x-jgj9` (High), `GHSA-rpvg-j7px-h4mj` (High), `GHSA-2pmx-fqfh-7m9p` (High).
* **`semver` (`6.3.2` y `7.8.6`):** `CVE-2026-137201` (`GHSA-rfgr-cjwv-66j6`, Moderate).
* **`minimatch` (`11.0.18`):** `CVE-2026-141514` (`GHSA-3924-r96c-gp9w`, Low) y avisos posteriores hasta `11.0.14` (`GHSA-2mvf-44v5-7m6v`, `GHSA-49wm-jrhm-7jr8`, `GHSA-x3pc-7mcg-p4r2`).

---

## 3. Resultados de pruebas y auditorías

### Entorno local aislado (Node.js `v22.23.3` / npm `10.9.9`)
* `npm ci`: exit `0` (`511` paquetes).
* `npm ls`: exit `0` (sin conflictos en dependencias objetivo).
* `npx tsc --noEmit`: exit `0` (`0` errores).
* `npm run lint`: exit `1` idéntico a la línea base (`19` errores, `17` advertencias preexistentes; `0` nuevos).
* `npm run build` (`next build --webpack`): exit `0`, `34` rutas estáticas, `1` ruta dinámica (`/blog/[slug]`), `9` redirecciones preservadas; probado también contra `https://wp.aliedigital.com` (solo lectura).
* `npm audit --json` y `npm audit --omit=dev --json`: **`0` vulnerabilidades** (línea base previa: `4` totales, `2` en producción).

### Despliegue y validación en producción (`https://aliedigital.com`)
* **Hostinger build (`01a28b18-30a5-7dce-8fb1-afad0a23f3db`):** `npm install` (`516` paquetes, `0` vulnerabilidades), `next build --webpack` con `Next.js 16.5.3` (`34/34` páginas estáticas en `2.4s`), publicado y reiniciado (`1.2s`).
* **Runtime logs de Hostinger:** `▲ Next.js 16.5.3`, `Problemas: 0`, `Errores: 0`.
* **Escáner de vulnerabilidades de Hostinger (`Node.js`):** `No se encontraron vulnerabilidades` (`Escaneado el 2026-12-18 15:41`).
* **Verificación en producción (`https://aliedigital.com`):** `10/10` rutas clave HTTP `200`, `0` errores de consola, `0` respuestas `>= 400`, imágenes remotas de WordPress optimizadas vía `/_next/image` (`HTTP 200`), `robots.txt` y `sitemap.xml` (`44` URLs) correctos, redirecciones `308` activas, y rechazos tempranos controlados en `/api/lead` y `/api/tts` (`HTTP 400`, sin generar prospectos ni cargos en Google Cloud).

---

## 4. Procedimiento de reversión

1. **Inmediato desde Hostinger hPanel:** en *Despliegues* de `aliedigital.com`, utilizar **Retroceder** sobre el despliegue previo estable `01a28ac4-21ef-7e00-9379-cde9e01c68cc` (`f8bd7bf9`, `2026-12-18 14:07:19`) o `01a2193d-91a7-7010-b11a-f35a80be236c` (`f8bd7bf9`, `2026-11-26 13:03:15`) y purgar caché de Cloudflare/LiteSpeed si aplica.
2. **Desde Git / GitHub:** revertir el commit de merge en `main` mediante `git revert -m 1 c309c688404d3de276b436681887c883bd3b1cce` para restaurar `f8bd7bf` vía implementación automática.

---

## 5. Validaciones pendientes

* Comprobación manual en **Safari de escritorio (macOS)** y **Safari en iPhone real** (áreas seguras y viewport-fit).
* Monitoreo natural / prueba controlada post-despliegue de envío completo en formularios (reCAPTCHA v3, HubSpot, Alié Core, Google Tag Manager) y síntesis real en `/api/tts` (Google Cloud Text-to-Speech / Storage).

---

## 6. Backlog de mejoras independientes

1. **Auditoría y endurecimiento de `/api/tts`** (`src/app/api/tts/route.ts`): rate limiting, validación de origen/autenticación, límites de longitud y validación de `slug` para proteger cuota y facturación de Google Cloud.
2. **Saneamiento de deuda técnica de ESLint**: resolver los `19` errores y `17` advertencias preexistentes documentados en `.github/security/eslint-baseline.json`.
3. **Revisión de `images.remotePatterns` (`next.config.mjs`)**: acotar `http://alie2026.local/**` solo a desarrollo y revisar el comodín `https://*.gravatar.com/**`.
4. **Reparación local de Node.js 22 en macOS**: restaurar el enlace de Homebrew `node@22` con `simdjson` (`libsimdjson.34.dylib`).
5. **Redirección heredada `/puebla/por-que-tu-negocio-en-puebla-necesita-una-pagina-web`**: verificar si su destino `/blog/por-que-tu-negocio-en-puebla-necesita-una-pagina-web` (`404` actual) debe publicarse en WordPress o redirigirse a `/blog`.
6. **Incidencias visuales menores preexistentes**: solapamiento del botón flotante `Chat` sobre `Aviso de privacidad` en `/` escritorio, logo fijo sobre breadcrumb en `/blog/[slug]`, typo `"stelares"` y solapamiento con badge `STANDBY` en `/blog` móvil, `8px` de holgura horizontal en `/` móvil simulado y `3` `<img>` con `src=""` en `/casos-de-exito`.
