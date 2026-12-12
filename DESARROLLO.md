# DESARROLLO — Softr Launcher

> Se carga solo en cada chat (lo importa `CLAUDE.md`). Corto y solo lo vigente.
> Historial: `CHANGELOG.md` (y las Releases de GitHub).

## 1. Ficha rápida
| Campo | Valor |
|---|---|
| App | Softr.io Apps Launcher (catálogo web de apps de Softr) |
| Repo | luchorcompartidos/softrapps |
| URL publicada | https://luchorcompartidos.github.io/softrapps/ |
| Tipo | Web HTML (`index.html`; `index_Alt-old.html` es una versión vieja que se guarda) |
| Estado | Idea / prototipo |
| Última versión (Release) | v0.2.0 — 2026-12-12 |
| Se conecta con | Google Sheets (planilla fuente del catálogo), Softr.io |
| Dispositivos viejos (Android 5/6) | No aplica (sin APK) |
| Guías del repo home que aplican | ESTANDAR-VERSIONES.md; de GUIA-TECNICA.md, solo la sección del tema |

## 2. Etapa actual
**Estándar de versiones** — bloque de versión nuevo aplicado (v0.2.0).

## 3. Pendientes (en orden: el primero es la próxima tarea)
1. Prueba del usuario de v0.2.0 — listo cuando: con la app abierta, al salir una Release nueva aparece el aviso, y al abrirla después carga sola la última.
2. Definir con el usuario la próxima etapa de la app.

## 4. Decisiones vigentes
- 2026-12-12 Bloque de versión de `plantilla/version-bloque.html` tal cual (`LOG_FN` vacío): sin `.js`/`.css` aparte ni service worker, no hace falta `?v=`.

## 5. Datos técnicos de esta app
- Archivos principales: `index.html` (lista los registros de la planilla fuente; bloque de versión al final).
- Configuración: planilla fuente en Google Drive (link en `README.md`).
- Cómo se publica: push a main → GitHub Pages; `release.yml` crea la Release.
- Cómo se prueba: navegador o Chrome headless (Playwright) con `python3 -m http.server`.
- Releases: según `ESTANDAR-VERSIONES.md` del repo home (`[major]` / `[minor]` / `[patch]` / `[skip release]` en el commit).
