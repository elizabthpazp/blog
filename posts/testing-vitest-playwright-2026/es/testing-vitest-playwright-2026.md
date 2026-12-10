---
title: "Testing y QA"
subtitle: "Testing en 2026: Vitest + Playwright, el nuevo estándar"
description: "Testing web en 2026: Vitest 5 con Browser Mode, Playwright con MCP y agentes de IA, y la pirámide de tests que sustituye a Jest y Cypress."
date: "18 octubre 2026"
image: "./testing-vitest-playwright-2026.svg"
icon: "./testing-icon.svg"
language: "js"
---

![Testing en 2026 con Vitest y Playwright](./testing-vitest-playwright-2026.svg)

# Testing en 2026:
## Vitest + Playwright, el nuevo estándar

18 octubre 2026

#### Testing web en 2026: Vitest 5 con Browser Mode, Playwright con MCP y agentes de IA, y la pirámide de tests que sustituye a Jest y Cypress.

### El estado del testing en 2026: Jest y Cypress ya no son el default

#### Si hoy empiezas un proyecto web desde cero, ya no instalas Jest ni Cypress por defecto: la combinación que se instala sola es Vitest para unitarias y componentes, y Playwright para E2E. No es una moda. Vitest reutiliza tu configuración de Vite y ejecuta TypeScript y ESM sin paso de transformación, y Playwright dirige el navegador desde fuera del proceso, lo que elimina las limitaciones de origen cruzado y multi-pestaña que siempre arrastró Cypress.

#### La encuesta State of JS 2025 (13.002 respuestas, campo del 24 de septiembre al 10 de noviembre de 2025, publicada el 3 de febrero de 2026) mide ese cambio con datos: satisfacción del 91 % para Playwright, del 72 % para Cypress, y Jest por debajo del 70 %. La misma encuesta sitúa a Astro 39 puntos por delante en meta-frameworks y a Vite muy cerca de webpack en adopción, con una ventaja de 78 puntos en satisfacción. El estado de cada herramienta en 2026: Vitest 5.1 es la línea estable, mantenida por VoidZero con licencia MIT, con Vitest 4.1 en marzo de 2026 y betas de Vitest 5 desde abril; Angular 21 ya lo adoptó como runner por defecto. Playwright 1.61 lo mantiene Microsoft bajo Apache 2.0, y Cypress 16 deprecó Electron como navegador de test y lleva `cy.prompt` en beta. Vitest 4 (octubre de 2025) puso en estable el modo navegador (Vitest 4 browser mode) y añadió la regresión visual con `toMatchScreenshot`.

```bash
# Vitest 5 + Playwright en 2026: instalación de un proyecto nuevo
npm install -D vitest@latest @vitest/browser-playwright @vitest/coverage-v8 playwright
npx playwright install --with-deps chromium firefox webkit

# Vitest cubre unitarias y componentes; Playwright cubre E2E
```

### La pirámide de tests en 2026, con números reales

#### La pirámide de tests no ha muerto: se ha llenado de herramientas concretas. Lo que ha cambiado es que ya no hay una única respuesta para la capa de componentes. Esta es la asignación que se repite en los equipos que miden:

| Capa | Herramienta recomendada en 2026 | Cuándo no usarla |
| --- | --- | --- |
| **Unitaria** | Vitest (o Jest en repos heredados) | Si necesitas aserciones sobre el DOM real |
| **Componente** | Vitest Browser Mode o Cypress component testing | Si la lógica no depende del navegador |
| **E2E** | Playwright | Si el flujo no aporta valor de negocio |
| **Herramientas de agente** | Playwright Test Agents, `playwright-cli`, Playwright MCP | Si el test lo va a leer y mantener una persona |
| **Visual** | aria snapshots, capturas de Playwright, Applitools, Percy | Si el diseño cambia cada semana |
| **Accesibilidad** | axe-core dentro de E2E y de componentes | Si el audit ya lo hace tu equipo de QA |

#### El benchmark más útil que tengo de 2026: 209 tests de integración en una misma aplicación, cada herramienta con sus valores por defecto. Esta es la tabla con el coste real:

| Herramienta | Entorno | Tests que pasan | Local | Paso de test en CI | Job completo en CI | Cobertura de líneas |
| --- | --- | --- | --- | --- | --- | --- |
| Vitest (defaults) | jsdom, sin navegador | 204 de 209 | 8 s | 44 s | 1 min 07 s | 94,5 % |
| Testing Library sobre Chrome | Chrome | 209 | 51 s | 57 s | 1 min 24 s | 97,9 % |
| Cypress (defaults) | Chrome | 209 | 1 min 45 s | 4 min 49 s | 5 min 23 s | 97,7 % |
| Playwright (5 workers local, 1 en CI) | Chrome | 209 | 1,9 min | 6 min 11 s | 7 min 51 s | 97,7 % |

