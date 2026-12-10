---
title: "Desarrollo Web"
subtitle: "TypeScript 7 nativo en Go: compila tu proyecto 10x más rápido"
description: "TypeScript 7 es el port nativo en Go del compilador de TypeScript: builds 8-12x más rápidos, editor instantáneo, multihilo y migración sin tocar el código."
date: "04 noviembre 2026"
image: "./typescript-7-nativo-go-2026.svg"
icon: "./typescript7-icon.svg"
language: "js"
---

![TypeScript 7 nativo en Go](./typescript-7-nativo-go-2026.svg)

# TypeScript 7 nativo en Go:
## compila tu proyecto 10x más rápido

04 noviembre 2026

#### TypeScript 7 es el port nativo en Go del compilador de TypeScript: builds 8-12x más rápidos, editor instantáneo, multihilo y migración sin tocar el código.

### Qué es TypeScript 7 y por qué existe

#### TypeScript 7 es el compilador de TypeScript reescrito en Go. No es un modo experimental ni un envoltorio alrededor del compilador actual: es un port nativo del compilador completo y del servicio de lenguaje, con la misma lógica de type checking.

#### Microsoft lo anunció el 8 de julio de 2026, con un post de Daniel Rosenwasser en el devblog oficial de TypeScript. La beta salió el 21 de abril de 2026 y la release candidate el 18 de junio de 2026. TypeScript 6.0 es la última versión implementada en JavaScript: desde la 7, la línea de releases continúa en Go.

#### El motivo es un techo técnico. El compilador estaba escrito en TypeScript y se ejecutaba sobre Node.js, así que heredaba el coste de V8, el del recolector de basura y el de un único hilo de JavaScript. En repositorios de cientos de miles de líneas, ese techo ya se notaba en cada build y en cada guardado de archivo.

| Aspecto | TypeScript 6 | TypeScript 7 |
| --- | --- | --- |
| Implementación | JavaScript ejecutado en Node.js | Go compilado a binario nativo |
| Concurrencia | Monohilo en el proceso de Node.js | Multihilo con memoria compartida |
| Build completo del repo vscode | 125.7s | 10.6s |
| Memoria agregada en ese build | 5.2 GB | 4.2 GB |
| API programática (Compiler API) | Estable | No disponible hasta TypeScript 7.1 |
| Paquete npm y binario | `typescript` / `tsc` | `typescript` / `tsc` (los mismos) |

#### La buena noticia para la migración es que no cambian ni el nombre del paquete ni el del binario: `typescript` sigue siendo el paquete y `tsc` sigue siendo el entry point. Durante la beta se distribuyó aparte, como `@typescript/native-preview`, con el binario `tsgo`.

### Cómo funciona el port nativo en Go

#### "Port nativo" significa reimplementación fiel, no un proxy. El equipo mantuvo la estructura y la lógica del código original, de modo que la lógica de type checking es estructuralmente idéntica a la de TypeScript 6 y los resultados siguen siendo compatibles entre ambas versiones.

#### En la práctica, "nativo" se traduce en tres decisiones técnicas:
- **Binario compilado ahead-of-time en Go**, sin V8, sin JIT y sin el recolector de basura de Node.js.
- **Runtime con goroutines y planificador propio**, de modo que el compilador puede repartirse sin bloquear el proceso.
- **Memoria compartida entre workers**: varios workers comprueban fragmentos distintos del programa en paralelo y consultan el mismo grafo de tipos sin serializarlo.

#### La segunda mitad de la ganancia no es "código nativo", es paralelismo. Anders Hejlsberg lo resumió así: *"We quickly realized we could get 10x, half of it from being native code, and the other half from being able to take advantage of shared memory concurrency."* La mitad viene de dejar de ejecutar el compilador sobre V8; la otra, de poder trabajar en paralelo sobre el mismo grafo de tipos.

```bash
# Ajustes de paralelismo del compilador nativo
tsc --checkers 8 -p tsconfig.json     # workers de type checking
tsc --builders 4 -p tsconfig.json     # workers de emit
tsc --singleThreaded -p tsconfig.json # sin paralelismo (CI con 1-2 cores)
```

### Benchmarks reales: TypeScript 7 vs TypeScript 6

#### El performance de TypeScript 7 es el ángulo más buscable del lanzamiento, y las cifras publicadas por Microsoft miden un build completo (type check más emit) sobre cinco repositorios reales:

| Repositorio | TypeScript 6 | TypeScript 7 | Mejora |
| --- | --- | --- | --- |
| vscode | 125.7s | 10.6s | 11.9x |
| sentry | 139.8s | 15.7s | 8.9x |
| bluesky | 24.3s | 2.8s | 8.7x |
| playwright | 12.8s | 1.47s | 8.7x |
| tldraw | 11.2s | 1.46s | 7.7x |

#### El rango que se cita como habitual es de 8x a 12x, y el patrón es claro: cuanto mayor es el repositorio, más margen hay. En proyectos pequeños la mejora relativa es menor, porque el tiempo absoluto ya era bajo.

