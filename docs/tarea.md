# Plan de Onboarding: QA Automation con Playwright 🚀

Buenas. Bienvenido al equipo. Me alegra que quieras meterte en Playwright, porque este proyecto **Task Lab** está pensado justo para eso: tiene varios "experimentos" (iframe, Shadow DOM, carga tardía, modal, login con delay) que te van a obligar a usar prácticamente todo el arsenal de Playwright.

Voy a estructurarte esto como lo haría un Tech Lead real: **tareas incrementales**, con criterio de aceptación, para que no te abrumes. Y al final te sumo el bloque de **CI/CD**, que ya está medio armado en el repo (hay un `playwright.yml`) pero está roto/incompleto.

---

## 📋 Contexto del proyecto (lo que tenés que saber)

- **Stack**: Next.js 16 + React 19 + TypeScript. Estado en `localStorage`, **no hay backend real**.
- **Rutas**: `/login`, `/tasks`, `/embed`, `/shadow`, `/delayed`, `/embedded-form`.
- **Credenciales**: `tester` / `playwright123`.
- **Auth "falsa"**: se guarda `task-lab-auth` en `localStorage`. Si no existe, redirige a `/login`.
- **Datos**: las tareas se guardan en `task-lab-tasks` (localStorage). Tienen un `setTimeout` de 1s en carga inicial.
- **Playwright**: ya está instalado, `playwright.config.ts` existe pero **no tiene `webServer` configurado** y los tests actuales apuntan a `playwright.dev` (son los de ejemplo, hay que borrarlos).
- **CI**: hay `.github/workflows/playwright.yml` que hace `npm ci` (⚠️ el proyecto usa `pnpm` según `packageManager`) y **no levanta el server** antes de testear.

---

## 🎯 Fase 1 — Fundamentos (Semana 1)

Objetivo: entender locators, acciones y aserciones sobre flujos simples.

### Tarea 1.1 — Configurar el proyecto para testear localmente
- [ ] Borrar `tests/example.spec.ts`.
- [ ] En `playwright.config.ts`:
  - Descomentar y configurar `baseURL: 'http://localhost:3000'`.
  - Configurar `webServer`:
    ```ts
    webServer: {
      command: 'npm run dev',
      url: 'http://localhost:3000',
      reuseExistingServer: !process.env.CI,
    }
    ```
  - Dejar **solo Chromium** por ahora (Firefox/WebKit los activamos en Fase 3).
  - Cambiar `trace` a `'retain-on-failure'`.

**Criterio de aceptación**: `npx playwright test` corre y no falla por no encontrar browser/server.

### Tarea 1.2 — Test de Login (happy path)
Crear `tests/auth/login.spec.ts`:
- [ ] Navegar a `/login`.
- [ ] Verificar que el heading "Bienvenido a Task Lab" es visible.
- [ ] Completar usuario/contraseña con `getByLabel('Usuario')` y `getByLabel('Contraseña')` (fijate que los `<label htmlFor>` están bien puestos).
- [ ] Click en "Iniciar sesión".
- [ ] ⚠️ **Reto**: hay un `setTimeout` de **1500ms**. No uses `waitForTimeout`. Usá `expect(page).toHaveURL('/tasks')` con timeout suficiente (Playwright ya espera por aserción).
- [ ] Verificar que aparece el heading "Mis tareas".

**Criterio de aceptación**: el test pasa en verde sin esperas mágicas.

### Tarea 1.3 — Login fallido
En el mismo archivo:
- [ ] Ingresar credenciales incorrectas.
- [ ] Verificar que aparece el mensaje "El usuario o la contraseña no son válidos." (el `div.status` con `aria-live="polite"`).
- [ ] Verificar que **seguimos en `/login`** (`expect(page).toHaveURL(/\/login/)`).

### Tarea 1.4 — Fixture de autenticación
- [ ] Crear `tests/fixtures/auth.ts` con un `test.extend` que haga login antes de cada test y guarde el estado.
- [ ] O bien usar `storageState` generándolo una vez con un setup project.