#### Las tres suites de navegador pasaron 209 de 209 sin un solo test flaky. Vitest fue la más rápida porque jsdom no pinta nada: no hay layout, ni pintura, ni compositing. Conclusión honesta: Vitest es la herramienta correcta para la lógica y para la mayoría de componentes, y las suites de navegador se quedan con lo que de verdad necesita un motor real.

- Mediana de una prueba de componente (2 de noviembre de 2026): Testing Library sobre jsdom 126 ms, Vitest en modo navegador 187 ms, Playwright 304 ms, Cypress 522 ms. Los mismos 15 tests E2E: Playwright 6,1 s frente a Cypress 14,7 s.

### Vitest en 2026: la configuración que funciona

#### Tres cosas hacen que Vitest funcione en 2026 sin configuración duplicada: hereda tu `vite.config.ts`, ejecuta ESM y TypeScript sin paso de transformación, y en modo watch vuelve a lanzar solo los tests afectados por tu cambio. Lo nuevo es el modo navegador, estable desde Vitest 4.

```typescript
// vitest.config.ts — Vitest 5 con modo navegador (2026)
import { defineConfig } from 'vitest/config'
import { playwright } from '@vitest/browser-playwright'

export default defineConfig({
  test: {
    browser: {
      enabled: true,
      provider: playwright(),
      instances: [{ browser: 'chromium' }],
    },
  },
})
```

#### El modo navegador necesita un `provider`: `playwright`, `webdriverio` o `preview`. Con `preview` no descargas navegadores, usas el que tengas abierto, que viene bien para depurar a mano. La configuración de arriba corre tus tests de componente en Chromium real, con los localizadores de Testing Library y las transformaciones de Vite en caliente.

```tsx
import { render, screen } from '@testing-library/react'
import { expect, it } from 'vitest'
import { PriceTag } from './PriceTag'

it('muestra el total con descuento', async () => {
  render(<PriceTag total={100} discount={0.1} />)
  await expect(screen.getByTestId('total')).toHaveTextContent('90')
})
```

#### Y hay una diferencia que se confunde mucho: el modo navegador de Vitest NO es lo mismo que el component testing de Playwright. Vitest ejecuta el test dentro del navegador, así que conservas su experiencia (watch instantáneo, test en el editor, snapshots en línea) y el test ve las APIs reales del navegador. El component testing de Playwright ejecuta el test en Node y conduce el navegador en remoto con su protocolo, así que usas los localizadores de Playwright pero pierdes la transformación de Vite y necesitas un servidor o un build servido. Para el coste de cada uno, mide tú: jsdom 126 ms, Vitest en navegador 187 ms, Playwright 304 ms.

#### Desde Vitest 4, el modo navegador incluye regresión visual con `toMatchScreenshot`, que compara capturas contra un baseline y falla cuando hay diferencias por encima del umbral que fijes. Es una alternativa real a Applitools o Percy cuando lo que necesitas es detectar cambios de aspecto en tus propios componentes, y entra en el mismo comando que el resto de la suite.

### Playwright en 2026: configuración, sharding y CI

#### Playwright dirige el navegador fuera del proceso, con un protocolo tipo DevTools o WebDriver. Esa es la razón técnica de que sus límites sean otros: no hay restricciones de origen cruzado, puedes abrir varias pestañas y trabajar con iframes sin trucos. Es justo lo que Cypress no podía resolver sin excepciones.

```typescript
// playwright.config.ts — Playwright 1.61 (2026)
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  reporter: [
    ['list'],
    ['html', { outputFolder: 'playwright-report', open: 'never' }],
    ['trace', { mode: 'on-first-retry' }],
  ],
  use: {
    baseURL: process.env.BASE_URL ?? 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
  ],
})
```

#### `fullyParallel` reparte los tests de un archivo entre workers, `retries` absorbe los fallos intermitentes sin perder la señal y el reporter con `trace: 'on-first-retry'` guarda una traza reproducible del primer fallo: la abres con `npx playwright show-trace` y ves cada paso, cada petición de red y cada captura. Para partir el job en varios, el Playwright sharding se hace por CLI, y el sitio natural es la matriz de GitHub Actions:

```yaml
# .github/workflows/e2e.yml
name: e2e
on: [pull_request, push]

jobs:
  e2e:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shard: [1/4, 2/4, 3/4, 4/4]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx playwright install --with-deps chromium firefox webkit
      - run: npx playwright test --shard=${{ matrix.shard }}
      - uses: actions/upload-artifact@v4
        with:
          name: playwright-report-${{ matrix.shard }}
          path: playwright-report/
```

