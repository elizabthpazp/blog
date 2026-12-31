---
title: "Desarrollo Web"
subtitle: "Signals en JavaScript: la reactividad de grano fino llega al lenguaje"
description: "Signals en JavaScript: la propuesta TC39 en Stage 1, cómo funcionan en Solid, Svelte 5, Angular y Vue 3.6, y cómo adoptar grano fino en React hoy."
date: "02 diciembre 2026"
image: "./signals-tc39-2026.svg"
icon: "./signals-icon.svg"
language: "js"
---

![Signals en JavaScript y la propuesta TC39](./signals-tc39-2026.svg)

# Signals en JavaScript:
## la reactividad de grano fino llega al lenguaje

02 diciembre 2026

#### Signals en JavaScript: la propuesta TC39 en Stage 1, cómo funcionan en Solid, Svelte 5, Angular y Vue 3.6, y cómo adoptar grano fino en React hoy.

### Qué es una signal: la idea entera en 30 líneas

#### Una signal es un valor con un getter y un setter. Cuando una parte de la interfaz lee ese valor a través del getter, la signal registra "este efecto depende de mí". Cuando el setter se ejecuta, se reejecutan exactamente esos efectos y nadie más. El grafo de dependencias se construye solo, a partir de las lecturas.

#### Eso es todo. No hay algorithmicía secreta: es trazabilidad de dependencias. Y esa trazabilidad es lo que convierte una actualización de "re-renderizar un componente y diffar el DOM" en "actualizar un nodo del DOM".

```typescript
// La idea completa de una signal, sin framework. ~30 líneas.
// 1. Un Set guarda quién depende de cada signal.
// 2. El getter registra al efecto que está ejecutándose.
// 3. El setter invalida solo a los dependientes.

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
    // Copia: un efecto puede añadir o quitar dependientes al ejecutarse.
    for (const dependent of [...this.dependents]) dependent();
  }
}

// El "contexto" que sabe qué efecto se está ejecutando ahora.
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
console.log(doubled.get()); // 10 — solo se reejecutó el efecto que leía `count`
```

#### El detalle que hace que todo funcione: la comparación con `Object.is` y la copia del conjunto de dependientes. Si una signal no cambia de valor, **no invalida nada**. Si un efecto se desuscribe, hay que poder quitarlo del `Set` durante la propia iteración, y por eso se itera sobre una copia.

#### Este ejemplo es una simplificación: los frameworks reales añaden **evaluación perezosa** (los `computed` no se recalculan hasta que alguien los lee), **caché**, **agrupación de escrituras** (batch) y **sistemas de scheduling**. Pero la semántica es la misma.

### Los tres paradigmas de reactividad (y por qué signals volvieron)

#### Hay tres formas distintas de decidir qué hay que actualizar cuando cambia el estado, y cada framework grande eligió una.

| Paradigma | Cómo decide qué actualizar | Ejemplo |
| --- | --- | --- |
| **Dirty checking** | Reevalúa cada binding y lo compara con el valor anterior | AngularJS, Angular con Zone.js |
| **Re-render y diff** | Reejecuta la función del componente y diffa el DOM virtual | React |
| **Trazabilidad de dependencias** | Registra qué estado lee cada trozo de UI y actualiza solo eso | Solid, Vue, Svelte 5 |

#### El dirty checking es simple pero paga un coste constante: AngularJS revisaba cada binding del árbol en cada ciclo de propagación. Para una app grande, esa zona horaria se dispara.

#### El re-render y diff es predecible y muy flexible, pero paga un coste proporcional al tamaño del subárbol reejecutado: si un estado cambia, React vuelve a ejecutar el componente, genera un árbol virtual nuevo y lo compara con el anterior para saber qué nodos tocar. Funciona, es la base de medio ecosystem, y es también la fuente de una/es parte de los problemas de rendimiento de las apps de React.

#### La trazabilidad de dependencias invierte el problema: en lugar de descubrir qué cambió *después* del hecho, registra las dependencias *mientras* se renderiza. El resultado es que la granularidad de una actualización es **un nodo del DOM**, no un componente ni un árbol.

