---
title: "Web Development"
subtitle: "Svelte 5 and SvelteKit 3: the complete stack for production in 2026"
description: "Svelte 5 and SvelteKit 3 in 2026: runes, SSR streaming, form actions, loaders and adapters. A complete guide with real code and a comparison against React and Next.js."
date: "25 November 2026"
image: "./svelte-5-sveltekit-2026.svg"
icon: "./svelte-icon.svg"
language: "js"
---

![Svelte 5 and SvelteKit 3 in 2026](./svelte-5-sveltekit-2026.svg)

# Svelte 5 and SvelteKit 3:
## the complete stack for production in 2026

25 November 2026

#### Svelte 5 and SvelteKit 3 in 2026: runes, SSR streaming, form actions, loaders and adapters. A complete guide with real code and a comparison against React and Next.js.

### Why Svelte, and why now

#### Svelte is not another UI library: it is a compiler. Instead of shipping a runtime that reconciles a virtual DOM tree in the browser, Svelte turns your components into JavaScript that manipulates the DOM directly. Svelte 5, released on October 22, 2024, was a ground-up rewrite that the team described as the most significant release in the project's history.

#### The practical difference is not cosmetic: there is no reconciliation, there is no hydrating a full tree at runtime, and the code that reaches the browser is the minimum the task needs. In a reference app the compressed bundle is around **9.7 KB**, compared to **51.4 KB** for React and **23.3 KB** for Vue.

#### The 2026 numbers explain why Svelte is back on the table:

- **26.6M** downloads of `svelte` in the 30 days to October 18, 2026, up **219%** year over year; `@sveltejs/kit` reached **12.6M**, up **359%**.
- **88,100** GitHub stars for `svelte` and **20,800** for `sveltejs/kit`, with **$309,844** raised on Open Collective to fund the team full time.
- State of JS 2025 (13,002 responses, published on February 3, 2026) puts Svelte at **27% usage** and **86% satisfaction**, and the retention figure the survey attributes to runes sits at around **91%**.
- Stack Overflow 2022-2025: Svelte tops the most admired web frameworks list for the fourth consecutive year, with **62.4%** admiration on **7.2%** usage. Villa Plus documented **40%** less update time on data-heavy dashboards.

#### Svelte is not for everyone. If your team is large, has React spread across dozens of services, and runs a hiring pipeline that produces React developers, migrating in 2026 does not pay off: the opportunity cost outweighs the saved bytes. Svelte genuinely performs on content sites, marketing pages, internal dashboards, small SaaS products, and teams where one person can maintain the entire frontend.

### Runes: the reactivity model in Svelte 5

#### Runes are compiler keywords that start with `$`. `$state` declares reactive state, `$derived` declares a computed value, `$effect` synchronizes with the outside world, and `$props` declares the component props. They are explicit and typed, they replace Svelte 4's implicit `$:` reactive statements, and for the first time they work outside components.

```svelte
<script>
  let count = $state(0);
  let doubled = $derived(count * 2);

  $effect(() => {
    console.log('count changed to', count);
  });
</script>

<button onclick={() => count++}>{count} → {doubled}</button>
```

#### `$derived` is read-only and recomputes when one of its dependencies changes. `$effect` runs after rendering and only in the browser: it tracks only the dependencies you read inside it, so there are no dependency arrays to maintain. `$props` replaces `export let`, and snippets replace slots.

```typescript
<script lang="ts">
  interface Props {
    title: string;
    items: string[];
    footer?: import('svelte').Snippet;
  }

  let { title, items, footer }: Props = $props();
</script>

<h2>{title}</h2>
<ul>{#each items as item (item)}<li>{item}</li>{/each}</ul>
{#if footer}{@render footer()}{/if}
```

#### Event handlers are plain props (`onclick` instead of `on:click`), so a component exposes a typed callback with no special syntax. To share state between components, runes need a `.svelte.js` or `.svelte.ts` module: a plain `.ts` file does not compile, because the compiler only recognises runes in those two formats.

```typescript
// src/lib/cart.svelte.ts
export class Cart {
  items = $state<{ id: string; qty: number }[]>([]);
  total = $derived(this.items.reduce((sum, i) => sum + i.qty, 0));

  add(id: string, qty = 1) {
    this.items.push({ id, qty });
  }
}

export const cart = new Cart();
```

#### A practical note about AI: assistants still generate Svelte 4 syntax in 2026. If you ask for Svelte 5 and do not mention runes, you may well get `export let` and `$:` back. Prompting explicitly with "use runes" or pointing at the runes API documentation fixes it almost every time.

### SvelteKit 3: routing and data loading

