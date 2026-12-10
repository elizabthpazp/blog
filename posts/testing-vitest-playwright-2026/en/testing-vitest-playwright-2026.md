---
title: "Testing & QA"
subtitle: "Testing in 2026: Vitest + Playwright, the new standard"
description: "Web testing in 2026: Vitest 5 with Browser Mode, Playwright with MCP and AI agents, and the test pyramid that replaces Jest and Cypress."
date: "18 October 2026"
image: "./testing-vitest-playwright-2026.svg"
icon: "./testing-icon.svg"
language: "js"
---

![Testing in 2026 with Vitest and Playwright](./testing-vitest-playwright-2026.svg)

# Testing in 2026:
## Vitest + Playwright, the new standard

18 October 2026

#### Web testing in 2026: Vitest 5 with Browser Mode, Playwright with MCP and AI agents, and the test pyramid that replaces Jest and Cypress.

### The state of testing in 2026: Jest and Cypress are no longer the default

#### If you start a web project from scratch today, you no longer install Jest or Cypress by default: the combination you get out of the box is Vitest for unit and component tests, and Playwright for E2E. This is not fashion. Vitest reuses your Vite config and runs TypeScript and ESM with no transform step, and Playwright drives the browser out-of-process, which removes the cross-origin and multi-tab limitations Cypress always carried.

#### The State of JS 2025 survey (13,002 responses, fielded September 24 to November 10, 2025, published February 3, 2026) measures that shift with data: 91% satisfaction for Playwright, 72% for Cypress, and Jest below 70%. The same survey puts Astro 39 points ahead in meta-frameworks and Vite very close to webpack on adoption, with a 78-point satisfaction advantage. Where each tool stands in 2026: Vitest 5.1 is the stable line, maintained by VoidZero under the MIT license, with Vitest 4.1 in March 2026 and Vitest 5 betas since April; Angular 21 has already adopted it as the default runner. Playwright 1.61 is maintained by Microsoft under Apache 2.0, and Cypress 16 deprecated Electron as a test browser and ships `cy.prompt` in beta. Vitest 4 (October 2025) made browser mode stable and added visual regression with `toMatchScreenshot`.

```bash
# Vitest 5 + Playwright in 2026: installing a new project
npm install -D vitest@latest @vitest/browser-playwright @vitest/coverage-v8 playwright
npx playwright install --with-deps chromium firefox webkit

# Vitest covers unit and component tests; Playwright covers E2E
```

### The test pyramid in 2026, with real numbers

#### The test pyramid is not dead: it filled up with concrete tools. What changed is that there is no single answer for the component layer anymore. This is the split that keeps showing up in teams that measure:

| Layer | Recommended tool in 2026 | When not to use it |
| --- | --- | --- |
| **Unit** | Vitest (or Jest in legacy repos) | If you need assertions against the real DOM |
| **Component** | Vitest Browser Mode or Cypress component testing | If the logic does not depend on the browser |
| **E2E** | Playwright | If the flow brings no business value |
| **Agent tooling** | Playwright Test Agents, `playwright-cli`, Playwright MCP | If a person will read and maintain the test |
| **Visual** | aria snapshots, Playwright screenshots, Applitools, Percy | If the design changes every week |
| **Accessibility** | axe-core inside E2E and component tests | If your QA team already audits it |

#### The most useful benchmark I have from 2026: 209 integration tests in a single application, each tool with its own defaults. This is the table with the real cost:

| Tool | Environment | Tests passing | Local | CI test step | CI whole job | Line coverage |
| --- | --- | --- | --- | --- | --- | --- |
| Vitest (defaults) | jsdom, no browser | 204 of 209 | 8 s | 44 s | 1 min 07 s | 94.5% |
| Testing Library on Chrome | Chrome | 209 | 51 s | 57 s | 1 min 24 s | 97.9% |
| Cypress (defaults) | Chrome | 209 | 1 min 45 s | 4 min 49 s | 5 min 23 s | 97.7% |
| Playwright (5 workers local, 1 in CI) | Chrome | 209 | 1.9 min | 6 min 11 s | 7 min 51 s | 97.7% |

#### All three browser suites passed 209 of 209 without a single flaky test. Vitest was the fastest because jsdom paints nothing: no layout, no painting, no compositing. Honest conclusion: Vitest is the right tool for logic and for most components, and browser suites keep what genuinely needs a real engine.

- Median of a single component test (November 2, 2026): Testing Library on jsdom 126 ms, Vitest in browser mode 187 ms, Playwright 304 ms, Cypress 522 ms. The same 15 E2E tests: Playwright 6.1 s versus Cypress 14.7 s.

### Vitest in 2026: the setup that works

#### Three things make Vitest work in 2026 without duplicated config: it inherits your `vite.config.ts`, it runs ESM and TypeScript with no transform step, and in watch mode it reruns only the tests affected by your change. The new part is browser mode, stable since Vitest 4.

