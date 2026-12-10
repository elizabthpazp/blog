---
title: "Web Development"
subtitle: "TypeScript 7 native in Go: compile your project 10x faster"
description: "TypeScript 7 is the native Go port of the TypeScript compiler: 8-12x faster builds, an instant editor, multithreading and a migration that touches no code."
date: "04 November 2026"
image: "./typescript-7-nativo-go-2026.svg"
icon: "./typescript7-icon.svg"
language: "js"
---

![TypeScript 7 native in Go](./typescript-7-nativo-go-2026.svg)

# TypeScript 7 native in Go:
## compile your project 10x faster

04 November 2026

#### TypeScript 7 is the native Go port of the TypeScript compiler: 8-12x faster builds, an instant editor, multithreading and a migration that touches no code.

### What is TypeScript 7 and why it exists

#### TypeScript 7 is the TypeScript compiler rewritten in Go. It is not an experimental mode nor a wrapper around the current compiler: it is a native port of the full compiler and of the language service, with the same type checking logic.

#### Microsoft announced it on July 8, 2026, with a post by Daniel Rosenwasser on the official TypeScript devblog. The beta shipped on April 21, 2026 and the release candidate on June 18, 2026. TypeScript 6.0 is the last version implemented in JavaScript: from 7 onwards, the release line continues in Go.

#### The reason is a technical ceiling. The compiler was written in TypeScript and ran on Node.js, so it inherited the cost of V8, the cost of garbage collection and the cost of a single JavaScript thread. In repositories with hundreds of thousands of lines, that ceiling was already visible on every build and on every file save.

| Aspect | TypeScript 6 | TypeScript 7 |
| --- | --- | --- |
| Implementation | JavaScript running on Node.js | Go compiled to a native binary |
| Concurrency | Single-threaded inside the Node.js process | Multithreaded with shared memory |
| Full build of the vscode repo | 125.7s | 10.6s |
| Aggregate memory on that build | 5.2 GB | 4.2 GB |
| Programmatic API (Compiler API) | Stable | Not available until TypeScript 7.1 |
| npm package and binary | `typescript` / `tsc` | `typescript` / `tsc` (the same ones) |

#### The good news for the migration is that neither the package name nor the binary name changes: `typescript` is still the package and `tsc` is still the entry point. During the beta it shipped separately, as `@typescript/native-preview`, with the `tsgo` binary.

### How the native Go port works

#### "Native port" means a faithful reimplementation, not a proxy. The team kept the structure and the logic of the original codebase, so the type checking logic is structurally identical to TypeScript 6 and results stay consistent and compatible across both versions.

#### In practice, "native" comes down to three technical decisions:
- **A binary compiled ahead-of-time in Go**, with no V8, no JIT and no Node.js garbage collector.
- **A runtime with goroutines and its own scheduler**, so the compiler can spread work across threads without blocking the process.
- **Shared memory between workers**: several workers type check different parts of the program in parallel and query the same type graph without serializing it.

#### The second half of the gain is not "native code", it is parallelism. Anders Hejlsberg put it like this: *"We quickly realized we could get 10x, half of it from being native code, and the other half from being able to take advantage of shared memory concurrency."* Half comes from no longer running the compiler on V8; the other half from being able to work on the same type graph in parallel.

```bash
# Parallelism settings of the native compiler
tsc --checkers 8 -p tsconfig.json     # type checking workers
tsc --builders 4 -p tsconfig.json     # emit workers
tsc --singleThreaded -p tsconfig.json # no parallelism (CI with 1-2 cores)
```

### Real benchmarks: TypeScript 7 vs TypeScript 6

#### TypeScript 7 performance is the most searched angle of this launch, and the numbers Microsoft published measure a full build (type check plus emit) across five real repositories:

| Repository | TypeScript 6 | TypeScript 7 | Speedup |
| --- | --- | --- | --- |
| vscode | 125.7s | 10.6s | 11.9x |
| sentry | 139.8s | 15.7s | 8.9x |
| bluesky | 24.3s | 2.8s | 8.7x |
| playwright | 12.8s | 1.47s | 8.7x |
| tldraw | 11.2s | 1.46s | 7.7x |

