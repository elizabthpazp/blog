---
title: "Desarrollo Web"
subtitle: "Svelte 5 y SvelteKit 3: la stack completa para producción en 2026"
description: "Svelte 5 y SvelteKit 3 en 2026: runes, SSR streaming, form actions, loaders y adapters. Guía completa con código real y comparación frente a React y Next.js."
date: "25 noviembre 2026"
image: "./svelte-5-sveltekit-2026.svg"
icon: "./svelte-icon.svg"
language: "js"
---

![Svelte 5 y SvelteKit 3 en 2026](./svelte-5-sveltekit-2026.svg)

# Svelte 5 y SvelteKit 3:
## la stack completa para producción en 2026

25 noviembre 2026

#### Svelte 5 y SvelteKit 3 en 2026: runes, SSR streaming, form actions, loaders y adapters. Guía completa con código real y comparación frente a React y Next.js.

### Por qué Svelte, y por qué ahora

#### Svelte no es una biblioteca de UI más: es un compilador. En lugar de enviar un runtime que reconcilia un árbol de DOM virtual en el navegador, Svelte transforma tus componentes en JavaScript que manipula el DOM directamente. Svelte 5, publicado el 22 de octubre de 2024, fue una reescritura desde cero que el equipo describió como el lanzamiento más significativo de la historia del proyecto.

#### La diferencia práctica no es estética: no hay reconciliación, no hay hidratación de un árbol completo en tiempo de ejecución y el código que llega al navegador es el mínimo que la tarea necesita. En una app de referencia el bundle comprimido ronda los **9,7 KB**, frente a los **51,4 KB** de React y los **23,3 KB** de Vue.

#### Los números de 2026 explican por qué Svelte vuelve a estar sobre la mesa:

- **26,6 M** de descargas de `svelte` en los 30 días hasta el 18 de octubre de 2026, un **+219 %** interanual; `@sveltejs/kit` llegó a **12,6 M**, un **+359 %**.
- **88.100** estrellas en GitHub para `svelte` y **20.800** para `sveltejs/kit`, con **309.844 $** recaudados en Open Collective para financiar el equipo a tiempo completo.
- State of JS 2025 (13.002 respuestas, publicado el 3 de febrero de 2026) sitúa a Svelte con un **27 % de uso** y un **86 % de satisfacción**, y el indicador de retención que la encuesta atribuye a las runes ronda el **91 %**.
- Stack Overflow 2022-2025: Svelte encabeza la lista de frameworks más admirados cuatro años consecutivos, con un **62,4 %** de admiración sobre un **7,2 %** de uso. Villa Plus documentó un **40 %** menos de tiempo de actualización en dashboards con mucho volumen de datos.

#### Svelte no es para todo el mundo. Si tu equipo es grande, tiene React repartido por decenas de servicios y un proceso de contratación que produce desarrolladores React, migrar en 2026 no compensa: el coste de oportunidad supera con creces el ahorro de bytes. Svelte rinde de verdad en sitios de contenido, páginas de marketing, dashboards internos, productos SaaS pequeños y equipos donde una persona puede mantener todo el frontend.

### Las runes: el modelo de reactividad de Svelte 5

#### Las runes son palabras clave del compilador que empiezan por `$`. `$state` declara estado reactivo, `$derived` declara un valor calculado, `$effect` sincroniza con el mundo exterior y `$props` declara las props del componente. Son explícitas y tipadas, sustituyen a las sentencias reactivas implícitas `$:` de Svelte 4 y, por primera vez, funcionan fuera de los componentes.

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

#### `$derived` es de solo lectura y se recalcula cuando cambia una de sus dependencias. `$effect` se ejecuta después del render y solo en el navegador: rastrea solo las dependencias que leas dentro, así que no hay arrays de dependencias que mantener. `$props` sustituye a `export let`, y los snippets sustituyen a los slots.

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

#### Los event handlers son props normales (`onclick` en lugar de `on:click`), de modo que un componente expone un callback tipado sin sintaxis especial. Para compartir estado entre componentes, las runes necesitan un módulo `.svelte.js` o `.svelte.ts`: un `.ts` normal no compila, porque el compilador solo reconoce las runes en esos dos formatos.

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

#### Una nota práctica sobre IA: los asistentes siguen generando sintaxis de Svelte 4 en 2026. Si le pides Svelte 5 y no mencionas las runes, igual te devuelve `export let` y `$:`. Promptear explícitamente "use runes" o apuntar a la documentación de la API de runes lo corrige casi siempre.