```typescript
// vitest.config.ts — Vitest 5 with browser mode (2026)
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

#### Browser mode needs a `provider`: `playwright`, `webdriverio` or `preview`. With `preview` you do not download browsers, you use the one you already have open, which is handy when debugging by hand. The config above runs your component tests in real Chromium, with Testing Library locators and Vite transforms on the fly.

```tsx
import { render, screen } from '@testing-library/react'
import { expect, it } from 'vitest'
import { PriceTag } from './PriceTag'

it('renders the total with discount', async () => {
  render(<PriceTag total={100} discount={0.1} />)
  await expect(screen.getByTestId('total')).toHaveTextContent('90')
})
```

#### And there is one difference that gets confused a lot: Vitest browser mode is NOT the same thing as Playwright component testing. Vitest runs the test inside the browser, so you keep its DX (instant watch, test in the editor, inline snapshots) and the test sees real browser APIs. Playwright component testing runs the test in Node and drives the browser remotely with its protocol, so you use Playwright locators but lose the Vite transform and need a server or a served build. For the cost of each one, measure it yourself: jsdom 126 ms, Vitest in browser 187 ms, Playwright 304 ms.

#### Since Vitest 4, browser mode includes visual regression with `toMatchScreenshot`, which compares screenshots against a baseline and fails when there are differences above the threshold you set. It is a real alternative to Applitools or Percy when what you need is catching appearance changes in your own components, and it runs in the same command as the rest of the suite.

### Playwright in 2026: setup, sharding and CI

#### Playwright drives the browser out-of-process, over a DevTools or WebDriver-style protocol. That is the technical reason its limits are different: no cross-origin restrictions, you can open several tabs and work with iframes without workarounds. It is exactly what Cypress could not solve without exceptions.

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

#### `fullyParallel` spreads the tests of a file across workers, `retries` absorbs intermittent failures without losing the signal, and the reporter with `trace: 'on-first-retry'` keeps a reproducible trace of the first failure: open it with `npx playwright show-trace` and you see every step, every network request and every screenshot. To split the job in several, Playwright sharding happens through the CLI, and the natural place for it is the GitHub Actions matrix:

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

#### Playwright's release cadence in 2026 explains why suites stay alive: 1.57 (November 2025) runs Chromium on Chrome for Testing builds, 1.58 (January 2026) adds the Speedboard timeline, 1.59 (April 2026) brings `page.screencast`, `browser.bind()`, `--debug=cli` and `await using`, 1.60 (May 2026) adds HAR recording through tracing, `locator.drop()`, page-level aria snapshots with `boxes` and `test.abort()`, and 1.61 (June 2026) adds virtual WebAuthn passkeys, `page.localStorage` and `page.sessionStorage` and new video modes.

### Migrating from Jest to Vitest and from Cypress to Playwright

#### Migrating from Jest to Vitest is, in most repositories, more of a configuration change than a code change. The order that works:

```bash
# From Jest to Vitest in an existing repository
npm install -D vitest@latest @vitest/ui
npx codemod jest/vitest   # rewrites jest.* calls to vi.* across your tests

# 1. jest.config.js -> vitest.config.ts, inheriting vite.config.ts
# 2. globals: true if you used Jest globals
# 3. jest.mock -> vi.mock, jest.fn -> vi.fn, jest.spyOn -> vi.spyOn
# 4. Drop ts-jest, babel-jest and the Jest transformers
# 5. Snapshots: rename __snapshots__ and regenerate with npx vitest -u
```

#### The Vitest API is a mirror of the Jest one, so the migration is mostly find and replace:

| Jest | Vitest | Note |
| --- | --- | --- |
| `jest.fn()` | `vi.fn()` | Mock functions |
| `jest.mock()` | `vi.mock()` | With `vi.hoisted()` if you need outer variables |
| `jest.spyOn()` | `vi.spyOn()` | Same |
| `jest.clearAllMocks()` | `vi.clearAllMocks()` | Clears recorded calls |
| `jest.resetAllMocks()` | `vi.resetAllMocks()` | Also resets implementations |
| `jest.useFakeTimers()` | `vi.useFakeTimers()` | With `vi.setSystemTime(new Date(...))` |
| `jest.advanceTimersByTime()` | `vi.advanceTimersByTime()` | Same |
| `jest.setTimeout(5000)` | `vi.setConfig({ testTimeout: 5000 })` | Or `testTimeout` in the config |
| `jest.requireActual()` | `await vi.importActual()` | It is async |
| `jest.requireMock()` | `await vi.importMock()` | It is async |
| `expect(x).toBe()` | `expect(x).toBe()` | Identical assertion API |
| `jest-environment-jsdom` | `environment: 'jsdom'` | Included in Vitest |

#### Migrating from Cypress to Playwright is more rewriting: the mental model changes. Cypress queues commands with an architecture that runs inside the browser; Playwright uses `await` and an explicit async API. The translation of the most used APIs:

| Cypress | Playwright | Note |
| --- | --- | --- |
| `cy.get('.item')` | `page.locator('.item')` | Auto-waiting locators |
| `cy.get('button').click()` | `await page.getByRole('button', { name: 'Submit' }).click()` | |
| `cy.wait(1000)` | `await expect(locator).toBeVisible()` | Never wait for time |
| `cy.intercept('GET', '/api/cart')` | `await page.route('**/api/cart', ...)` | With `route.fulfill({ json })` |
| `cy.get('.x').should('be.visible')` | `await expect(locator).toBeVisible()` | |
| `cy.request('/api')` | `await request.get('/api')` | `APIRequestContext` |
| `cy.fixture('user.json')` | `import user from './user.json'` | Or an MSW mock |
| `cy.session()` | `storageState` and a setup project | |
| `cy.clock()` | `vi.useFakeTimers()` or `page.clock` | |
| `cy.origin()` | Nothing: Playwright has no such limit | Cross-origin just works |

### AI agents and MCP in the test loop

#### Playwright splits the 2026 AI workflows into three pieces: the Playwright MCP server, which exposes the browser as tools for an agent; Test Agents, which generates tests from your application; and `playwright-cli`, to drive the browser from the terminal. On the Cypress side, `cy.prompt` moved to beta and is enabled by default since Cypress 15.13 (March 2026), so prompt-assisted testing is no longer a beta you have to opt into.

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

#### The real risk with AI-generated tests is not that they fail: it is that they pass for the wrong reason. An agent that navigates, clicks and waits for text produces tests that depend on the interface wording and on model timings. The way to keep that from costing you an incident is to eject the prompt into plain code as soon as the flow is discovered:

```typescript
// What an agent may leave behind (fragile: depends on the model and the wording)
await page.getByRole('button', { name: 'Click here' }).click()
await page.waitForTimeout(1500)

