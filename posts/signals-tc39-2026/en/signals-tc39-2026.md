---
title: "Web Development"
subtitle: "Signals in JavaScript: fine-grained reactivity comes to the language"
description: "Signals in JavaScript: the Stage 1 TC39 proposal, how they work in Solid, Svelte 5, Angular and Vue 3.6, and how to adopt fine-grained reactivity in React today."
date: "02 December 2026"
image: "./signals-tc39-2026.svg"
icon: "./signals-icon.svg"
language: "js"
---

![Signals in JavaScript and the TC39 proposal](./signals-tc39-2026.svg)

# Signals in JavaScript:
## fine-grained reactivity comes to the language

02 December 2026

#### Signals in JavaScript: the Stage 1 TC39 proposal, how they work in Solid, Svelte 5, Angular and Vue 3.6, and how to adopt fine-grained reactivity in React today.

### What a signal is: the whole idea in 30 lines

#### A signal is a value with a getter and a setter. When a piece of the UI reads that value through the getter, the signal records "this effect depends on me". When the setter runs, exactly those effects re-run and nobody else does. The dependency graph builds itself, from the reads.

#### That is the whole thing. There is no secret algorithm: it is dependency tracking. And that tracking is what turns an update from "re-render a component and diff the DOM" into "update a single DOM node".

```typescript
// The whole idea of a signal, without a framework. ~30 lines.
// 1. A Set holds who depends on each signal.
// 2. The getter registers the effect that is currently running.
// 3. The setter invalidates only the dependents.

type Effect = () => void;

class Signal<T> {
  private value: T;
  private dependents = new Set<Effect>();
  private activeEffect: Effect | null = null;

  constructor(initial: T) {
    this.value = initial;
  }

  get(): T {
    if (this.activeEffect) this.dependents.add(this.activeEffect);
    return this.value;
  }

  set(next: T) {
    if (Object.is(next, this.value)) return;
    this.value = next;
    // Copy: an effect can add or remove dependents while it runs.
    for (const dependent of [...this.dependents]) dependent();
  }
}

// The "context" that knows which effect is running right now.
let current: Effect | null = null;

function effect(fn: Effect) {
  const run = () => {
    const previous = current;
    current = run;
    try {
      fn();
    } finally {
      current = previous;
    }
  };
  run();
  return run;
}

const count = new Signal(0);
const doubled = new Signal(0);

effect(() => {
  doubled.set(count.get() * 2);
});

count.set(5);
console.log(doubled.get()); // 10 — only the effect that read `count` re-ran
```

#### The detail that makes it all work: the `Object.is` comparison and the copy of the dependents set. If a signal does not change value, it **invalidates nothing**. If an effect unsubscribes, it has to be removable from the `Set` during the iteration itself, which is why we iterate over a copy.

#### This example is a simplification: real frameworks add **lazy evaluation** (`computed` values are not recalculated until someone reads them), **caching**, **write batching** and **scheduling systems**. But the semantics are the same.

### The three reactivity paradigms (and why signals came back)

#### There are three different ways of deciding what has to be updated when state changes, and every major framework picked one.

| Paradigm | How it decides what to update | Example |
| --- | --- | --- |
| **Dirty checking** | Re-evaluates every binding and compares it with the previous value | AngularJS, Angular with Zone.js |
| **Re-render and diff** | Re-runs the component function and diffs the virtual DOM | React |
| **Dependency tracking** | Records which state each piece of UI reads and updates only that | Solid, Vue, Svelte 5 |

#### Dirty checking is simple but pays a constant cost: AngularJS walked every binding in the tree on every change-detection cycle. For a large app, that hot zone gets expensive fast.

#### Re-render and diff is predictable and very flexible, but pays a cost proportional to the size of the re-rendered subtree: when state changes, React re-runs the component, produces a new virtual tree and compares it with the old one to find out which nodes to touch. It works, it is the basis of half the ecosystem, and it is also the source of some of React's performance problems in large apps.

#### Dependency tracking inverts the problem: instead of discovering what changed *after the fact*, it records the dependencies *while rendering*. The result is that the granularity of an update is **a single DOM node**, not a component or a tree.

```typescript
// React: state lives above, the re-render happens below.
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

// Solid: every read registers its dependency precisely.
function Counter() {
  const [count, setCount] = createSignal(0);
  return <button onClick={() => setCount(count() + 1)}>{count()}</button>;
  // On click, only the text node updates. No VDOM, no diff.
}
```

#### The practical consequence is that **in Svelte 5 and Solid, components run once**. They do not re-run when state changes: what re-runs are the fine-grained effects the compiler generated. That is why Svelte 5 and Solid need no virtual DOM: there is nothing to diff.

