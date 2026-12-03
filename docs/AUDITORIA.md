# Auditoría del código — NEXUS / Guía Marvel

> Proyecto: `marvel-nexus` v0.1.0 · Next.js (App Router) + TypeScript + Supabase
> Última revisión: 3 de diciembre de 2026 · Rama: `development`
> Auditoría original: 23 de septiembre de 2026 (`feature/documentandoCodigo`)

Este documento se ha **reordenado por impacto en la web**: primero lo que más mejora la
experiencia y la mantenibilidad, después la evolución de producto y, al final, el historial
de lo ya cerrado. Los identificadores (`H2`, `M2`, `P1-6`…) se conservan para no romper las
referencias de [`Roadmap.md`](../Roadmap.md).

Cómo leer el estado de cada ítem:

| Estado        | Significado                                                      |
| ------------- | ---------------------------------------------------------------- |
| 🔴 Pendiente  | No iniciado o solo diagnosticado.                                |
| 🟡 En curso   | Hay trabajo hecho, pero no cubre el alcance completo del ítem.   |
| 🟢 Resuelto   | Implementado, probado y documentado. Vive en §6 (historial).     |
| ✅ Verificado | Ya estaba hecho antes de planificarse; no requirió código nuevo. |

---

## 1. Resumen ejecutivo

NEXUS sigue siendo un proyecto **notablemente sano**: tipado estricto, arquitectura por capas,
spoilers fail-closed, RLS probada sobre Postgres real en memoria (PGlite) y una estrategia de
pruebas poco habitual en un proyecto fan.

Desde la primera auditoría se cerró la FASE 0 completa y casi toda la FASE 1. El código real
ha corregido además dos diagnósticos que estaban desactualizados: `movie_progress` ya guarda
slugs de títulos (no hacía falta `title_progress`) y `get_character_favorites()` ya devuelve el
agregado del ranking (no hacía falta una RPC nueva).

Lo que hoy separa a NEXUS de su mejor versión **no es corrección, es acabado**:

1. **CSS**: sigue habiendo una cascada global de 26 hojas por `@import`; el único módulo
   (`features/search/Search.module.css`) es un piloto de #13. Es el mayor lastre de
   mantenibilidad y el bloqueo del tema claro.
2. **Accesibilidad**: hay `skip-link`, `aria-*` y foco, pero no existe verificación automática
   de contraste (ni Lighthouse CI ni pa11y/axe).
3. **Búsqueda**: es 100 % cliente sobre un índice construido en build; escala mal con el
   catálogo y no aprovecha caché de servidor.
4. **Producto**: falta la sección "CONTINUAR / SIGUIENTE A VER", que es el mayor retorno de
   usuario con la base de progreso que ya existe.

Puntuación por áreas (1–10), revisada a fecha de hoy:

| Área                        | Nota | Comentario actual                                                                                        |
| --------------------------- | ---- | -------------------------------------------------------------------------------------------------------- |
| Arquitectura y organización | 9    | Capas `config / data / types / repositories / services / features / hooks` coherentes; `EditorialShell`. |
| Tipado y seguridad          | 9    | `strict: true`, validación en build, RLS fuerte probada en PGlite.                                       |
| Rendimiento                 | 8    | Páginas estáticas, `Image` optimizada, GSAP diferido; pesa el índice de búsqueda en cliente.             |
| SEO y accesibilidad         | 8    | Metadata, sitemap dinámico y JSON-LD muy buenos; falta contraste/foco verificado automáticamente.        |
| Mantenibilidad              | 6    | `@import` global y ~1.100 literales de color por tokenizar; un solo CSS Module de piloto.                |
| Estado y persistencia       | 9    | Stores con `useSyncExternalStore`, volcado de invitado y multi-dispositivo ya resueltos.                 |
| Testing                     | 9    | Contratos unit, migraciones sobre Postgres real en memoria y e2e con Supabase mockeado.                  |
| Seguridad de datos          | 9    | Consent Mode v2, sanitización de PII, proxy de imágenes con validación de hostname.                      |

---

## 2. Fortalezas (lo que no hay que tocar sin motivo)

1. **Separación de responsabilidades clara**: `repositories/` aísla el acceso a datos;
   `features/` encapsula UI por dominio; `config/`, `constants/` y `types/` concentran
   configuración y contratos. Referencias: `config/site.ts`,
   `repositories/contentRepository.ts`, `features/characters/directory/`.
2. **Spoilers seguros por diseño** (`docs/spoiler-progress.md`): `canRevealSpoiler` +
   `protectContent` (`services/progress/spoilerPolicy.ts`) sustituyen el contenido completo,
   nunca parcial. Fail-closed sin `ready`, sin JS o con error (verificado en
   `tests/e2e/account.spec.ts`).