#### SvelteKit 3, released on October 1, 2026 alongside the `sv` CLI 1.0, keeps file-based routing: `src/routes/blog/[slug]/+page.svelte` is a route and its subroutes are folders. What changes is the configuration, because `svelte.config.js` is no longer supported and everything now lives in `vite.config.ts`.

#### `load` is the data loading function. The server variant (`+page.server.ts`) runs on the server only, has access to cookies, headers and the database, and never leaks secrets to the client. The universal variant (`+page.ts`) runs on the server during the first render and in the browser on every navigation, so it can only use public data.

```typescript
// src/routes/blog/[slug]/+page.server.ts
import { error } from '@sveltejs/kit';
import type { PageServerLoad } from './$types';

export const load: PageServerLoad = async ({ params, url, locals }) => {
  const post = await db.posts.findBySlug(params.slug);

  if (!post) error(404, { message: 'Post not found' });

  return {
    post,
    comments: db.comments.list(post.id), // promise: streamed
    page: url.searchParams.get('page') ?? '1',
    user: locals.user
  };
};
```

#### `params`, `url` and `locals` arrive on the `load` event, and what you return reaches the component as the `data` prop. For real streaming, the stable route is to return an unresolved promise and consume it with `{#await}`: the base HTML reaches the browser immediately and the rest is injected afterwards.

```svelte
<script lang="ts">
  import type { PageProps } from './$types';

  let { data }: PageProps = $props();
</script>

<svelte:head><title>{data.post.title}</title></svelte:head>

<h1>{data.post.title}</h1>
<p>{data.post.body}</p>

{#await data.comments}
  <p>Loading comments…</p>
{:then comments}
  <ul>{#each comments as comment (comment.id)}<li>{comment.body}</li>{/each}</ul>
{:catch error}
  <p>Comments could not be loaded.</p>
{/await}
```

#### `await` inside markup has existed since Svelte 5.36, but it is still experimental: you have to enable `compilerOptions.experimental.async`. Use it with care, because during server rendering Svelte resolves those expressions before closing the response, so it does not replace streaming through `{#await}`.

```typescript
// src/routes/blog/+page.ts
import type { PageLoad } from './$types';

export const load: PageLoad = async ({ data, fetch, depends }) => {
  depends('app:related');
  const related = await fetch('/api/posts/related').then((r) => r.json());
  return { ...data, related };
};
```

#### In SvelteKit 3, `$app/stores` is removed: the replacement is `$app/state`, with `page`, `navigating` and `updated` as reactive objects rather than stores. `invalidateAll` is deprecated in favour of `refreshAll`, and there are new modules such as `$app/manifest` and `$app/env` (formerly `$app/environment`). `sv migrate sveltekit-3` rewrites most of these changes for you.

### Form actions and progressive enhancement

#### A form action is a server-side function that receives a `FormData` and returns data or a validation error. The HTML you submit is a plain `<form method="POST">`, not a `fetch` call. That is the important difference: if the JavaScript never loads, the form still works.

```typescript
// src/routes/contact/+page.server.ts
import { fail } from '@sveltejs/kit';
import type { Actions } from './$types';

export const actions: Actions = {
  // Default action: the form posts to the same URL
  default: async ({ request, locals }) => {
    const data = await request.formData();
    const email = String(data.get('email') ?? '');

    if (!email.includes('@')) return fail(400, { email, error: 'Invalid email address' });

    await db.messages.create({ email, userId: locals.user?.id });
    return { success: true };
  },

  // Named action: the form posts to ?/subscribe
  subscribe: async ({ request }) => {
    await db.subscribers.create(String((await request.formData()).get('email')));
    return { subscribed: true };
  }
};
```

#### `use:enhance` turns that native submission into a no-reload experience: it intercepts the `submit`, sends the data through `fetch` and applies the response to the page. If the JavaScript fails, the browser performs the normal submission. That is the progressive enhancement contract in SvelteKit, and it works like React Server Actions, with less ceremony.

```svelte
<script lang="ts">
  import { enhance } from '$app/forms';
  import type { PageProps } from './$types';

  let { form }: PageProps = $props();
  let submitting = $state(false);
</script>

<form
  method="POST"
  use:enhance={() => {
    submitting = true;
    return async ({ update }) => {
      await update();
      submitting = false;
    };
  }}
>
  <input name="email" type="email" required />
  {#if form?.error}<p role="alert">{form.error}</p>{/if}
  <button disabled={submitting}>{submitting ? 'Sending…' : 'Send'}</button>
</form>
```

#### Why form actions beat mutating from the client in 2026: the endpoint is the same one the native HTML uses, validation lives on the server next to the data model, there is no second code path to maintain, and an entire category of "it works with JavaScript but not without it" bugs disappears. The cost is that every mutation needs a named action and a way to display the result, and that in SvelteKit 3 the error response uses the HTTP status you pass to `fail(...)` instead of a generic `200`.