#### And that is why signals are back in force in 2026: because **all** the major frameworks converge on the same model. Angular consolidated signals and in Angular 21 made zoneless change detection the default, dropping zone.js. Vue 3.6 rewrote `@vue/reactivity` on top of the **alien-signals** algorithm and preps **Vapor Mode**, which compiles components to direct DOM operations with no VDOM. Svelte 5 uses runes, which are compiled signals. Solid was the pioneer. And Preact, Qwik, MobX, RxJS and Ember all use the same pattern under a different name.

### The TC39 proposal: Stage 1 and what that actually means

#### There is a formal proposal to bring signals into the language: **`tc39/proposal-signals`**. It entered **Stage 1 on the April 2024 TC39 agenda** and it is **still at Stage 1 in December 2026**. That means the committee believes the problem is worth solving, but that **the design can still change substantially**: the API is not frozen and there is no final specification text.

#### The proposal was built with design input from the authors and maintainers of **Angular, Bubble, Ember, FAST, MobX, Preact, Qwik, RxJS, Solid, Starbeam, Svelte, Vue and Wiz**. The historical parallel is explicit: the model resembles **Promises/A+**, the process that eventually led to the standardisation of Promises in ES2015.

#### The proposed API has three pieces, and one deliberate absence:

```typescript
// The surface TC39 proposes (Stage 1, 2026).
// Note: there is NO `effect` in the proposal.

const count = new Signal.State(0);                       // mutable state
const doubled = new Signal.Computed(() => count.value * 2); // derived value

const watcher = new Signal.subtle.Watcher((signal) => {
  // Called when a dependency changes.
  // The watcher decides *when* to re-run: that is a framework concern.
});

watcher.watch(() => doubled.value);
```

#### The three details that matter:

- **`Signal.State` and `Signal.Computed`** bring automatic dependency tracking, lazy evaluation and caching. A `Computed` only recalculates when someone reads it and its value has changed.
- **There is no built-in `effect`.** Effects and their *scheduling* (when they run, in which microtask, how writes are batched) depend on each framework's render cycle. The proposal only exposes the low level: **`Signal.subtle.Watcher`**.
- **The goal is interoperability**, not convenience for application code. A signal created in Solid could be tracked by a Vue component, and DevTools could visualise the graph regardless of framework. The proposal provides **the graph, not a framework API**.

#### You can touch the proposal today with the **`signal-polyfill`** package (version 0.2 as of October 2026). Its README explicitly marks it as **not suitable for production**: use it to understand the model and to experiment, not to depend on it in a product. No browser or JavaScript runtime ships a native `Signal` yet.

```bash
npm install signal-polyfill
```

```typescript
// Experimental: touch the proposed API without switching frameworks.
import { Signal } from 'signal-polyfill';

const total = new Signal.State(0);
const label = new Signal.Computed(() => `Total: ${total.value}`);
console.log(label.value); // "Total: 0"
```

### Signals in every framework: the same idea, five names

#### This is the table the proposal quotes most, because it shows the convergence is already a fact and not a prediction:

| Framework / library | Create | Derive | Effect |
| --- | --- | --- | --- |
| Solid | `createSignal(0)` | `createMemo(() => …)` | `createEffect(() => …)` |
| Angular | `signal(0)` | `computed(() => …)` | `effect(() => …)` |
| Vue | `ref(0)` | `computed(() => …)` | `watchEffect(() => …)` |
| Preact Signals | `signal(0)` | `computed(() => …)` | `effect(() => …)` |
| Svelte 5 (runes) | `$state(0)` | `$derived(…)` | `$effect(() => …)` |
| MobX | `observable(…)` | `computed(…)` | `autorun(…)` |
| Qwik | `useSignal(0)` | `useComputed$(…)` | `useTask$(({ track }) => …)` |
| TC39 proposal | `new Signal.State(0)` | `new Signal.Computed(() => …)` | none built-in (uses a `Watcher`) |

#### **Solid** was the pioneer: `createSignal` returns an accessor and a setter, and the framework registers the dependencies of every expression evaluated inside the component.

```typescript
// Solid: the getter registers the dependency.
import { createSignal, createMemo, createEffect } from 'solid-js';

const [count, setCount] = createSignal(0);
const doubled = createMemo(() => count() * 2);

createEffect(() => {
  console.log('the derived value is', doubled());
});

setCount(5); // only the effect that read `doubled` re-runs
```

#### **Svelte 5** exposes signals as *runes*, which is the syntax the compiler turns into the dependency graph. The key difference with Solid is that Svelte does not re-run the component: the compiler emits the DOM update code directly.

```svelte
<!-- Svelte 5: explicit, typed runes -->
<script>
  let count = $state(0);
  let doubled = $derived(count * 2);

  $effect(() => {
    console.log('count is now', count);
  });
</script>

<button onclick={() => count++}>{count} → {doubled}</button>
```