#### El ritmo de versiones de Playwright en 2026 explica por qué las suites se mantienen vivas: 1.57 (noviembre de 2025) ejecuta Chromium sobre builds de Chrome for Testing, 1.58 (enero de 2026) añade el timeline Speedboard, 1.59 (abril de 2026) trae `page.screencast`, `browser.bind()`, `--debug=cli` y `await using`, 1.60 (mayo de 2026) añade grabación HAR desde el tracing, `locator.drop()`, aria snapshots a nivel de página con `boxes` y `test.abort()`, y 1.61 (junio de 2026) añade passkeys WebAuthn virtuales, `page.localStorage` y `page.sessionStorage` y nuevos modos de vídeo.

### Migrar de Jest a Vitest y de Cypress a Playwright

#### Migrar de Jest a Vitest es, en la mayoría de repositorios, un cambio de configuración más que de código. El orden que funciona:

```bash
# De Jest a Vitest en un repositorio existente
npm install -D vitest@latest @vitest/ui
npx codemod jest/vitest   # reescribe las llamadas jest.* a vi.* en los tests

# 1. jest.config.js -> vitest.config.ts, heredando vite.config.ts
# 2. globals: true si usabas los globals de Jest
# 3. jest.mock -> vi.mock, jest.fn -> vi.fn, jest.spyOn -> vi.spyOn
# 4. Fuera ts-jest, babel-jest y los transformadores de Jest
# 5. Snapshots: renombra __snapshots__ y regenera con npx vitest -u
```

#### La API de Vitest es un espejo de la de Jest, así que la migración por búsqueda y reemplazo es casi mecánica:

| Jest | Vitest | Nota |
| --- | --- | --- |
| `jest.fn()` | `vi.fn()` | Funciones mock |
| `jest.mock()` | `vi.mock()` | Con `vi.hoisted()` si necesitas variables de fuera |
| `jest.spyOn()` | `vi.spyOn()` | Igual |
| `jest.clearAllMocks()` | `vi.clearAllMocks()` | Reinicia las llamadas registradas |
| `jest.resetAllMocks()` | `vi.resetAllMocks()` | Reinicia también las implementaciones |
| `jest.useFakeTimers()` | `vi.useFakeTimers()` | Con `vi.setSystemTime(new Date(...))` |
| `jest.advanceTimersByTime()` | `vi.advanceTimersByTime()` | Igual |
| `jest.setTimeout(5000)` | `vi.setConfig({ testTimeout: 5000 })` | O `testTimeout` en el config |
| `jest.requireActual()` | `await vi.importActual()` | Es asíncrono |
| `jest.requireMock()` | `await vi.importMock()` | Es asíncrono |
| `expect(x).toBe()` | `expect(x).toBe()` | API de aserciones idéntica |
| `jest-environment-jsdom` | `environment: 'jsdom'` | Viene incluido en Vitest |

#### Migrar de Cypress a Playwright es más reescritura: cambia el modelo mental. Cypress encola comandos con una arquitectura que corre dentro del navegador; Playwright usa `await` y una API asíncrona explícita. La traducción de las APIs más usadas:

| Cypress | Playwright | Nota |
| --- | --- | --- |
| `cy.get('.item')` | `page.locator('.item')` | Localizadores con auto-wait |
| `cy.get('button').click()` | `await page.getByRole('button', { name: 'Enviar' }).click()` | |
| `cy.wait(1000)` | `await expect(locator).toBeVisible()` | Nunca esperes por tiempo |
| `cy.intercept('GET', '/api/cart')` | `await page.route('**/api/cart', ...)` | Con `route.fulfill({ json })` |
| `cy.get('.x').should('be.visible')` | `await expect(locator).toBeVisible()` | |
| `cy.request('/api')` | `await request.get('/api')` | `APIRequestContext` |
| `cy.fixture('user.json')` | `import user from './user.json'` | O un mock de MSW |
| `cy.session()` | `storageState` y un proyecto de setup | |
| `cy.clock()` | `vi.useFakeTimers()` o `page.clock` | |
| `cy.origin()` | Nada: Playwright no tiene ese límite | Origen cruzado ya funciona |

### Agentes de IA y MCP en el ciclo de tests

#### Playwright reparte en 2026 tres piezas para los workflows con IA: el servidor MCP, que expone el navegador como herramientas para un agente; Test Agents, que genera pruebas a partir de tu aplicación; y `playwright-cli`, para conducir el navegador desde la terminal. En el lado de Cypress, `cy.prompt` pasó a beta y está habilitado por defecto desde Cypress 15.13 (marzo de 2026), así que el testing asistido por prompts ya no es una beta que hay que activar a mano.

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest", "--browser", "chromium"]
    }
  }
}
```

#### El riesgo real de los tests generados por IA no es que fallen: es que pasen por el motivo equivocado. Un agente que navega, hace clic y espera por texto produce tests que dependen de la redacción de la interfaz y de los tiempos del modelo. La forma de que esto no te cueste un incidente es expulsar el prompt a código plano en cuanto el flujo está descubierto:

```typescript
// Lo que puede dejar un agente (frágil: depende del modelo y de la redacción)
await page.getByRole('button', { name: 'Haz clic aquí' }).click()
await page.waitForTimeout(1500)