#### El paralelismo es explícito y configurable, no una heurística invisible. Con `--checkers 8` el build de vscode baja de 125.7s a 7.51s, es decir 16.7x respecto a TypeScript 6.

| Flag | Qué controla | Cuándo tocarlo |
| --- | --- | --- |
| `--checkers N` | Workers de type checking | Súbelo al número de cores del runner |
| `--builders N` | Workers de emit | Útil cuando el emit domina el tiempo |
| `--singleThreaded` | Desactiva el paralelismo | Contenedores o runners con 1-2 cores |

#### La memoria también mejora en lugar de empeorar. El build de vscode pasó de 5.2 GB a 4.2 GB de memoria agregada, un 18% menos, porque los workers comparten el grafo de tipos en vez de duplicarlo por proceso.

### El editor: type checking más rápido

#### El salto en el editor es, en la práctica, el que más se nota en el día a día. Abrir un archivo que contenía un error en el codebase de vscode pasó de 17.5s a menos de 1.3s: más de 13x más rápido.

#### El nuevo servidor de lenguaje además es más estable: reduce en más del 80% los comandos fallidos y en más del 60% los crashes del servidor frente a TypeScript 6.0.

| Métrica del editor | TypeScript 6 | TypeScript 7 |
| --- | --- | --- |
| Abrir un archivo con error (vscode) | 17.5s | menos de 1.3s (>13x) |
| Comandos fallidos del language server | Referencia | -80% |
| Crashes del language server | Referencia | -60% |
| `tsc --noEmit` en el repo de VS Code | 36s | 5s |
| `npm run watch` de VS Code | ~80s | ~20s |

#### El equipo de VS Code lo medió en su propio repositorio, que es el mejor banco de pruebas posible:

```bash
# Antes, con TypeScript 6
tsc --noEmit -p src/tsconfig.json     # 36s

# Después, con el compilador nativo (binario tsgo en la preview)
tsgo --noEmit -p src/tsconfig.json   # 5s
```

#### Su `npm run watch` completo pasó de unos 80s a unos 20s. Ten en cuenta que `tsgo` era el nombre del ejecutable durante la beta, en el paquete `@typescript/native-preview`: desde la GA, ese mismo ejecutable se llama `tsc` dentro del paquete `typescript`.

```tsx
// components/Facturacion.tsx
// Con el servicio de lenguaje nativo el error se marca al guardar, sin esperar a un build
type Factura = { id: string; importeCents: number; pagada: boolean }

export function EstadoFactura({ factura }: { factura: Factura }) {
  // TypeScript 7 marca aquí mismo: 'importeCents' es number, no string
  const etiqueta: string = factura.importeCents

  return <span>{etiqueta}</span>
}
```

### Cómo migrar a TypeScript 7 hoy

#### La migración es drop-in porque el comportamiento es idéntico: mismo `tsconfig.json`, mismos mensajes de error, mismo JavaScript emitido. Lo único que cambia es la velocidad.

```bash
# 1. TypeScript 7 estable (mismo paquete npm, binario tsc)
npm i -D typescript@latest

# 2. Comprobar la versión
npx tsc --version
# Version 7.0.x

# 3. Preview, si todavía quieres el binario tsgo aislado
npm i -D @typescript/native-preview
npx tsgo --version
```

```json
// package.json — antes (TypeScript 6)
{
  "scripts": {
    "typecheck": "tsc --noEmit -p tsconfig.json",
    "typecheck:watch": "tsc --noEmit -p tsconfig.json --watch"
  }
}
```

```json
// package.json — después (TypeScript 7)
{
  "scripts": {
    "typecheck": "tsc --noEmit -p tsconfig.json",
    "typecheck:ci": "tsc --noEmit -p tsconfig.json --checkers 8",
    "typecheck:watch": "tsc --noEmit -p tsconfig.json --watch"
  }
}
```

```bash
# Modo watch: re-tipa solo lo que cambia, con la latencia de un editor
npx tsc --noEmit -p tsconfig.json --watch

# Con el paquete de preview, el equivalente es
npx tsgo --noEmit -p tsconfig.json --watch
```

#### Dos avisos de DX: los scripts que apunten a `tsgo` (preview) y las rutas absolutas al binario. Con la GA el entry point vuelve a ser `tsc`, así que conviene revisar los scripts antes de publicar nada.

### Integración con CI y monorepos

#### En CI el cambio se nota en el tiempo total del pipeline, y ahí es donde los minutos de más se pagan de verdad.

```yaml
# .github/workflows/typecheck.yml
name: Typecheck
on: [pull_request]
jobs:
  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      # El número de checkers debe coincidir con los cores del runner
      - run: npm run typecheck:ci
      # Antes ~7.5 min, después ~1.25 min en el caso de Slack
```