#### Outside components, runes need a **`.svelte.js`** module. This detail is often forgotten and breaks many migration attempts.

```javascript
// src/stores/cart.svelte.js — runes outside a component
export const cart = $state({ items: [], total: 0 });

export function addItem(item) {
  cart.items.push(item);              // deep reactivity on objects
  cart.total = cart.items.reduce((sum, i) => sum + i.price, 0);
}

// In a component:
import { cart, addItem } from './cart.svelte.js';
```

#### **Angular** brings signals to the template language and, in **Angular 21**, made zoneless change detection the default: zone.js was dropped from new applications and **Signal Forms** were added.

```typescript
// Angular 21: signals + zoneless by default.
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-cart',
  template: `
    <p>Total: {{ total() }}</p>
    <button (click)="add()">Add</button>
  `,
})
export class CartComponent {
  items = signal<{ price: number }[]>([]);
  total = computed(() => this.items().reduce((s, i) => s + i.price, 0));

  constructor() {
    effect(() => {
      localStorage.setItem('cart', JSON.stringify(this.items()));
    });
  }

  add() {
    this.items.update((items) => [...items, { price: 10 }]);
  }
}
```

#### **Vue** keeps `ref` and `computed`, but **Vue 3.6** (release candidate on July 18, 2026, beta in October 2026) changed two things at the core: it rewrote `@vue/reactivity` on the **alien-signals** algorithm, and it prepares **Vapor Mode**, which compiles the components that opt in into imperative DOM operations, with no virtual DOM.

```typescript
// Vue 3.6: the public API is unchanged, the engine underneath is not.
import { ref, computed, watchEffect } from 'vue';

const count = ref(0);
const doubled = computed(() => count.value * 2);

watchEffect(() => {
  console.log(doubled.value);
});
```

### The mistakes that bite teams when they adopt signals

#### **1. Deep versus shallow.** This is the biggest difference between frameworks and the source of the most confusing bugs. Vue (`reactive()`) and Svelte 5 (`$state` with objects) have **deep** reactivity: mutating a nested property notifies the reader. Solid offers the same through `createStore`. **Angular and Preact are shallow** — you have to **replace** the object instead of mutating it.

```typescript
// Angular / Preact: shallow. Mutating notifies nothing — you must replace.
this.items.push(item);              // WRONG: nothing fires
this.items = [...this.items, item]; // RIGHT: replaces the reference

// Vue / Svelte: deep. Mutating does notify.
cart.items.push(item);              // RIGHT: notifies
```

#### **2. Writing state inside an effect creates loops.** This is the number one mistake when migrating. An effect that *writes* to a signal it also *reads* feeds itself indefinitely.

```typescript
// WRONG: the effect reads `total` and writes `total`.
$effect(() => {
  total = items.length * 10;   // the effect fires again
});

// RIGHT: derivation, so no effect and no loop.
let total = $derived(items.length * 10);
```

#### **3. `$effect` is not `useEffect`.** React's `useEffect` runs after render and is cleaned up by the function it returns. `$effect` re-runs every time its dependencies change, and for that you need an explicit `cleanup`.

```svelte
<script>
  let id = $state(1);

  $effect(() => {
    const timer = setInterval(() => console.log(id), 1000);
    return () => clearInterval(timer); // explicit cleanup
  });
</script>
```

#### **4. Reading a signal inside an effect turns it into a dependency.** If the effect reads `theme` only to compare it, that read still registers the dependency. Sometimes that is what you want; other times you need to read outside the effect.

#### **5. Write batching.** Vue batches in a microtask; Svelte 5 and Angular schedule effects instead of running them synchronously, so several writes in the same tick are batched automatically. If you come from React and expect one effect per write, you will see fewer executions than you expect. That is not a bug: it is the difference between a pull-based model with batching and a push-based one.

### Adopting fine-grained reactivity in React today

#### React is still virtual-DOM based, and its route to fine granularity is twofold: the **React Compiler**, which memoises automatically and makes many `useMemo`/`useCallback` calls unnecessary, and **`useSyncExternalStore`**, which lets you consume an external signal store from anywhere in the tree.

```typescript
// React + an external signals store, with no tearing.
import { useSyncExternalStore } from 'react';
import { signal } from 'some-signals-lib';

const count = signal(0);

function useCount() {
  return useSyncExternalStore(
    (onChange) => count.subscribe(onChange),   // subscribe
    () => count.get(),                        // snapshot
    () => count.get()                         // server snapshot
  );
}

function Counter() {
  const value = useCount();
  return <button onClick={() => count.set(value + 1)}>{value}</button>;
}
```