// Lo que debería entrar en tu repositorio (determinista y rápido)
await page.getByTestId('checkout-submit').click()
await expect(page.getByTestId('order-confirmation')).toBeVisible()
```

#### La regla práctica: usa el agente para descubrir el flujo, el selector y el caso límite; usa tu criterio para decidir qué entra en el repositorio. Un test generado es un borrador, no una entrega.

### Trade-offs honestos: cuándo no conviene cambiar

#### Cypress sigue siendo la opción correcta en algunos sitios, y conviene decirlo. Su component testing está maduro, su ecosistema de plugins es grande, y en un equipo con una suite estable de dos años migrar puede costar más que el beneficio. Si no tienes problemas de origen cruzado ni de multi-pestaña y tu CI ya es verde, no hay ninguna urgencia. La señal de que sí debes moverte es otra: si tus tests E2E se rompen por cosas que no son bugs, o si cada cambio tarda media hora en devolver feedback.

#### jsdom falla en silencio, y es el motivo por el que el modo navegador de Vitest importa. jsdom no calcula layout, no pinta, no dispara eventos reales de teclado y puntero, no resuelve CSS `:has()` ni `getBoundingClientRect()` de verdad. Un test puede pasar en jsdom y fallar en el navegador porque el componente mide su ancho, o porque un `IntersectionObserver` nunca dispara. La regla: si el componente depende de medidas, de scroll, de foco o de animaciones, pruébalo en un navegador real.

#### El coste de las suites de navegador en CI es real y hay que ponerlo sobre la mesa. En la medición de 209 tests, el job completo de Playwright tardó 7 min 51 s frente a 1 min 07 s de Vitest, y Cypress 5 min 23 s. Sumado a la descarga de navegadores, el límite se nota en repos grandes. Dos mitigaciones: sharding para repartir el trabajo y mantener la suite E2E corta, con 15 a 40 tests que cubren los flujos que dan dinero. Y el error más caro de todos es mockear de más: si sustituyes el router, el cliente HTTP, el store y el reloj, el test ya no prueba tu aplicación, prueba tu mock. Mockea los límites externos, nunca la lógica que quieres verificar.

#### Dos avisos concretos al migrar: Vitest no hereda los plugins exclusivos de Jest ni el preset de React Native, y el ESM nativo en Jest todavía necesita una bandera experimental de Node. Si tu repositorio depende de esas dos cosas, planifica esa parte aparte.

### Checklist práctico

#### Si vas a migrar, esta es la lista corta, en orden:

- **Audita la suite actual**: cuenta cuántos tests hay por capa y cuánto tarda cada capa en CI. Sin ese número no puedes defender el cambio.
- **Instala Vitest en modo unitario** y mueve solo las unitarias puras. Es el cambio más barato y el que más veces se paga.
- **Activa el modo navegador de Vitest** para los componentes que dependan del DOM real, empezando por los que ya fallan en jsdom.
- **Migra un flujo E2E de Cypress a Playwright**, no veinte. Usa `cy.intercept` como criterio de búsqueda: donde haya intercepts hay diferencias de comportamiento.
- **Configura sharding** desde el primer día si la suite E2E pasa de unos minutos, y fija `trace: 'on-first-retry'` para depurar los fallos.
- **Expulsa los prompts de IA a código** antes de mergear cualquier test generado. Sin `waitForTimeout` y con `data-testid` estables.
- **Publica el coste**: tests por capa, minutos de CI y porcentaje de fallos flaky. Sin datos, el debate con el equipo es opinión.

### Conclusiones

#### El testing en 2026 no se resuelve con una herramienta, sino con una asignación clara de capas: Vitest para la lógica y para los componentes (con el modo navegador estable desde Vitest 4 y la línea 5.1 ya en marcha), Playwright para E2E y para los flujos que un agente debe poder tocar, y una persona decidiendo qué entra en el repositorio. El debate Playwright vs Cypress 2026 está menos en las funciones y más en los costes: Playwright gana en velocidad, en límites que no te van a molestar y en que su ecosistema de agentes ya está en producción; Cypress sigue ganando en component testing maduro y en la inercia de los equipos que ya lo tienen.

#### Si tu proyecto es nuevo, la decisión es fácil: Vitest + Playwright, y no mires atrás. Si ya tienes Jest o Cypress, no migres por moda: migra por señales concretas, capa por capa, empezando por las unitarias, y quédate con Cypress donde te funcione. El error de 2026 no es usar la herramienta vieja, es mantener las dos a la vez sin saber por qué.