### Adapters, deployment and the sv CLI

#### The `sv` CLI reached 1.0 on the same day as SvelteKit 3 and is the official way to create and maintain projects. It brings a system of official add-ons: Tailwind, ESLint, Prettier, Vitest, Playwright, Drizzle, Storybook, mdsvex, Paraglide, and also an add-on for AI tooling.

```bash
# Scaffold a new project and add official add-ons
npx sv create mi-app
npx sv add tailwindcss eslint vitest playwright

# Type-check, migrate and build
npx sv check
npx sv migrate sveltekit-3 --tasks all --confirm
npm run build
```

#### The adapter decides what artifact the build produces. In SvelteKit 3 the configuration no longer lives in `svelte.config.js`: it is passed to the `sveltekit()` plugin inside `vite.config.ts`. The first-party adapters are `adapter-node`, `adapter-static`, `adapter-cloudflare`, `adapter-vercel`, `adapter-netlify` and the new `adapter-bun`.

```typescript
// vite.config.ts
import adapter from '@sveltejs/adapter-node';
import { sveltekit } from '@sveltejs/kit/vite';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [
    sveltekit({ adapter: adapter(), compilerOptions: { experimental: { async: true } } })
  ]
});
```

#### `adapter-static` generates plain HTML for a static site, `adapter-node` produces a Node server you can run in any container, and `adapter-cloudflare` gives you Workers at the edge. Two honest caveats: `adapter-vercel` dropped support for the `edge` runtime in SvelteKit 3, and `adapter-node` now bundles with rolldown and serves static assets from a list recorded at build time, so files you add afterwards are not served.

#### The `$lib` alias is gone and becomes `#lib`, a standard Node subpath import declared in the `package.json`. That removes the clash between the framework alias and the one from your own dependencies.

```json
{
  "type": "module",
  "imports": {
    "#lib": "./src/lib/index.js",
    "#lib/*": "./src/lib/*"
  },
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "check": "sv check"
  }
}
```

#### Checklist to start a SvelteKit 3 project this week:

- Run `npx sv create mi-app` and pick the minimal TypeScript project, with no extra dependencies.
- Add only what you will use: `npx sv add tailwindcss eslint vitest`, and nothing else on day one.
- Configure the adapter in `vite.config.ts` before you write business logic, not at the end.
- Put data in the server `load` and mutations in form actions from the first screen.
- Run `npx sv check` in the pre-commit hook: `svelte-check` catches runes used outside a valid module before the browser does.

### Svelte vs React and Next.js in 2026

#### If you are comparing complete stacks rather than libraries in isolation, the wrong question is "Svelte or React?". The right one is "SvelteKit or Next.js", because most of the cost of a modern frontend sits in routing, rendering and the data layer, not in component syntax.

| Criterion | Svelte 5 + SvelteKit 3 | React 19 + Next.js 16 | Vue 3.6 + Nuxt 4 |
|---|---|---|---|
| Rendering | Direct DOM, no virtual DOM | Virtual DOM | Virtual DOM, with optional Vapor Mode |
| Reactivity | Runes: `$state`, `$derived`, `$effect` | Hooks and React Compiler | `ref`, `reactive`, `computed` |
| Reference app bundle | 9.7 KB compressed | 51.4 KB | 23.3 KB |
| npm downloads (30 days to Oct 2026) | 26.6M `svelte`, 12.6M `kit` | 772.2M `react` | ~15.9M weekly `vue` |
| Usage (Stack Overflow 2025) | 7.2% | 44.7% | 17.6% |
| Satisfaction (State of JS 2025) | 86% | 72% | 84% |
| Hiring | Difficult | Easy | Moderate |
| Where it wins | Content, marketing, small SaaS | Large product, enterprise | Vue teams with IaC and SSR |

#### The fuller context matters. React still dominates hiring and usage, so for your CV and for finding teammates it is the safest bet. Astro leads meta-framework satisfaction by roughly 39 percentage points over Next.js, which says more about the stack than about the competing scaffolding. SolidJS has held the highest front-end satisfaction for five consecutive years on around 10% usage. The honest comparison with React is about DX and cost, not features: in Svelte state is a `let`, handlers are props, and there is no `useMemo` to maintain. Against Next.js, the difference is one of platform: SvelteKit does not give you a server component framework with per-segment caching, it gives you an HTTP server with streaming rendering, and that is simpler, not more powerful.

### Reactivity compared: Solid, Svelte 5, Vue 3.6 and Angular 21

#### The four models competing for the same slot solve the "do not render more than needed" problem in four different ways. Understanding how they differ is more useful than memorising each syntax.