**Criterio de aceptación**: los tests de Fase 2 no repiten el flujo de login manualmente.

---

## 🎯 Fase 2 — Features del Task Manager (Semana 2)

Objetivo: interacciones complejas, listas, filtros, modales, persistencia.

### Tarea 2.1 — CRUD de tareas
`tests/tasks/crud.spec.ts`:
- [ ] ⚠️ Al entrar a `/tasks` hay un spinner de **1s** con `role="status"`. Esperá a que desaparezca o a que la lista esté visible.
- [ ] Agregar tarea: click en "+ Agregar tarea", llenar `#new-task`, guardar. Verificar que aparece en la lista.
- [ ] Marcar como completada con el checkbox. Verificar el estilo (clase `completed` → texto tachado). Mejor: verificá el estado del checkbox con `toBeChecked()`.
- [ ] Eliminar tarea → aparece el modal → "Confirmar". Verificar que desaparece.
- [ ] Verificar que **el contador de pendientes** (`aria-live="polite"`) se actualiza.

### Tarea 2.2 — Filtros
`tests/tasks/filters.spec.ts`:
- [ ] Probar los 3 filtros (`Todas`, `Pendientes`, `Completadas`) usando `getByRole('button', { name: ... })`.
- [ ] Verificar `aria-pressed` en el botón activo.
- [ ] ⚠️ Reto: cuando un filtro no tiene tareas muestra "No hay tareas en este filtro." — asertalo.
- [ ] **Test de aislamiento**: usar `localStorage.setItem('task-lab-tasks', JSON.stringify([...]))` en un `addInitScript` o `context.addInitScript` para arrancar con datos determinísticos. **No dependas del `initialTasks` hardcodeado**; si mañana lo cambian, tus tests se rompen.

### Tarea 2.3 — Modal de eliminación (accesibilidad)
`tests/tasks/delete-dialog.spec.ts`:
- [ ] Verificar que el modal tiene `role="dialog"`, `aria-modal="true"` y `aria-labelledby="delete-title"`.
- [ ] Verificar **focus trap**: al abrir, el botón "Confirmar" tiene el foco (`toBeFocused()`).
- [ ] Probar **tecla Escape** cierra el modal sin eliminar.
- [ ] Probar click en "Cancelar".

### Tarea 2.4 — Persistencia
- [ ] Agregar una tarea, recargar la página (`page.reload()`), verificar que sigue ahí.
- [ ] Verificar que el estado sobrevive al cambio de ruta (`/tasks` → `/embed` → `/tasks`).

---

## 🎯 Fase 3 — Los "experimentos" (Semana 3)

Estos son los que te van a hacer crecer de verdad.

### Tarea 3.1 — Iframe (`/embed`)
`tests/experiments/iframe.spec.ts`:
- [ ] El iframe apunta a `/embedded-form` y tiene `title="Formulario de saludo embebido"`.
- [ ] Usar `page.frameLocator('iframe[title="Formulario de saludo embebido"]')`.
- [ ] Llenar el input, click "Saludar", verificar el `greeting` (`aria-live`).

**Criterio**: nada de `page.locator` cruzando el frame; todo vía `frameLocator`.

### Tarea 3.2 — Shadow DOM (`/shadow`)
`tests/experiments/shadow.spec.ts`:
- [ ] El botón "Incrementar" vive dentro de un shadow root abierto.
- [ ] ⚠️ Playwright **ya penetra shadow DOM** con sus locators (`getByRole('button', { name: 'Incrementar' })`). Demostralo.
- [ ] Verificar que el contador pasa de "Contador: 0" a "Contador: 1" y a "Contador: 2".
- [ ] Reto opcional: leer el `shadowRoot` con `evaluateHandle` para entender por qué Playwright lo resuelve solo.