3. **Seguridad real**: RLS de solo propietario en todas las tablas
   (`supabase/migrations/*.sql`), `assertPublicSupabaseKey` (`config/supabaseEnvironment.ts`),
   consentimiento de cookies v2, PII saneada en analytics y proxy de imágenes que valida
   hostname (`app/api/title-image/route.ts`).
4. **Calidad de datos garantizada en build**: `npm run build` ejecuta `validate:content` +
   `audit:content` y falla ante slugs duplicados, enlaces rotos, requisitos de spoiler
   inválidos o relaciones rotas.
5. **Tests sobre Postgres real**: los tests de migración ejecutan el SQL contra PGlite y
   verifican RLS, constraints y cascadas, no solo que compile.
6. **Degradación elegante**: RSS con fallback estático (`services/newsFeedService.ts`),
   audio y analytics que nunca rompen la UI, stores que revierten ante escrituras fallidas.

---

## 3. Trabajo pendiente priorizado por impacto en la web

Orden pensado para que cada bloque **mejore algo visible o desbloquee lo siguiente**. El
detalle de ejecución vive en [`Roadmap.md`](../Roadmap.md).

### 3.1 Prioridad inmediata — acabado y experiencia

#### H2. Refactor de estilos: salir del `@import` global monolítico

- **Dónde**: `app/globals.css` (53 líneas de `@import`) y `styles/*.css`,
  `features/*/styles/*.css`.
- **Estado**: 🟡 En curso. `features/search/Search.module.css` es el único CSS Module y sirve
  de piloto (`76531d7`). Quedan 26 hojas y ~1.100 literales de color sin tokenizar.
- **Problema**: la UI se resuelve por cascada global sin aislamiento; una regla puede romper
  otra pantalla sin que ningún test lo detecte. El orden de los imports es carga semántica.