```typescript
// React: el estado vive arriba, el re-render ocurre abajo.
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

// Solid: cada lectura registra su dependencia con precisión.
function Counter() {
  const [count, setCount] = createSignal(0);
  return <button onClick={() => setCount(count() + 1)}>{count()}</button>;
  // Al pulsar, solo se actualiza el nodo de texto. Sin VDOM, sin diff.
}
```

#### La consecuencia práctica es que **en Svelte 5 y Solid los componentes se ejecutan una sola vez**. No se vuelven a ejecutar al cambiar el estado: lo que se reejecuta son los efectos finos que el compilador generó. Por eso Svelte 5 y Solid no necesitan un DOM virtual: no hay nada que diffar.

#### Y por qué signals han vuelto con fuerza en 2026: porque **todos** los frameworks grandes convergen en el mismo modelo. Angular consolidó signals y en Angular 21 hizo el cambio de detección *zoneless* por defecto, eliminando zone.js. Vue 3.6 reescribió `@vue/reactivity` sobre el algoritmo **alien-signals** y prepara **Vapor Mode**, que compila componentes a operaciones DOM directas sin VDOM. Svelte 5 usa runes, que son signals compilados. Solid fue el pionero. Y Preact, Qwik, MobX, RxJS y Ember usan el mismo patrón con distinto nombre.

### La propuesta TC39: Stage 1 y qué significa exactamente

#### Existe una propuesta formal para llevar signals al lenguaje: **`tc39/proposal-signals`**. Entró en **Stage 1 en la agenda de TC39 de abril de 2024** y **sigue en Stage 1 en diciembre de 2026**. Eso significa que el comité considera que el problema merece solución, pero que **el diseño todavía puede cambiar sustancialmente**: la API no está congelada y no hay un texto de especificación definitivo.

#### La propuesta se construyó con input de diseño de los autores y mantenedores de **Angular, Bubble, Ember, FAST, MobX, Preact, Qwik, RxJS, Solid, Starbeam, Svelte, Vue y Wiz**. El paralelismo histórico es explícito: el modelo se parece a **Promises/A+**, el proceso que acabó desembocando en la estandarización de Promises en ES2015.

#### La API propuesta tiene tres piezas, y una ausencia deliberada:

```typescript
// La superficie que propone TC39 (Stage 1, 2026).
// Ojo: NO existe `effect` en la propuesta.

const count = new Signal.State(0);              // estado mutable
const doubled = new Signal.Computed(() => count.value * 2); // valor derivado

const watcher = new Signal.subtle.Watcher((signal) => {
  // Se notifica cuando una dependencia cambia.
  // El watcher decide *cuándo* reejecutar: eso es problema del framework.
});

watcher.watch(() => doubled.value);
```

#### Los tres detalles que importan:

- **`Signal.State` y `Signal.Computed`** traen trazabilidad automática de dependencias, evaluación perezosa y caché. El `Computed` solo se recalcula cuando alguien lo lee y su valor ha cambiado.
- **No hay `effect` incorporado.** El efecto y su *scheduling* (cuándo se ejecuta, en qué microtask, cómo se agrupan las escrituras) dependen del ciclo de render de cada framework. La propuesta expone solo el nivel bajo: **`Signal.subtle.Watcher`**.
- **El objetivo es la interoperabilidad**, no la comodidad del código de aplicación. Una signal creada en Solid podría ser rastreada por un componente de Vue, y las DevTools podrían visualizar el grafo independientemente del framework. La propuesta provee **el grafo, no una API de framework**.

#### Puedes tocar la propuesta hoy con el paquete **`signal-polyfill`** (versión 0.2 en octubre de 2026). Su README lo marca explícitamente como **no apto para producción**: úsalo para entender el modelo y para experimentar, no para depender de él en un producto. Ningún navegador ni runtime de JavaScript distribuye todavía un `Signal` nativo.

```bash
npm install signal-polyfill
```

```typescript
// Experimental: toca la API propuesta sin cambiar de framework.
import { Signal } from 'signal-polyfill';

const total = new Signal.State(0);
const label = new Signal.Computed(() => `Total: ${total.value}`);
console.log(label.value); // "Total: 0"
```

### Signals en cada framework: la misma idea, cinco nombres

#### Esta es la tabla que más se cita de la propuesta, porque muestra que la convergencia ya es un hecho y no una predicción:

| Framework / librería | Crear | Derivar | Efecto |
| --- | --- | --- | --- |
| Solid | `createSignal(0)` | `createMemo(() => …)` | `createEffect(() => …)` |
| Angular | `signal(0)` | `computed(() => …)` | `effect(() => …)` |
| Vue | `ref(0)` | `computed(() => …)` | `watchEffect(() => …)` |
| Preact Signals | `signal(0)` | `computed(() => …)` | `effect(() => …)` |
| Svelte 5 (runes) | `$state(0)` | `$derived(…)` | `$effect(() => …)` |
| MobX | `observable(…)` | `computed(…)` | `autorun(…)` |
| Qwik | `useSignal(0)` | `useComputed$(…)` | `useTask$(({ track }) => …)` |
| Propuesta TC39 | `new Signal.State(0)` | `new Signal.Computed(() => …)` | ninguno integrado (usa `Watcher`) |

#### **Solid** fue el pioneering: `createSignal` devuelve un accessor y un setter, y el compilador (o el runtime de Solid) registra automáticamente las dependencias de cada expresión que se ejecuta dentro del componente.

```typescript
// Solid: el getter registra la dependencia.
import { createSignal, createMemo, createEffect } from 'solid-js';

const [count, setCount] = createSignal(0);
const doubled = createMemo(() => count() * 2);

createEffect(() => {
  console.log('el valor derivado es', doubled());
});

setCount(5); // solo se reejecuta el efecto que leía `doubled`
```

#### **Svelte 5** expone los signals como *runes*, que son la sintaxis que el compilador convierte en el grafo de dependencias. La diferencia clave con Solid es que Svelte no ejecuta el componente de nuevo: el compilador genera el código de actualización del DOM directamente.

```svelte
<!-- Svelte 5: runes explícitas y tipadas -->
<script>
  let count = $state(0);
  let doubled = $derived(count * 2);

  $effect(() => {
    console.log('count ahora es', count);
  });
</script>

<button onclick={() => count++}>{count} → {doubled}</button>
```

#### Fuera de los componentes, las runes necesitan un módulo **`.svelte.js`**. Este detalle se olvida a menudo y rompe muchos intentos de migración.

```javascript
// src/stores/cart.svelte.js — runes fuera de un componente
export const cart = $state({ items: [], total: 0 });

export function addItem(item) {
  cart.items.push(item);              // reactividad profunda en objetos
  cart.total = cart.items.reduce((sum, i) => sum + i.price, 0);
}

// En un componente:
import { cart, addItem } from './cart.svelte.js';
```

#### **Angular** trae signals al lenguaje de plantillas y, en **Angular 21**, hizo el cambio de detección *zoneless* por defecto: se eliminó zone.js de las aplicaciones nuevas y se añadieron **Signal Forms**.

```typescript
// Angular 21: signals + zoneless por defecto.
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-cart',
  template: `
    <p>Total: {{ total() }}</p>
    <button (click)="add()">Añadir</button>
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

#### **Vue** mantiene `ref` y `computed`, pero **Vue 3.6** (release candidate el 18 de julio de 2026, beta en octubre de 2026) cambió dos cosas de fondo: reescribió `@vue/reactivity` sobre el algoritmo **alien-signals**, yPreparation **Vapor Mode**, que compila los componentes que lo activan a operaciones DOM imperativas, sin DOM virtual.

```typescript
// Vue 3.6: la API pública no cambia, el motor underneath sí.
import { ref, computed, watchEffect } from 'vue';

const count = ref(0);
const doubled = computed(() => count.value * 2);

watchEffect(() => {
  console.log(doubled.value);
});
```

### Los errores que muerden cuando adoptas signals

#### **1. Profunda frente a superficial.** Es la diferencia más importante entre frameworks y la fuente de bugs más confusa. Vue (`reactive()`) y Svelte 5 (`$state` con objetos) tienen reactividad **profunda**: mutar una propiedad anidada notifica al lector. Solid lo consigue con `createStore`. Angular y Preact son **superficiales**: hay que **reemplazar** el objeto en lugar de mutarlo.

```typescript
// Angular / Preact: superficial. Mutar no notifica — hay que reemplazar.
this.items.push(item);            // MAL: no dispara nada
this.items = [...this.items, item]; // BIEN: reemplaza la referencia

// Vue / Svelte: profundo. Mutar sí notifica.
cart.items.push(item);            // BIEN: notifica
```