### SvelteKit 3: enrutado y carga de datos

#### SvelteKit 3, publicado el 1 de octubre de 2026 junto con la CLI `sv` 1.0, mantiene el enrutado por archivos: `src/routes/blog/[slug]/+page.svelte` es una ruta y sus subrutas son carpetas. Lo que cambia es la configuración, porque `svelte.config.js` ya no se soporta y todo vive ahora en `vite.config.ts`.

#### `load` es la función de carga de datos. La variante de servidor (`+page.server.ts`) corre solo en el servidor, tiene acceso a cookies, cabeceras y base de datos y nunca filtra secretos al cliente. La variante universal (`+page.ts`) corre en el servidor durante el primer render y en el navegador en cada navegación, así que solo puede usar datos públicos.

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

#### `params`, `url` y `locals` llegan en el evento de `load`, y lo devuelto se recibe en el componente como la prop `data`. Para el streaming de verdad, la vía estable es devolver una promesa sin resolver y consumirla con `{#await}`: el HTML base llega al navegador de inmediato y el resto se inyecta después.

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

#### Las `await` dentro del markup existen desde Svelte 5.36, pero siguen siendo experimentales: hay que activar `compilerOptions.experimental.async`. Úsalas con criterio, porque en el render del servidor Svelte resuelve esas expresiones antes de cerrar la respuesta, así que no sustituyen al streaming por `{#await}`.

```typescript
// src/routes/blog/+page.ts
import type { PageLoad } from './$types';

export const load: PageLoad = async ({ data, fetch, depends }) => {
  depends('app:related');
  const related = await fetch('/api/posts/related').then((r) => r.json());
  return { ...data, related };
};
```

#### En SvelteKit 3, `$app/stores` se elimina: el reemplazo es `$app/state`, con `page`, `navigating` y `updated` como objetos reactivos en lugar de stores. `invalidateAll` queda obsoleto a favor de `refreshAll`, y hay módulos nuevos como `$app/manifest` y `$app/env` (antes `$app/environment`). `sv migrate sveltekit-3` reescribe la mayoría de estos cambios por ti.

### Form actions y progressive enhancement

#### Una form action es una función en el servidor que recibe un `FormData` y devuelve datos o un error de validación. El HTML que envías es un `<form method="POST">` normal, no una llamada a `fetch`. Esa es la diferencia importante: si el JavaScript no llega a cargarse, el formulario sigue funcionando.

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

#### `use:enhance` convierte ese envío nativo en una experiencia sin recarga: intercepta el `submit`, manda los datos por `fetch` y aplica la respuesta a la página. Si el JavaScript falla, el navegador hace el envío normal. Ese es el contrato de "progressive enhancement" en SvelteKit, y funciona igual que las Server Actions de React, pero con menos ceremonia.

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

#### Por qué en 2026 las form actions ganan a mutar desde el cliente: el endpoint es el mismo que usa el HTML nativo, la validación vive en el servidor junto al modelo de datos, no hay dos rutas de código que mantener y desaparece la categoría de errores "funciona con JavaScript pero no sin él". El coste es que cada mutación necesita una acción nombrada y una forma de mostrar el resultado, y que en SvelteKit 3 la respuesta de error usa el código HTTP que pases a `fail(...)` en lugar de un `200` genérico.

### Adapters, despliegue y la CLI sv

#### La CLI `sv` llegó a 1.0 el mismo día que SvelteKit 3 y es la forma oficial de crear y mantener proyectos. Aporta un sistema de add-ons oficiales: Tailwind, ESLint, Prettier, Vitest, Playwright, Drizzle, Storybook, mdsvex, Paraglide y también un add-on de herramientas de IA.

```bash
# Scaffold a new project and add official add-ons
npx sv create mi-app
npx sv add tailwindcss eslint vitest playwright

# Type-check, migrate and build
npx sv check
npx sv migrate sveltekit-3 --tasks all --confirm
npm run build
```

#### El adapter decide qué artefacto produce el build. En SvelteKit 3 la configuración ya no vive en `svelte.config.js`: se pasa al plugin `sveltekit()` dentro de `vite.config.ts`. Los adapters de primera clase son `adapter-node`, `adapter-static`, `adapter-cloudflare`, `adapter-vercel`, `adapter-netlify` y el nuevo `adapter-bun`.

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