- **Cómo**: migrar por feature a `*.module.css`, empezando por las pantallas de mayor tráfico
  (home, directorios, fichas). Dejar `globals.css` solo para tokens y reset. Este ítem es el
  **andamiaje del tema claro** (#17) y de la accesibilidad de contraste (M4).
- **Impacto web**: alto (menos regresiones visuales, base para tema claro y responsive).

#### M4. Accesibilidad: contraste, foco y verificación automática

- **Dónde**: `styles/legal.css`, `styles/responsive.css`, `styles/mobile.css`,
  `styles/navigation-aids.css`; etiquetas `eyebrow` y texto sobre fondos oscuros.
- **Estado**: 🔴 Pendiente. No hay Lighthouse CI, pa11y ni axe en el flujo.
- **Problema**: hay base accesible (`skip-link`, `aria-*`, `aria-pressed`), pero el contraste
  AA y los estados de foco no se comprueban de forma automatizada y las reglas responsivas
  viven fuera de los módulos de cada componente.
- **Cómo**: integrar un test de contraste (pa11y o Lighthouse CI) en el flujo e2e y corregir
  los avisos; mover las reglas responsivas a los CSS Modules de cada feature cuando H2 avance.
- **Impacto web**: alto (lectura, inclusión y calidad editorial).

#### M2. Búsqueda: del índice en cliente a un endpoint cacheable

- **Dónde**: `services/searchService.ts` (índice construido en build),
  `features/search/*`, `app/api/`.
- **Estado**: 🔴 Pendiente. Solo existen `api/news` y `api/title-image`.
- **Problema**: con ~70 personajes, ~90 títulos y entidades el coste aún es aceptable, pero
  el índice completo se parsea en cada cliente y crecerá con cada ficha nueva.
- **Cómo**: `app/api/search/route.ts` que reutilice `searchContent` como núcleo y responda ya
  filtrado, con `Cache-Control: stale-while-revalidate`; el cliente solo dibuja.
- **Impacto web**: medio-alto (rendimiento percibido y escalabilidad del catálogo).

#### P0-1. Watchlist "CONTINUAR / SIGUIENTE A VER"

- **Dónde**: `services/progress/nextWatch.ts` (hoy solo lo usa `CharacterStory`), Home
  (`features/home`) y `/cuenta`.
- **Estado**: 🔴 Pendiente. La base (`movie_progress` multi-dispositivo + `getNextWatch`) ya
  está lista.
- **Problema**: el usuario tiene que recordar por dónde iba; no hay una entrada directa a la
  siguiente obra.
- **Cómo**: sección "CONTINUAR" en Home y `/cuenta` que combine progreso + `getNextWatch`
  respetando `ready`/`allowSpoilers`. No necesita tabla nueva.
- **Impacto web**: alto (retención y valor de producto inmediato).

### 3.2 Evolución de producto

#### P1-5. Completar el tema claro (fase 2 de #17)

- **Dónde**: `services/theme/themePreference.ts` (`THEME_LIGHT_AVAILABLE = false`),
  `features/theme/*`, hojas de cada feature.
- **Estado**: 🟡 En curso. La infraestructura está completa (script anti-FOUC,
  `data-theme`, `ThemeProvider`, control en `/cuenta`, `prefers-color-scheme` en vivo) y
  bloquea el claro a propósito hasta que exista la paleta.
- **Cómo**: tokenizar la paleta por feature (depende de H2/#13) y activar la bandera; hoy el
  tema por defecto es `dark`, no `system`, para no aterrizar en un claro inexistente.
- **Impacto web**: alto para lectores de día; no degrada nada mientras siga bloqueado.

#### P1-6. PWA instalable y offline

- **Dónde**: raíz (`manifest.webmanifest`, Service Worker); no existe hoy.
- **Estado**: 🔴 Pendiente.
- **Cómo**: manifiesto + SW que precachee rutas estáticas y el fallback del feed; el contenido
  editorial es estático y encaja bien con offline. `next-pwa` o configuración manual.
- **Impacto web**: medio (instalación, arranque y lectura sin conexión).

#### P1-7. Mapa de conexiones entre personajes

- **Dónde**: `CharacterConnections` y datos de conexiones ya existen.
- **Estado**: 🔴 Pendiente (hay datos, no visualización).
- **Cómo**: grafo interactivo en SVG/canvas (sin `three`), con los títulos que conectan a
  cada personaje.
- **Impacto web**: medio (diferenciador editorial y descubrimiento).

#### P1-8. Feed de noticias por título/universo

- **Dónde**: `services/newsFeedService.ts` (normaliza 6 ítems), `app/universos/[slug]`.
- **Estado**: 🔴 Pendiente.
- **Cómo**: guardar categoría/imagen en la normalización y permitir filtrar el feed desde la
  página de universo.
- **Impacto web**: medio (contenido vivo y contextualizado).

### 3.3 Refinamiento editorial

#### P2-9. Línea de tiempo visual interactiva ("Incursiones")

- **Dónde**: `data/viewingRoutes` + `features/viewing-routes/*`.
- **Cómo**: timeline vertical con scroll-snap y marcadores de saga por obra.

#### P2-10. Modos de visión para personajes (grid/lista/interactivo)

- **Dónde**: patrón de `viewMode` en `features/titles/directory/hooks/useTitleDirectory.ts`;
  extenderlo a `features/characters`.
- **Cómo**: reutilizar el patrón de estado/URL (`?vista=`) del directorio de títulos.

#### P2-11. Notificaciones de estrenos

- **Dónde**: `data/titles/upcoming.ts` ya existe.
- **Cómo**: hook `useReleaseAlerts` con suscripción opcional (magic link de Supabase o Web
  Push), gestionada desde `/cuenta`. Depende de la persistencia de progreso ya resuelta.

#### P2-12. Analíticas de recorrido (funnel)

- **Dónde**: `services/analytics/index.ts` (`trackPageView`, `trackEvent`).
- **Cómo**: funil `home → personaje → título → ruta` con `trackEvent({ event: "funnel_step" })`
  reutilizando los eventos existentes.

#### P2-13. i18n (EN)

- **Dónde**: todo el contenido literal de `data/**` y la navegación.
- **Cómo**: `messages/` + `LanguageProvider` incremental (metadata y navegación primero).

### 3.4 Deuda técnica y horizonte

| #     | Ítem                              | Nota                                                                                |
| ----- | --------------------------------- | ----------------------------------------------------------------------------------- |
| P3-14 | Contenido headless (MDX/Markdown) | Permite añadir fichas sin tocar TS.                                                 |
| P3-15 | Unificar imágenes sociales        | Ya hay `opengraph-image` por ruta; falta un estilo común sobre `createSocialImage`. |
| P3-16 | E2E contra Supabase real          | Hoy los e2e mockean la API remota; añadir `testcontainers`/Supabase local.          |

---

## 4. Por qué este orden

| Criterio           | Peso  | Cómo se aplica                                                           |
| ------------------ | ----- | ------------------------------------------------------------------------ |
| Impacto en usuario | Alto  | Watchlist, accesibilidad, búsqueda y tema claro mejoran el uso diario.   |
| Desbloqueo         | Alto  | H2 (#13) desbloquea tema claro y simplifica la accesibilidad responsiva. |
| Riesgo             | Alto  | CSS y accesibilidad tocan todas las pantallas; mejor con red de tests.   |
| Esfuerzo           | Medio | Los ítems S/M se intercalan para mantener entregas frecuentes.           |
| Dependencias       | Alto  | #16 (watchlist) ya no depende de una tabla nueva: la base está resuelta. |

Reglas de secuencia vigentes:

1. **H2 antes que P1-5** (sin tokens no hay paleta clara).
2. **M4 en paralelo a H2**, usando los CSS Modules nuevos como primera superficie auditada.
3. **P0-1, M2 y P1-6 son independientes** entre sí y del bloque CSS.
4. Las fases 3–5 del roadmap siguen siendo paralelizables entre sí.

---

## 5. Mapa con `Roadmap.md`

| Auditoría | Roadmap     | Estado real                                                      |
| --------- | ----------- | ---------------------------------------------------------------- |
| H2        | #13         | 🟡 Piloto `Search.module.css`; pendiente el resto.               |
| M4        | #14         | 🔴 Sin test automático de contraste.                             |
| M2        | #15         | 🔴 Sin `app/api/search`.                                         |
| P0-1      | #16         | 🔴 Base lista (`getNextWatch` + `movie_progress`).               |
| P1-5      | #17         | 🟡 Infraestructura de tema lista; paleta clara pendiente de #13. |
| P1-6..8   | #18–20      | 🔴 Pendientes.                                                   |
| P2-9..13  | #21–24, #43 | 🔴 Pendientes.                                                   |
| P3-14..16 | #40–42      | 🔴 Pendientes.                                                   |

---

## 6. Historial de ítems resueltos

Se conservan aquí para no perder trazabilidad, pero ya **no son trabajo pendiente**.

### 6.1 Deuda técnica cerrada

| ID  | Tema                                      | Evidencia                                                                                                                            |
| --- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| H1  | Progreso de invitado → cuenta             | `features/account/importGuestProgress.ts`; sin tabla `title_progress` porque `movie_progress` ya guarda slugs de títulos.            |
| H3  | Formato y diffs                           | `.prettierrc` + `husky`/`lint-staged`; 47 ficheros normalizados; `prettier --check` en verde (`90664ff`).                            |
| H4  | Dependencias pesadas                      | `three` fuera; `gsap` diferido en `StorylineRail` y estático en `CharacterStory` (parpadeo); `sharp` se queda por runtime (Next 16). |
| M1  | Bootstrapping duplicado en páginas índice | `components/layout/EditorialShell` con slots; `skip-link` sigue en `app/layout.tsx`.                                                 |
| M3  | `sitemap.ts` con fecha fija               | `lastModified` derivado de `reviewedAt` vía `utils/editorialDate.ts` (`164fc58`, `5704394`, `bdbac98`).                              |
| L1  | `robots`, `verification` y marca          | `config/site.ts` como única fuente; `app/layout.tsx` y pies/legales la consumen.                                                     |
| L2  | Tipos duplicados / barrels vacíos         | Eliminados; contrato de importación directa en `types/README.md`.                                                                    |
| L3  | Validadores duplicados                    | `validation/index.ts` con `runValidation()`; `contentIntegrity` fuera de `repositories/`; 50 tests en verde.                         |
| L4  | `opencode.json` versionado                | Fuera del índice y en `.gitignore`.                                                                                                  |

### 6.2 Producto y cuenta cerrados

| ID   | Tema                                   | Evidencia                                                                                                                           |
| ---- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| P0-2 | Sincronizar progreso multi-dispositivo | `avoid_spoilers` en `user_metadata` ya se aplicaba en `buildSpoilerProgress`; volcado de invitado resuelto en H1.                   |
| P0-3 | Exportar a Google Calendar completo    | `useCalendarExport` + `CalendarExportActions` desde ficha de título y de ruta, no solo desde el planificador.                       |
| P1-4 | Ranking comunitario real               | Se reutiliza `get_character_favorites()`; `features/home/components/CommunityTop` ordena con `utils/communityTop.rankCommunityTop`. |

> **Medición pendiente (no trabajo pendiente)**: la reducción de bundle inicial de H4 no es
> apreciable mientras `CharacterStory` importe GSAP estático.

---

## 7. Conclusión y siguiente paso

El proyecto está **sano y sin defectos críticos**. Las debilidades que quedan son de acabado y
evolución. Con el estado actual del código, el orden con mayor retorno es:

1. **Terminar H2/13** (CSS Modules por feature) — desbloquea tema claro, responsive y
   accesibilidad, y reduce el dolor de toda pantalla futura.
2. **M4/14** (contraste y test automático) — barato y de impacto directo en lectura.
3. **P0-1/16** (watchlist "CONTINUAR") — la funcionalidad con más valor por esfuerzo, ya sin
   dependencias de datos.
4. **M2/15** (búsqueda en servidor) antes de que el catálogo crezca más.
5. **P1-5** (activar tema claro) en cuanto H2 esté suficientemente avanzado.

Con eso, NEXUS pasa de "proyecto fan muy bien hecho" a "producto editorial pulido".