#### **2. Escribir estado dentro de un efecto crea bucles.** Es el error número uno al migrar. Un efecto que *escribe* en una signal que el propio efecto *lee* se realimenta indefinidamente.

```typescript
// MAL: el efecto lee `total` y escribe `total`.
$effect(() => {
  total = items.length * 10;   // el efecto vuelve a dispararse
});

// BIEN: derivación, sin efecto ni bucle.
let total = $derived(items.length * 10);
```

#### **3. `$effect` no es `useEffect`.** El `useEffect` de React se ejecuta tras el render y se limpia con el retorno de la función. `$effect` se reejecuta cada vez que cambian sus dependencias, y para eso necesitas `cleanup` explícito.

```svelte
<script>
  let id = $state(1);

  $effect(() => {
    const timer = setInterval(() => console.log(id), 1000);
    return () => clearInterval(timer); // cleanup explícito
  });
</script>
```

#### **4. Leer una signal dentro de un efecto la convierte en dependencia.** Si el efecto lee `theme` solo para compararlo, esa lectura sigue registrando la dependencia. A veces es lo que quieres; otras veces necesitas leer fuera del efecto.

#### **5. Agrupación de escrituras.** Vue agrupa en microtask; Svelte 5 y Angular programan los efectos en lugar de ejecutarlos de forma síncrona, así que varias escrituras en el mismo tick se agrupan solas. Si vienes de React y esperas un efecto por escritura, verás menos ejecuciones de las que esperas. No es un bug: es la diferencia entre un modelo pull-based con agrupado y uno push-based.

### Adoptar reactividad de grano fino en React hoy

#### React sigue siendo basado en DOM virtual, y su vía a la granularidad fina es doble: el **React Compiler**, que memoiza automáticamente y hace innecesarios muchos `useMemo`/`useCallback`, y **`useSyncExternalStore`**, que te permite consumir un store externo con señales desde cualquier parte del árbol.

```typescript
// React + un store de signals externo, con tearing seguro.
import { useSyncExternalStore } from 'react';
import { signal } from 'some-signals-lib';

const count = signal(0);

function useCount() {
  return useSyncExternalStore(
    (onChange) => count.subscribe(onChange),   // subscribe
    () => count.get(),                        // snapshot
    () => count.get()                         // snapshot del servidor
  );
}

function Counter() {
  const value = useCount();
  return <button onClick={() => count.set(value + 1)}>{value}</button>;
}
```

#### La regla práctica: **no reescribas tu app en signals para mejorarla**. Las señales solo compensan cuando el estado cambia **muy a menudo** y afecta a **muchos sitios**: input de texto con validación en vivo, arrastrar y soltar, scroll y scroll infinito, animaciones, canvas, dashboards con datos en streaming. En esos casos, el trabajo de reconciliación de React se paga una y otra vez.

#### En el estado de página (routing, datos del servidor, visibilidad de un modal), un modelo pull-based con TanStack Query o con `useState` sigue siendo más simple y suficiente. Migrar a grano fino ahí es coste sin retorno.

```typescript
// MAL: no necesitas signals para esto.
const [isOpen, setIsOpen] = useState(false);

// BIEN: tampoco aquí.
const { data } = useQuery({ queryKey: ['posts'], queryFn: fetchPosts });
```

#### Y si tu equipo ya está en React y el cuello de botella es el render, el orden sensato es: primero React Compiler, después `useSyncExternalStore` para el estado de alta frecuencia, y solo entonces considerar un island de Solid o un `<canvas>` para lo que realmente necesita grano fino.

### ¿Esperar a TC39 o empezar ya?

#### La respuesta corta: **empieza hoy con las signals de tu framework, y vigila TC39**. La propuesta está en Stage 1; la API puede cambiar; no hay runtime que la distribuya; el polyfill no es para producción. Tomar decisiones de arquitectura sobre una propuesta de Stage 1 es un error.

#### La respuesta larga tiene tres matices importantes:

- **La propuesta es el grafo, no la API.** Cuando llegue a Stage 2 o 3, lo que se estandariza es la primitiva de interoperabilidad entre frameworks. Tu código de aplicación seguirá usando `signal()` de Angular, `$state` de Svelte o `createSignal` de Solid. La propuesta no te va a obligar a reescribir nada.
- **El valor de la interoperabilidad es real.** Una signal creada en una librería de estado podría ser rastreada por un componente de otro framework, y las DevTools podrían dibujar el grafo con independencia del framework. Eso reduce el coste de mantener una librería de estado propia y hace posible el estado compartido entre micro-frontends.
- **Stage 1 significa "explorando el espacio del problema"**. El comité todavía no ha elegido un diseño preferido. Lo que sí es cierto es que el problema está reconocido como real y que hay consenso en que merece una primitiva estándar.

#### La hoja de ruta realista:

| Momento | Qué esperar | Qué hacer |
| --- | --- | --- |
| 2026 (ahora) | Stage 1, polyfill experimental | Usar las signals de tu framework; no depender del polyfill |
| 2027+ | Posible Stage 2/3 con texto de especificación | Evaluar si adoptas la API estándar para código nuevo |
| Stage 4 | Incluido en una edición de ECMAScript | Migración gradual, sin urgencia |

#### Si quieres seguir la propuesta de cerca, los puntos de referencia son el repositorio `tc39/proposal-signals` y el **TC39 Atlas**, que refleja el estado sincronizado de las propuestas. El paquete `signal-polyfill` es la forma más barata de entender el modelo antes de que se congele.

### Checklist práctico para empezar con signals

#### Si vienes de React o de un framework clásico, esta es la ruta de menor fricción:

- [ ] **Elige una zona, no tu app entera.** Un componente de alta frecuencia (input, drag, scroll) es el candidato natural.
- [ ] **Usa el API del framework que ya tienes**, no una librería nueva. Angular `signal()`, Vue `ref()`, Svelte `$state`, Solid `createSignal`.
- [ ] **Deriva, no escribas en efectos.** Si un valor se calcula a partir de otro, usa `computed`/`$derived`. Los efectos son para efectos de verdad: timers, DOM, red, analítica.
- [ ] **Sustituye los efectos que solo sincronizan estado.** Un `useEffect` que copia un estado a otro es un `computed` disfrazado.
- [ ] **Cuidado con la reactividad profunda o superficial.** En Angular y Preact, reemplaza objetos; en Vue y Svelte, mutar es correcto.
- [ ] **Verifica el rendimiento, no la teoría.** Mide renders y actualizaciones de nodo antes y después. La granularidad solo importa si hay un cuello de botella medible.
- [ ] **No dependas del `signal-polyfill` en producción.** Sirve para aprender y prototipar.
- [ ] **Mantente al día de Stage 1 → Stage 2.** Es el punto donde la API empieza a ser real.

### Conclusiones

#### Signals no son una moda de framework: son la respuesta convergente a un problema real — el coste de reconciliar estado en la interfaz — y en 2026 los cinco frameworks grandes ya la implementan con nombres distintos. Svelte 5 con runes, Angular con `signal()` y su cambio de detección zoneless, Vue 3.6 con alien-signals y Vapor Mode, Solid con `createSignal` y Preact con su adapter: la misma idea, cinco vocabularios. La propuesta TC39 es la señal de que el ecosistema quiere que esa idea sea interoperable, y por eso merece atención, aunque hoy esté en Stage 1 y su API pueda cambiar.

#### Lo que no conviene hacer es reescribir una aplicación sana en signals esperando una mejora que el problema no tenía. La reactividad de grano fino se paga cuando el estado cambia muchísimo y afecta a muchos sitios; para el estado de página o los datos de servidor, un modelo pull-based con `useQuery` sigue siendo más simple y más barato de mantener. Lo pragmático es adoptar las signals del framework que ya usas, medir, y seguir la propuesta TC39 con la misma atención con la que sigues las novedades del ecosistema: muchas veces llegan como una mejora silenciosa, no como un rugido de marketing.

#### En resumen: usa signals donde el estado es de alta frecuencia, deriva en lugar de mutar desde efectos, respeta las diferencias de reactividad profunda y superficial, y trata la propuesta TC39 como algo que hay que vigilar, no como algo que haya que esperar. Ese es el camino que en 2026 es realmente rentable.