```typescript
// tsconfig.json (raíz del monorepo) — referencias de proyecto, sin cambios
{
  "files": [],
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/web" },
    { "path": "./apps/dashboard" }
  ]
}
```

#### Las referencias de proyecto y `tsc --build` siguen funcionando igual, así que un monorepo no necesita reescribir su `tsconfig`. Lo que sí conviene es medir el paralelismo real: el número de workers por defecto puede no agotar los cores de tu runner.

#### Slack redujo su type check en CI de unos 7.5 minutos a unos 1.25 minutos y con ello eliminó el 40% del tiempo de su cola de merges. Vanta también ha reportado mejoras similares. Son cifras de equipos que ya tenían el type check como cuello de botella, no de un proyecto pequeño.

### Limitaciones y casos donde NO conviene migrar

#### La limitación importante, y la única de verdad: TypeScript 7.0 no expone todavía una API programática estable.

- **Sin Compiler API**: todo lo que consuma `typescript.CompilerAPI` de forma programática (transformadores, extractores de AST, herramientas de análisis) debe esperar al menos a TypeScript 7.1.
- **Plugins y linters que dependan de la API**: comprueba el soporte de tu plugin antes de migrar. Un linter construido sobre el Compiler API todavía no puede funcionar contra TypeScript 7.
- **Nombre del binario**: revisa los scripts que apunten a `tsgo` (preview) o a una ruta absoluta del binario. La GA usa el entry point `tsc` del paquete `typescript`.
- **Monorepos muy grandes**: el paralelismo por defecto puede no ser óptimo para tu topología de referencias; mide y ajusta `--checkers` antes de asumir el mejor resultado.
- **Proyectos pequeños**: si tu `tsc --noEmit` tarda 3 segundos, el salto no aporta nada y solo te introduces el riesgo de una migración.

| Superficie | Estado en TypeScript 7.0 | Nota |
| --- | --- | --- |
| Type checking y emisión de JavaScript | Idéntico a TypeScript 6 | Port fiel, misma lógica |
| `tsconfig.json` y sus opciones | Sin cambios | Las mismas opciones |
| Referencias de proyecto y `tsc --build` | Soportado | Mismo comportamiento |
| Servicio de lenguaje en el editor | Nuevo, más rápido | Menos comandos fallidos y menos crashes |
| API programática del compilador | No disponible | Se espera en 7.1 o posterior |
| Plugins de editor basados en esa API | No soportados | Dependen de la API programática |

#### El equipo de TypeScript mantiene un ritmo de releases de una feature cada 3-4 meses, así que la API programática es cuestión de un trimestre, no de años. Mientras tanto, si tu toolchain depende de la API, la decisión correcta es esperar.

### Checklist práctico para adoptar TypeScript 7

#### Si quieres adoptarlo hoy, esta es la secuencia que menos riesgo da:

- **Mide antes**: anota `time npx tsc --noEmit -p tsconfig.json` en local y la duración real del job de type check en CI.
- **Compara la salida**: en una rama, instala `typescript@latest` y verifica que la lista de errores es idéntica a la de TypeScript 6. Debería serlo.
- **Cambia solo los scripts**: sustituye las llamadas directas por `npm run typecheck` y `npm run typecheck:ci`.
- **Ajusta el paralelismo a tus cores**: prueba `--checkers` y `--builders` en lugar de dejar los valores por defecto.
- **Cuida la memoria en CI**: si tu runner tiene límite de RAM, baja los workers o usa `--singleThreaded`.
- **Revisa las dependencias que usan la Compiler API**: si algo la necesita, esa parte se queda en TypeScript 6 hasta la 7.1.
- **Activa el compilador nativo en el editor**: es el cambio con mejor retorno para el desarrollador, aunque no cambies ni una línea de CI.
- **Fija la versión**: usa un rango exacto en `package.json` y actualiza de forma controlada, porque el ritmo de releases es alto.

### Conclusiones

#### TypeScript 7 es el cambio más grande en el tooling de TypeScript desde hace años y, a diferencia de otros saltos de rendimiento, no cambia la semántica: la lógica de type checking es la misma, los mensajes son los mismos y el código de tu proyecto no se toca.

#### Los números son reales y están publicados: 8x-12x en builds completos, 16.7x con `--checkers 8`, un 18% menos de memoria y un editor que pasa de 17.5s a menos de 1.3s al abrir un archivo con errores. El caso de Slack, de 7.5 minutos a 1.25 minutos en CI, es exactamente la clase de problema que esto resuelve.

#### Pero el valor depende del tamaño del proyecto. En un monorepo grande, en un CI lento o en un editor que tarda en responder, es transformador. En un proyecto de 20 archivos que compila en 2 segundos, es irrelevante y solo añade ruido.

#### La única cautela real es la API programática: sin Compiler API estable hasta la 7.1, quien dependa de plugins o linters construidos sobre ella debe esperar un trimestre. Para el resto, la recomendación es clara: instala `typescript@latest`, mide y adoptalo.