#### `adapter-static` genera HTML puro para un sitio estático, `adapter-node` produce un servidor Node que puedes ejecutar en cualquier contenedor, y `adapter-cloudflare` te da Workers en el edge. Dos avisos honestos: `adapter-vercel` dejó de soportar el runtime `edge` en SvelteKit 3, y `adapter-node` ahora empaqueta con rolldown y sirve los assets estáticos desde una lista fijada en tiempo de build, así que los archivos que añadas después no se sirven.

#### El alias `$lib` desaparece y pasa a ser `#lib`, un subpath import estándar de Node declarado en el `package.json`. Esto elimina el conflicto entre el alias del framework y el de tus propias dependencias.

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

#### Checklist para arrancar un proyecto SvelteKit 3 esta semana:

- `npx sv create mi-app` y elige el proyecto mínimo con TypeScript, sin dependencias extra.
- Añade solo lo que vas a usar: `npx sv add tailwindcss eslint vitest` y nada más el primer día.
- Configura el adapter en `vite.config.ts` antes de escribir código de negocio, no al final.
- Mete los datos en `load` de servidor y las mutaciones en form actions desde la primera pantalla.
- Ejecuta `npx sv check` en el hook de pre-commit: `svelte-check` detecta el uso de runes fuera de un módulo válido antes que el navegador.

### Svelte vs React y Next.js en 2026

#### Si comparas stacks completas y no bibliotecas sueltas, la pregunta equivocada es "¿Svelte o React?". La correcta es "SvelteKit o Next.js", porque el grueso del coste de un frontend moderno está en el enrutado, el renderizado y la capa de datos, no en la sintaxis del componente.

| Criterio | Svelte 5 + SvelteKit 3 | React 19 + Next.js 16 | Vue 3.6 + Nuxt 4 |
|---|---|---|---|
| Renderizado | DOM directo, sin virtual DOM | Virtual DOM | Virtual DOM, con Vapor Mode opcional |
| Reactividad | Runes: `$state`, `$derived`, `$effect` | Hooks y React Compiler | `ref`, `reactive`, `computed` |
| Bundle de la app de referencia | 9,7 KB comprimidos | 51,4 KB | 23,3 KB |
| Descargas npm (30 días hasta oct-2026) | 26,6 M `svelte`, 12,6 M `kit` | 772,2 M `react` | ~15,9 M semanales `vue` |
| Uso (Stack Overflow 2025) | 7,2 % | 44,7 % | 17,6 % |
| Satisfacción (State of JS 2025) | 86 % | 72 % | 84 % |
| Contratar equipo | Difícil | Fácil | Medio |
| Cuándo gana | Contenido, marketing, SaaS pequeño | Producto grande, enterprise | Equipos Vue con IaC y SSR |

#### El contexto completo importa. React sigue dominando contratación y uso, así que para el CV y para encontrar compañeros de equipo es la apuesta más segura. Astro encabeza la satisfacción entre meta-frameworks con alrededor de 39 puntos porcentuales por encima de Next.js, lo que dice más del stack que del andamiaje de la competencia. SolidJS lleva cinco años consecutivos con la satisfacción más alta del frontend sobre un uso de cerca del 10 %. La comparación honesta con React es de DX y de coste, no de features: en Svelte el estado es un `let`, los handlers son props y no hay `useMemo` que mantener. Contra Next.js, la diferencia es de plataforma: SvelteKit no te da un framework de componentes de servidor con caché por segmento, te da un servidor HTTP con renderizado en streaming, y eso es más simple, no más potente.

### Reactividad comparada: Solid, Svelte 5, Vue 3.6 y Angular 21

#### Los cuatro modelos que compiten por el mismo puesto resuelven el problema de "no renderizar de más" de cuatro maneras distintas. Entender en qué se diferencian es más útil que memorizar la sintaxis de cada uno.

| Modelo | Svelte 5 | SolidJS | Vue 3.6 | Angular 21 |
|---|---|---|---|---|
| Unidad reactiva | Runes explícitos | Señales | `ref`, `reactive`, `computed` | Signals |
| Virtual DOM | No | No | Sí, salvo con Vapor Mode | No |
| Detección de cambios | Automática | Automática | Automática | Automática, zoneless por defecto |
| Memorización | Manual, con `$derived` | Automática | Automática | Automática |
| Estado compartido | Módulo `.svelte.js` | Contexto o stores | `provide`/`inject` | Servicios e inyección |
| Curva de aprendizaje | Baja-media | Media | Baja | Alta |