### Tarea 3.3 — Carga tardía (`/delayed`)
`tests/experiments/delayed.spec.ts`:
- [ ] Verificar que inicialmente dice "Preparando...".
- [ ] Verificar que **después de ~3s** aparece "El elemento está listo." y el botón "Continuar".
- [ ] ⚠️ **Prohibido `waitForTimeout`**. Usá `expect(locator).toBeVisible({ timeout: 5000 })`.
- [ ] Bonus: demostrá el anti-patrón en un test separado (marcado con `test.skip` o en un doc) para que veas la diferencia de robustez.

### Tarea 3.4 — Auth guard (routing)
`tests/auth/guard.spec.ts`:
- [ ] Sin `task-lab-auth` en `localStorage`, navegar directo a `/tasks` → debe redirigir a `/login`.
- [ ] Probar también `/embed`, `/shadow`, `/delayed`.
- [ ] Verificar que `/embedded-form` es **público** (no redirige).

---

## 🎯 Fase 4 — Robustez (Semana 4)

### Tarea 4.1 — Multi-browser
- [ ] Reactivar `firefox` y `webkit` en `playwright.config.ts`.
- [ ] Correr todo y documentar diferencias encontradas (suele aparecer algo con `localStorage` o timings).

### Tarea 4.2 — Page Object Model
- [ ] Refactorizar Fase 2 + 3 en Page Objects: `LoginPage`, `TasksPage`, `EmbedPage`, `ShadowPage`, `DelayedPage`.
- [ ] Cada uno expone métodos de negocio (`login(user, pass)`, `addTask(title)`, `filterBy(f)`) y locators privados.

**Criterio**: ningún test tiene `page.locator(...)` inline; todo pasa por el POM.

### Tarea 4.3 — Manejo de datos
- [ ] Eliminar todo `Date.now()` o hardcodeo. Crear `tests/utils/fixtures.ts` con un `seedTasks()` que setea `localStorage` vía `addInitScript`.
- [ ] Cada test debe ser **idempotente** y no depender del orden.

### Tarea 4.4 — Reportes y debugging
- [ ] Generar el HTML report (`npm run report`) y verlo.
- [ ] Correr en modo UI (`npm run report:ui`).
- [ ] Practicar con el **Trace Viewer**: forzar un fallo, abrir el trace con `npx playwright show-trace`.
- [ ] Verificar que `trace: 'retain-on-failure'` está bien configurado.

---

## 🎯 Fase 5 — CI/CD (lo que sumaste, y haces bien) 🔥

Esto es **clave para un QA Automation**. El workflow actual tiene **2 bugs** que tenés que detectar y arreglar.

### Tarea 5.1 — Auditar el workflow actual
`.github/workflows/playwright.yml` tiene:
- [ ] 🐛 **Bug 1**: usa `npm ci` pero el repo usa **pnpm** (`"packageManager": "pnpm@12.3.4"` en `package.json` y existe `pnpm-workspace.yaml`). Además `npm ci` sin `package-lock.json` **falla**.
- [ ] 🐛 **Bug 2**: **no levanta el server**. Ejecuta `npx playwright test` pero la app no está corriendo en `localhost:3000`. Todos los tests van a fallar por timeout.

### Tarea 5.2 — Reescribir el workflow
- [ ] Usar `pnpm/action-setup@v4`.
- [ ] Usar `actions/setup-node@v4` con `cache: 'pnpm'` y `node-version: lts/*`.
- [ ] `pnpm install --frozen-lockfile` (o `npm ci` si migrás, pero elegí uno y sé consistente).
- [ ] `pnpm exec playwright install --with-deps`.
- [ ] `pnpm exec playwright test` **con `webServer` configurado** en `playwright.config.ts` (Fase 1.1). Si no, agregar `pnpm dev &` + health check.
- [ ] Subir el reporte como artefacto (ya está, mantener `if: ${{ !cancelled() }}`).
- [ ] **Bonus**: usar `PLAYWRIGHT_JSON_OUTPUT_NAME` o `--reporter=github` para anotaciones en el PR.