| Model | Svelte 5 | SolidJS | Vue 3.6 | Angular 21 |
|---|---|---|---|---|
| Reactive unit | Explicit runes | Signals | `ref`, `reactive`, `computed` | Signals |
| Virtual DOM | No | No | Yes, unless Vapor Mode | No |
| Change detection | Automatic | Automatic | Automatic | Automatic, zoneless by default |
| Memoization | Manual, with `$derived` | Automatic | Automatic | Automatic |
| Shared state | `.svelte.js` module | Context or stores | `provide`/`inject` | Services and injection |
| Learning curve | Low-medium | Medium | Low | High |

#### Vue 3.6, in release candidate since July 18, 2026, added **Vapor Mode**: opt-in components compiled straight to DOM operations, with no virtual DOM, and it rebuilt `@vue/reactivity` on the **alien-signals** algorithm. That is the signal that Vue is heading in Svelte's direction, but with an opt-in and a much larger ecosystem behind it. Angular 21 made **zoneless** change detection the default, dropped zone.js from new apps and added Signal Forms: that is a significant architectural jump in a framework with a very large codebase and a long migration path, so it is worth looking at with perspective rather than comparing point by point with Svelte 5.

#### The practical conclusion: if you come from React, the shortest mental distance to Svelte 5 is through Solid, and the most comfortable one to Vue is through Angular. Svelte sits in between: simpler syntax than Angular, finer granularity than React.

### Migrating from React to Svelte

#### The translation is not mechanical, but the mental map is small. What really changes is when each thing runs: in React you decide when a value is computed, in Svelte you declare which value depends on which.

| React | Svelte 5 | Note |
|---|---|---|
| `useState` | `$state` | State is a plain variable, not a setter |
| `useMemo` | `$derived` | Recomputes on its own, no dependency array |
| `useCallback` | Plain function | The compiler does not need you to memoize it |
| `useEffect` | `$effect` | Not an exact equivalent, see below |
| `useContext` | `setContext` / `getContext` | Still context, not a hook |
| `useRef` | Plain `let` with `$state` | Without assignments, it does not trigger updates |
| JSX | Svelte markup | One single file with script, markup and styles |

```tsx
import { useEffect, useMemo, useState } from 'react';

export function Counter() {
  const [count, setCount] = useState(0);
  const doubled = useMemo(() => count * 2, [count]);

  useEffect(() => {
    console.log('count changed to', count);
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>{count} → {doubled}</button>;
}
```

#### The Svelte equivalent is exactly the counter from the runes section above: `useState` becomes `$state`, `useMemo` becomes `$derived` and `useEffect` becomes `$effect`, with no `useMemo` to memoize and no dependency arrays to maintain. These are the mistakes you will hit in the first week of migrating from React to Svelte:

- **`$effect` is not `useEffect`.** It takes no dependency array and does not run on the server. Use it to sync with the outside world, not to derive data.
- **Do not write state inside an `$effect`.** It causes infinite update loops. If the value is computed, use `$derived`; if the effect has to mutate, do it in the event handler.
- **Runes outside a component need a `.svelte.js` module** (or `.svelte.ts`). A plain `.ts` file does not compile, and the error is not intuitive.
- **Handlers are props.** Svelte 4's `on:click` becomes `onclick`, and a child component declares `onclick` inside `$props()`.
- **Global state is not a store by default.** The closest thing to Redux or Zustand is a `.svelte.ts` module with exported `$state`, or `setContext` for per-tree state.

#### A migration order that works: start with the presentational components, which are the most mechanical, and leave the data layer for last. Reworking `load` and form actions is a redesign of the fetching architecture, not a translation, and it is worth doing with the whole team in the room.

### Conclusions

#### Svelte is ready for production in 2026, with two conditions. The first is that you accept a smaller ecosystem: there are fewer UI libraries, fewer examples and fewer Stack Overflow answers. The second is that your team can learn a new reactivity model, a matter of weeks. For content, marketing, small SaaS and dashboards, SvelteKit 3 is probably the best ratio of performance to complexity available in JavaScript today: the numbers back that up, with 26.6M monthly downloads, 219% year-over-year growth, and a bundle that lands at less than a fifth of React's.

#### For a large company with React already settled, the honest recommendation is not to migrate. Use Svelte on your next greenfield project if you want to evaluate the stack, or in embedded widgets where bundle size genuinely matters, and leave React where it is. The rational decision is not the best technology, it is the best one for your team and your product.

#### What you should not do is start with the experimental features. Remote functions are still behind an experimental flag (`experimental.remoteFunctions`), and although they now let remote commands receive `File` objects directly without hand-wrapping them in `FormData`, they are not the foundation to build a product on in 2026. Stick to `load` and form actions, which are stable, and leave the experimental features for the edges.
