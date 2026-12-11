# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es este repo

panel-volver es **una sola página**: todo vive en `index.html` (~8.000 líneas: HTML + Tailwind + JS). No hay `package.json`, build, linter ni tests.

- **Correr:** abrir `index.html` en el navegador (o servirlo con cualquier servidor estático, p. ej. `npx serve .`). Algunas funciones (dictado por voz, fetch a Apps Script) andan mejor servidas por `http://localhost` que con `file://`.
- **Probar:** a mano en el navegador. La app trae **datos demo** (pacientes con "(Ejemplo)" en el nombre) para probar sin datos reales.
- `.env.local` existe pero está ignorado por git y la app no lo lee: no abrirlo.

## Dependencias externas (todas por CDN / API, sin instalar nada)

- Tailwind por `cdn.tailwindcss.com`, configurado en el primer `<script>` del `<head>` (paleta `clinic`: bg `#0B0F15`, card `#131A24`, cyan `#38BDF8`, gold `#FBBF24`). Fuente Inter de Google Fonts.
- **Gemini** (`generativelanguage.googleapis.com`): genera los mensajes y análisis. La API key y el modelo los carga el usuario en la pantalla "IA y Nube" y quedan en `localStorage`. Si no hay key o falla, se usan **plantillas locales** como fallback (`usedAi: false`).
- **Google Apps Script** como backend opcional (Sheets + Drive + Calendar). La URL `/exec` también se configura en la app.
- WhatsApp: solo links `https://api.whatsapp.com/send?phone=...&text=...` (no hay API de envío).

## Arquitectura (el JS principal)

Todo está en un IIFE en el segundo `<script>`, dividido en secciones numeradas con comentarios `// N. TÍTULO`. Para ubicarse, buscar esos encabezados:

1. Constantes y estado global (variables `let` sueltas por pantalla/modal: nueva sesión, expediente, mapa corporal, etc.)
2. `APPS_SCRIPT_TEMPLATE`: el **código del backend de Google Apps Script guardado como array de strings**. El usuario lo copia y lo pega en su planilla. Si cambiás campos que se sincronizan, hay que actualizar también este template (lee/escribe por nombre de columna para ser retrocompatible).
3. Utilidades (config, fechas, normalizadores, WhatsApp, `buildSemaforoLink`)
4. IndexedDB (`VolverPanelClinicDB`, stores `patients`, `sessions`, `media`). **Es la fuente de verdad local**; los arrays globales `patients` y `sessions` son copias en memoria.
5. Plantillas locales + Gemini (modo 1: mensajes post-sesión; modo 2: análisis del semáforo; síntesis histórica)
6. Sincronización con Sheets: `postToAppsScript` (POST `text/plain` para evitar preflight CORS, con fallback `no-cors`) y `pullFromCloud` (GET + merge con lo local)
7. Multimedia (fotos comprimidas, video, PDF como dataURL en el store `media`) y dictado por voz (Web Speech API)
8. Vista "Hoy": colas de seguimiento por día (Día 0, Día 3 semáforo, Día 6 plan B, reactivación 30d+)
9. Nueva sesión (etapa 1: ingreso) → luego se "cierra" la sesión en un modal (etapa 2: dolor después, mensajes)
10. Pacientes y expediente clínico
11. Análisis del semáforo (parseo de la respuesta del paciente + regla de upgrade a ozono)
12. Navegación, configuración, backup JSON (exportar/importar) y datos demo
13. Eventos globales e inicialización

## Conexión con las otras apps de Volver

- **Semáforo del dolor:** el panel solo arma el link (`config.semaforoUrl` + `?n=<nombre>&z=<zona>`, sin tildes) y lo manda por WhatsApp. La respuesta del paciente se pega en el panel y se analiza en la sección 11. No hay API entre las dos apps.
- **Pasaporte de recuperación:** está **embebido** en el panel, no se conecta al repo `pasaporte-de-recuperacion`. Se dibuja en un `<canvas>` 1080×1350 (`renderEmbeddedPassport`) con el premio configurable (`rewardText`, presets en `PASSPORT_REWARD_PRESETS`), que se guarda en la sesión y se sincroniza a Sheets como `premiopasaporte`.

## Al editar

- El archivo es enorme (~550 KB): leer por rangos con offset/limit y usar grep sobre los encabezados de sección o nombres de función, nunca leerlo entero.
- Claves de `localStorage` versionadas (`volver_panel_config_v1`, `volver_demo_dismissed_v1`). Si cambia la estructura de la DB, subir `DB_VERSION` y manejar la migración en `onupgradeneeded`.
- Los datos guardados pueden venir de versiones viejas o de Sheets: pasar siempre por los normalizadores (`normalizePatient`, etc.) en lugar de asumir campos.