#### The range usually quoted is 8x to 12x, and the pattern is clear: the bigger the repository, the more headroom there is. On small projects the relative gain is smaller, because the absolute time was already low.

#### Parallelism is explicit and configurable, not an invisible heuristic. With `--checkers 8` the vscode build drops from 125.7s to 7.51s, that is 16.7x against TypeScript 6.

| Flag | What it controls | When to touch it |
| --- | --- | --- |
| `--checkers N` | Type checking workers | Raise it to the number of runner cores |
| `--builders N` | Emit workers | Useful when emit dominates the time |
| `--singleThreaded` | Disables parallelism | Containers or runners with 1-2 cores |

#### Memory improves too instead of getting worse. The vscode build went from 5.2 GB to 4.2 GB of aggregate memory, 18% less, because workers share the type graph instead of duplicating it per process.

### The editor: faster type checking

#### The jump in the editor is, in practice, the one you notice most in daily work. Opening a file that contained an error in the vscode codebase went from 17.5s to under 1.3s: more than 13x faster.

#### The new language server is also more stable: it reduces failing language server commands by more than 80% and server crashes by more than 60% against TypeScript 6.0.

| Editor metric | TypeScript 6 | TypeScript 7 |
| --- | --- | --- |
| Opening a file with an error (vscode) | 17.5s | under 1.3s (>13x) |
| Failing language server commands | Baseline | -80% |
| Language server crashes | Baseline | -60% |
| `tsc --noEmit` on the VS Code repo | 36s | 5s |
| VS Code `npm run watch` | ~80s | ~20s |

#### The VS Code team measured it on its own repository, which is the best test bench available:

```bash
# Before, with TypeScript 6
tsc --noEmit -p src/tsconfig.json     # 36s

# After, with the native compiler (tsgo binary in the preview)
tsgo --noEmit -p src/tsconfig.json   # 5s
```

#### Their full `npm run watch` went from roughly 80s to roughly 20s. Keep in mind that `tsgo` was the executable name during the beta, in the `@typescript/native-preview` package: since GA, that same executable is called `tsc` inside the `typescript` package.

```tsx
// components/Facturacion.tsx
// With the native language service the error is flagged on save, without waiting for a build
type Factura = { id: string; importeCents: number; pagada: boolean }

export function EstadoFactura({ factura }: { factura: Factura }) {
  // TypeScript 7 flags it right here: 'importeCents' is number, not string
  const etiqueta: string = factura.importeCents

  return <span>{etiqueta}</span>
}
```

### How to migrate to TypeScript 7 today

#### The migration is drop-in because the behaviour is identical: same `tsconfig.json`, same error messages, same emitted JavaScript. The only thing that changes is the speed.

```bash
# 1. TypeScript 7 stable (same npm package, tsc binary)
npm i -D typescript@latest

# 2. Check the version
npx tsc --version
# Version 7.0.x

# 3. Preview, if you still want the tsgo binary on its own
npm i -D @typescript/native-preview
npx tsgo --version
```

```json
// package.json — before (TypeScript 6)
{
  "scripts": {
    "typecheck": "tsc --noEmit -p tsconfig.json",
    "typecheck:watch": "tsc --noEmit -p tsconfig.json --watch"
  }
}
```

```json
// package.json — after (TypeScript 7)
{
  "scripts": {
    "typecheck": "tsc --noEmit -p tsconfig.json",
    "typecheck:ci": "tsc --noEmit -p tsconfig.json --checkers 8",
    "typecheck:watch": "tsc --noEmit -p tsconfig.json --watch"
  }
}
```

```bash
# Watch mode: it re-checks only what changed, with editor-grade latency
npx tsc --noEmit -p tsconfig.json --watch

# With the preview package the equivalent is
npx tsgo --noEmit -p tsconfig.json --watch
```

#### Two DX warnings: scripts that point at `tsgo` (preview) and absolute paths to the binary. With GA the entry point is back to `tsc`, so it is worth reviewing your scripts before you ship.

### CI and monorepo integration

#### In CI the change shows up in the total pipeline time, and that is where the extra minutes actually get paid for.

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
      # The number of checkers should match the runner cores
      - run: npm run typecheck:ci
      # Before ~7.5 min, after ~1.25 min in Slack's case