**Criterio de aceptación**: el workflow pasa en verde en un PR de prueba (podés forzar un push a una rama).

### Tarea 5.3 — Matrix y paralelismo
- [ ] Configurar `shards` (ej: `shardIndex`/`shardTotal`) para dividir la suite si crece.
- [ ] Agregar matriz de navegadores en CI (`project: [chromium, firefox, webkit]`) usando `matrix.project`.
- [ ] Verificar que en CI `retries: 2` y `workers: 1` (ya está así, mantenerlo).
- [ ] Revisar que `playwright-report/` no se commitee (ya está en `.gitignore`, ✅).

### Tarea 5.4 — Value-add de QA en CI
- [ ] Agregar **lint** y **typecheck** como paso previo (aunque `next.config.mjs` tiene `ignoreBuildErrors: true`, el typecheck del test sirve).
- [ ] Agregar `--fail-on-flaky-tests` (o configurar `failOnFlakyTests: true`).
- [ ] Agregar step de `playwright show-report` no aplica en CI; en su lugar, subir screenshots/videos como artefacto (`video: 'retain-on-failure'`, `screenshot: 'only-on-failure'`).
- [ ] Notificación opcional (Slack/comment en PR) — nivel avanzado.

---

## 🧠 Reglas de oro que quiero que respetes desde el día 1

1. **Nunca `waitForTimeout`**. Si lo necesitás, es señal de que el test (o la app) está mal diseñado. Usá aserciones que auto-esperan (`toBeVisible`, `toHaveURL`, `toHaveText`).
2. **Locators por rol primero**: `getByRole`, `getByLabel`, `getByText`. Los `data-testid` son **plan B**, no plan A. La app es accesible, aprovechala.
3. **Un test = una intención**. Si el nombre tiene "y" (`login y crea tarea y filtra`), dividilo.
4. **Tests independientes**. Nada de orden entre tests. Usá `addInitScript` para `localStorage`.
5. **POM desde el principio** (o al menos desde Fase 2). No te va a doler tanto como creés y te salva cuando la UI cambie.
6. **Commit chico y frecuente**. Un PR por fase.

---

## 📅 Orden de entrega sugerido

| Semana | Foco | Entregable |
|---|---|---|
| 1 | Setup + Login + Fixture | PR con `playwright.config.ts` arreglado + `auth/*.spec.ts` |
| 2 | Tasks CRUD + Filtros + Modal | PR con `tasks/*.spec.ts` |
| 3 | Experimentos (iframe, shadow, delayed) + Guard | PR con `experiments/*.spec.ts` |
| 4 | POM + multi-browser + reportes | PR de refactor |
| 5 | **CI/CD** | PR que arregla `playwright.yml` y lo deja verde |

---

## 🚩 Preguntas que te van a surgir (y quiero que llegues solo)

- ¿Por qué el `AppRouter` hace `window.location.href = '/login'` y no `router.push`? (pista: mirá el `useEffect` y `usePathname`). Esto puede generar **flakiness** en tests que navegan directo a `/tasks`.
- ¿Qué pasa si dos tests corren en paralelo con el mismo `localStorage`? (pista: cada `context` tiene su propio storage, pero si compartís `storageState` con datos sucios, mal).
- ¿Por qué `trace: 'on-first-retry'` en el config original es problemático si no hay reintentos locales? (pista: en local `retries: 0`).

---

## Arrancá por acá

Empezá con **Fase 1, Tarea 1.1 y 1.2**. Cuando tengas el primer test de login en verde, avisame y reviso el PR. No te mandes a hacer todo junto — el objetivo es que **internalices el por qué**, no que tengas 40 tests.

¿Querés que te arme también un `tests/README.md` con la convención de nombres y estructura de carpetas que espero, o preferís proponerla vos primero y la reviso?