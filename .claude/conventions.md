# Code Conventions

## General

- Keep code concise, better solutions use as much as needed, as little as possible code to implement feature 
- `<script setup lang="ts">` for all components
- `defineProps<{ title: string }>()` type-only syntax
- File names: `kebab-case.vue` / `kebab-case.ts`. Types: `PascalCase`
- One component per file, max ~150 lines — extract sub-components
- No `console.log()` — use logger composable
- Handle errors with store state (`loading`, `error`, `data` refs)
- `computed()` for derived state, `watch()` / `watchEffect()` for side effects
- ALWAYS run `npx eslint . --fix` after changes — NEVER use `npm run format`
- NEVER change or format CHANGELOG, this is handled by release-please

## Pinia

- Composition API stores only: `defineStore('name', () => { ... })`
- `ref()` for state, `computed()` for getters, plain functions for actions
- `storeToRefs()` in components for reactive destructuring
- Stores in `features/<name>/presentation/stores/`
- Mock via `createTestingPinia()` in tests

## Routing

- Manual route definitions in `src/app/router/index.ts`
- Auth redirect in `beforeEach` guard, reactive to auth store
- Dialogs/sheets presented imperatively, not as routes

## Styling

- CSS custom properties: slate primary, blue accent
- Design tokens: spacing (xxs–xxl), radius (sm/md/lg), shadows (sm/md/lg)
- Scoped styles by default
- Prefer native CSS (nesting, `:has()`, container queries) over preprocessors

### Fonts & icons (self-hosted, NO CDN)

IMPORTANT: The app ships **all** fonts and icons in its own bundle. There is **no Google Fonts CDN** and no icon font — this is deliberate (fixes a FOUT layout bug, removes the client-IP leak to Google, and works offline). Do NOT reintroduce a `fonts.googleapis.com` / `fonts.gstatic.com` `<link>`.

- **Fonts:** Inter, self-hosted via `@fontsource/inter`, weights **400/500/600**, imported in `src/main.ts`. `--font-family-base` = `'Inter', <system stack>`. The woff2 files are precached by the existing `injectManifest` `woff2` glob in `vite.config.ts`.
- **Icons:** bundled, tree-shaken **SVGs** via `unplugin-icons` + Iconify `@iconify-json/material-symbols` (Outlined variant, weight 400). Rendered through the shared `<BaseIcon name="…">` component (`src/core/components/base-icon.vue`), which resolves the name through a **central registry** (`src/core/components/icons.ts`). The registry is required because icon names are chosen at runtime (`:name` bindings, `TOUR_TYPE_ICONS`) and `unplugin-icons` only resolves `~icons/…` imports statically at build time.

**To add a new icon:** add one import + one entry to `src/core/components/icons.ts`, mapping the internal underscore name to `~icons/material-symbols/<kebab-name>` (append `-outline` for the unfilled variant to match the design; glyph-only icons like `add`/`close` ship a single variant). Then use `<BaseIcon name="internal_name" />`. A name not in the registry renders nothing — never rely on an unregistered name.

**When Material has no fitting glyph** (e.g. `ski_touring`, `splitboarding`): add a 24×24 `viewBox` SVG with `fill`/`stroke="currentColor"` to `src/assets/icons/<kebab-name>.svg`, built from Material shapes so weight and style match, and register it from `~icons/tb/<kebab-name>` like any other icon. The `tb` collection is declared in both `vite.config.ts` and `vitest.config.ts` — keep them in sync.

**To add a new font weight:** `npm i @fontsource/inter` already provides all static weights — import `@fontsource/inter/<weight>.css` in `src/main.ts` and confirm the emitted woff2 is covered by the `injectManifest` `woff2` glob so it precaches.

## Supabase / Database

Backend is now managed outside this repository with `sekael/tourenbuddy-native`.

## Internationalization

- User-facing text MUST be added as parameterized text supporting `vue-i18n` library
- Check for existing key-value pairs for text in locales JSON files
- Only if none exist, add new key and value for EVERY locale, i.e. `en.json`, `de-CH.json`
- Inject values following pattern `const { t, locale } = useI18n({ useScope: 'global' })` and `t('tours.infoSheet.completedBtn')`