```

```typescript
// tsconfig.json (monorepo root) — project references, unchanged
{
  "files": [],
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/web" },
    { "path": "./apps/dashboard" }
  ]
}
```

#### Project references and `tsc --build` keep working the same way, so a monorepo does not need to rewrite its `tsconfig`. What is worth doing is measuring the real parallelism: the default worker count may not saturate your runner cores.

#### Slack cut its CI type checking from roughly 7.5 minutes to roughly 1.25 minutes, which eliminated 40% of their merge queue time. Vanta also reported similar gains. Those are numbers from teams that already had type checking as a bottleneck, not from a small project.

### Limitations and when NOT to migrate

#### The important limitation, and the only real one: TypeScript 7.0 does not expose a stable programmatic API yet.

- **No Compiler API**: anything that consumes `typescript.CompilerAPI` programmatically (transformers, AST extractors, analysis tooling) has to wait for at least TypeScript 7.1.
- **Plugins and linters that depend on the API**: check your plugin support before migrating. A linter built on the Compiler API cannot run against TypeScript 7 yet.
- **Binary name**: review scripts that point at `tsgo` (preview) or at an absolute path to the binary. GA uses the `tsc` entry point of the `typescript` package.
- **Very large monorepos**: the default parallelism may not be optimal for your reference topology; measure and tune `--checkers` before assuming the best possible result.
- **Small projects**: if your `tsc --noEmit` takes 3 seconds, the jump buys you nothing and only adds migration risk.

| Surface | Status in TypeScript 7.0 | Note |
| --- | --- | --- |
| Type checking and JavaScript emit | Identical to TypeScript 6 | Faithful port, same logic |
| `tsconfig.json` and its options | Unchanged | The same options |
| Project references and `tsc --build` | Supported | Same behaviour |
| Language service in the editor | New, faster | Fewer failing commands and fewer crashes |
| Compiler programmatic API | Not available | Expected in 7.1 or later |
| Editor plugins built on that API | Not supported | They depend on the programmatic API |

#### The TypeScript team keeps a release cadence of one feature every 3-4 months, so the programmatic API is a matter of a quarter, not of years. Meanwhile, if your toolchain depends on the API, the right call is to wait.

### Practical checklist to adopt TypeScript 7

#### If you want to adopt it today, this is the sequence with the least risk:

- **Measure first**: record `time npx tsc --noEmit -p tsconfig.json` locally and the real duration of the type check job in CI.
- **Compare the output**: on a branch, install `typescript@latest` and verify the error list is identical to TypeScript 6. It should be.
- **Change only the scripts**: replace direct calls with `npm run typecheck` and `npm run typecheck:ci`.
- **Tune parallelism to your cores**: try `--checkers` and `--builders` instead of leaving the defaults in place.
- **Watch memory in CI**: if your runner has a RAM limit, lower the worker count or use `--singleThreaded`.
- **Audit dependencies that use the Compiler API**: if something needs it, that part stays on TypeScript 6 until 7.1.
- **Enable the native compiler in the editor**: it is the change with the best return for developers, even if you do not touch a single CI line.
- **Pin the version**: use an exact range in `package.json` and update in a controlled way, because the release cadence is high.

### Conclusions

#### TypeScript 7 is the biggest change in the TypeScript tooling in years and, unlike other performance jumps, it does not change semantics: the type checking logic is the same, the messages are the same and your project code is not touched.

#### The numbers are real and published: 8x-12x on full builds, 16.7x with `--checkers 8`, 18% less memory and an editor that goes from 17.5s to under 1.3s when opening a file with errors. Slack's case, from 7.5 minutes to 1.25 minutes in CI, is exactly the class of problem this solves.

#### But the value depends on the size of the project. In a large monorepo, on slow CI or in an editor that is slow to answer, it is transformative. On a 20-file project that compiles in 2 seconds, it is irrelevant and only adds noise.

#### The one real caution is the programmatic API: without a stable Compiler API until 7.1, anyone depending on plugins or linters built on top of it has to wait a quarter. For everyone else the recommendation is clear: install `typescript@latest`, measure and adopt it.