#### Vue 3.6, en release candidate desde el 18 de julio de 2026, añadió **Vapor Mode**: componentes opt-in que se compilan directamente a operaciones sobre el DOM, sin virtual DOM, y reconstruyó `@vue/reactivity` sobre el algoritmo **alien-signals**. Es la señal de que Vue va en la dirección de Svelte, pero con un opt-in y con un ecosistema mucho más grande detrás. Angular 21 hizo que la detección de cambios **zoneless** fuese el valor por defecto, eliminó zone.js de las aplicaciones nuevas y añadió Signal Forms: es un salto de arquitectura importante en un framework con una base de código muy grande y un proceso de migración largo, así que conviene mirarlo con perspectiva en lugar de compararlo punto por punto con Svelte 5.

#### La conclusión práctica: si vienes de React, la distancia mental más corta hacia Svelte 5 es con Solid, y la más cómoda hacia Vue es con Angular. Svelte está en un punto intermedio: sintaxis más simple que Angular, granularidad más fina que React.

### Migrar de React a Svelte

#### La traducción no es mecánica, pero el mapa mental es pequeño. Lo que cambia de verdad es el momento en que se ejecuta cada cosa: en React decides cuándo se calcula un valor, en Svelte declaras qué valor depende de qué.

| React | Svelte 5 | Nota |
|---|---|---|
| `useState` | `$state` | El estado es una variable normal, no un setter |
| `useMemo` | `$derived` | Se recalcula solo, sin array de dependencias |
| `useCallback` | Función normal | El compilador no necesita que la memorize |
| `useEffect` | `$effect` | No es un equivalente exacto, ver más abajo |
| `useContext` | `setContext` / `getContext` | Sigue siendo contexto, no un hook |
| `useRef` | `let` normal con `$state` | Sin assignments, no dispara actualizaciones |
| JSX | Markup de Svelte | Un solo fichero con script, markup y estilos |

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

#### El equivalente en Svelte es exactamente el contador del principio de la sección de runes: `useState` pasa a `$state`, `useMemo` a `$derived` y `useEffect` a `$effect`, sin `useMemo` que memorizar ni arrays de dependencias que mantener. Los errores que verás en la primera semana al migrar de React a Svelte:

- **`$effect` no es `useEffect`.** No acepta array de dependencias y no se ejecuta en el servidor. Úsalo para sincronizar con el mundo exterior, no para derivar datos.
- **No escribas estado dentro de un `$effect`.** Provoca bucles de actualización infinitos. Si el valor se calcula, usa `$derived`; si el efecto tiene que mutar, hazlo en el handler del evento.
- **Las runes fuera de un componente necesitan un módulo `.svelte.js`** (o `.svelte.ts`). Un `.ts` normal no compila y el error no es intuitivo.
- **Los handlers son props.** `on:click` de Svelte 4 pasa a ser `onclick`, y un componente hijo declara `onclick` dentro de `$props()`.
- **El estado global no es un store por defecto.** Lo más cercano a Redux o Zustand es un módulo `.svelte.ts` con `$state` exportado, o `setContext` para el estado por árbol.

#### Un orden de migración que funciona: empieza por los componentes de presentación, que son los más mecánicos, y deja para el final la capa de datos. Cambiar los `load` y las form actions es un rediseño de la arquitectura de fetching, no una traducción, y conviene hacerlo con el equipo delante.

### Conclusiones

#### Svelte está listo para producción en 2026, con dos condiciones. La primera es que aceptes un ecosistema más pequeño: hay menos librerías de UI, menos ejemplos y menos respuestas en Stack Overflow. La segunda es que tu equipo pueda aprender un modelo de reactividad nuevo, unas semanas como mucho. Para contenido, marketing, SaaS pequeño y dashboards, SvelteKit 3 es probablemente la mejor relación entre rendimiento y complejidad que exista hoy en JavaScript: los números lo respaldan con 26,6 M de descargas mensuales, un +219 % interanual y un bundle que se queda por debajo de la quinta parte del de React.

#### Para una empresa grande con React ya asentado, la recomendación honesta es no migrar. Usa Svelte en el siguiente proyecto greenfield si quieres evaluar el stack, o en widgets embebidos donde el bundle sí importa, y deja React donde está. La decisión racional no es la mejor tecnología, es la mejor para tu equipo y tu producto.

#### Lo que no conviene hacer es começar con las funciones experimentales. Las remote functions siguen bajo bandera experimental (`experimental.remoteFunctions`), y aunque ya permiten recibir objetos `File` directamente en los comandos remotos sin envolverlos a mano en `FormData`, no son la base sobre la que construir un producto en 2026. Usa `load` y form actions, que son estables, y deja las funciones experimentales para el borde.