#### The practical rule: **do not rewrite your app in signals to make it better**. Signals only pay off when state changes **very often** and affects **many places**: text input with live validation, drag and drop, scroll and infinite scroll, animations, canvas, dashboards with streaming data. In those cases React's reconciliation work is paid over and over.

#### For page-level state (routing, server data, whether a modal is open), a pull-based model with TanStack Query or plain `useState` is still simpler and good enough. Migrating to fine-grained reactivity there is cost without return.

```typescript
// WRONG: you do not need signals for this.
const [isOpen, setIsOpen] = useState(false);

// RIGHT: nor here.
const { data } = useQuery({ queryKey: ['posts'], queryFn: fetchPosts });
```

#### And if your team is already on React and the bottleneck is rendering, the sensible order is: React Compiler first, then `useSyncExternalStore` for high-frequency state, and only then consider a Solid island or a `<canvas>` for the parts that genuinely need fine granularity.

### Should you wait for TC39 or start today?

#### The short answer: **start today with the signals your framework ships, and keep an eye on TC39**. The proposal is at Stage 1; the API can change; no runtime ships it; the polyfill is not for production. Making architectural decisions on a Stage 1 proposal is a mistake.

#### The long answer has three important nuances:

- **The proposal is the graph, not the API.** When it reaches Stage 2 or 3, what gets standardised is the interoperability primitive between frameworks. Your application code will keep using Angular's `signal()`, Svelte's `$state` or Solid's `createSignal`. The proposal will not force you to rewrite anything.
- **The interoperability payoff is real.** A signal created in a state library could be tracked by a component in another framework, and DevTools could draw the graph independently of the framework. That lowers the cost of maintaining your own state library and makes shared state across micro-frontends possible.
- **Stage 1 means "exploring the problem space"**. The committee has not yet picked a preferred design. What is certain is that the problem is recognised as real and that there is consensus it deserves a standard primitive.

#### The realistic roadmap:

| Moment | What to expect | What to do |
| --- | --- | --- |
| 2026 (now) | Stage 1, experimental polyfill | Use your framework's signals; do not depend on the polyfill |
| 2027+ | Possible Stage 2/3 with specification text | Evaluate adopting the standard API for new code |
| Stage 4 | Included in an ECMAScript edition | Gradual migration, no urgency |

#### If you want to follow the proposal closely, the reference points are the `tc39/proposal-signals` repository and the **TC39 Atlas**, which mirrors the synchronised state of proposals. The `signal-polyfill` package is the cheapest way to understand the model before it freezes.

### A practical checklist to start with signals

#### If you are coming from React or a classic framework, this is the lowest-friction path:

- [ ] **Pick one zone, not your whole app.** A high-frequency component (input, drag, scroll) is the natural candidate.
- [ ] **Use the API of the framework you already have**, not a new library. Angular `signal()`, Vue `ref()`, Svelte `$state`, Solid `createSignal`.
- [ ] **Derive, do not write inside effects.** If a value is computed from another, use `computed`/`$derived`. Effects are for real effects: timers, DOM, network, analytics.
- [ ] **Replace effects that only sync state.** A `useEffect` that copies one state into another is a disguised `computed`.
- [ ] **Mind deep versus shallow reactivity.** In Angular and Preact, replace objects; in Vue and Svelte, mutating is correct.
- [ ] **Measure performance, do not theorise.** Count renders and node updates before and after. Granularity only matters if there is a measurable bottleneck.
- [ ] **Do not depend on `signal-polyfill` in production.** It is for learning and prototyping.
- [ ] **Track Stage 1 → Stage 2.** That is the point where the API starts to become real.

### Conclusions

#### Signals are not a framework fad: they are the convergent answer to a real problem — the cost of reconciling state in the interface — and in 2026 the five big frameworks already implement it under different names. Svelte 5 with runes, Angular with `signal()` and its zoneless change detection, Vue 3.6 with alien-signals and Vapor Mode, Solid with `createSignal`, and Preact with its adapter: the same idea, five vocabularies. The TC39 proposal is the signal that the ecosystem wants that idea to be interoperable, which is why it deserves attention, even though today it sits at Stage 1 and its API can still change.

#### What does not make sense is rewriting a healthy application in signals waiting for an improvement the problem did not have. Fine-grained reactivity pays off when state changes very often and affects many places; for page-level state or server data, a pull-based model with `useQuery` is still simpler and cheaper to maintain. The pragmatic move is to adopt the signals your framework already ships, measure, and follow the TC39 proposal with the same attention you give the rest of the ecosystem: many times it arrives as a silent improvement, not as a marketing roar.

#### In short: use signals where state is high-frequency, derive instead of mutating from effects, respect the deep versus shallow differences, and treat the TC39 proposal as something to watch rather than something to wait for. That is the path that actually pays off in 2026.