// What should land in your repository (deterministic and fast)
await page.getByTestId('checkout-submit').click()
await expect(page.getByTestId('order-confirmation')).toBeVisible()
```

#### The practical rule: use the agent to discover the flow, the selector and the edge case; use your own judgement to decide what lands in the repository. A generated test is a draft, not a deliverable.

### Honest trade-offs: when not to switch

#### Cypress is still the right call in some places, and it is worth saying so. Its component testing is mature, its plugin ecosystem is large, and in a team with a two-year-old stable suite migrating can cost more than it pays off. If you have no cross-origin or multi-tab problems and your CI is already green, there is no urgency. The signal that you should move is a different one: if your E2E tests break for reasons that are not bugs, or if every change takes half an hour to give you feedback.

#### jsdom fails silently, which is why Vitest browser mode matters. jsdom does not compute layout, does not paint, does not fire real keyboard and pointer events, and does not really resolve CSS `:has()` or `getBoundingClientRect()`. A test can pass in jsdom and fail in the browser because the component measures its width, or because an `IntersectionObserver` never fires. The rule: if the component depends on measurements, scrolling, focus or animations, test it in a real browser.

#### The cost of browser suites in CI is real and belongs on the table. In the 209-test measurement, the whole Playwright job took 7 min 51 s against 1 min 07 s for Vitest, and Cypress 5 min 23 s. Add the browser download and the limit shows up in large repositories. Two mitigations: sharding to spread the work, and keeping the E2E suite short, with 15 to 40 tests covering the flows that make money. And the most expensive mistake of all is over-mocking: if you replace the router, the HTTP client, the store and the clock, the test no longer tests your application, it tests your mock. Mock the external boundaries, never the logic you want to verify.

#### Two concrete warnings when migrating: Vitest does not carry over Jest-only plugins or the React Native preset, and native ESM in Jest still needs an experimental Node flag. If your repository depends on either, plan that part separately.

### Practical checklist

#### If you are going to migrate, this is the short list, in order:

- **Audit your current suite**: count how many tests you have per layer and how long each layer takes in CI. Without that number you cannot defend the change.
- **Install Vitest in unit mode** and move only the pure unit tests. It is the cheapest change and the one that pays off most often.
- **Turn on Vitest browser mode** for the components that depend on the real DOM, starting with the ones that already fail in jsdom.
- **Migrate one E2E flow from Cypress to Playwright**, not twenty. Use `cy.intercept` as your search term: where there are intercepts, there are behaviour differences.
- **Configure sharding** from day one if the E2E suite runs past a few minutes, and set `trace: 'on-first-retry'` to debug failures.
- **Eject AI prompts into code** before merging any generated test. No `waitForTimeout`, stable `data-testid` attributes.
- **Publish the cost**: tests per layer, CI minutes and the percentage of flaky failures. Without data, the team debate is opinion.

### Conclusions

#### Testing in 2026 is not solved by one tool, but by a clear assignment of layers: Vitest for logic and components (with browser mode stable since Vitest 4 and the 5.1 line already shipping), Playwright for E2E and for the flows an agent needs to be able to touch, and a person deciding what lands in the repository. The Playwright vs Cypress debate in 2026 is less about features and more about cost: Playwright wins on speed, on limits that will not annoy you, and on the fact that its agent ecosystem is already in production; Cypress still wins on mature component testing and on the inertia of teams that already have it.

#### If your project is new, the decision is easy: Vitest + Playwright, and do not look back. If you already have Jest or Cypress, do not migrate for fashion: migrate on concrete signals, layer by layer, starting with the unit tests, and keep Cypress where it works for you. The mistake of 2026 is not using the old tool, it is running both at once without knowing why.
