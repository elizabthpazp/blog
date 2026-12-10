---
title: "Inteligencia Artificial"
subtitle: "Spec-Driven Development: desarrolla con IA usando specs ejecutables"
description: "Spec-Driven Development en 2026: la spec como contrato versionado entre humanos y agentes. Kiro, GitHub Spec Kit, BMAD y OpenSpec con flujo de trabajo real."
date: "09 diciembre 2026"
image: "./spec-driven-development-2026.svg"
icon: "./spec-icon.svg"
language: "js"
---

![Spec-Driven Development con IA en 2026](./spec-driven-development-2026.svg)

# Spec-Driven Development:
## desarrolla con IA usando specs ejecutables

09 diciembre 2026

#### Spec-Driven Development en 2026: la spec como contrato versionado entre humanos y agentes. Kiro, GitHub Spec Kit, BMAD y OpenSpec con flujo de trabajo real.

### Qué es Spec-Driven Development y qué no es

#### El **spec-driven development** (desarrollo guiado por especificaciones) invierte el flujo clásico: la especificación es la fuente de verdad y el código pasa a ser un artefacto secundario, generado o verificado. Es el mismo salto mental que llevarte de un archivo `.c` a un binario. En lugar de programar primero y documentar después, escribes una especificación clara del comportamiento deseado, de ahí derivas un plan, lo divides en tareas atómicas y solo entonces generas código.

#### El bucle tiene cuatro fases con una compuerta humana entre cada una: **especificar**, **planificar**, **desglosar en tareas** e **implementar**. Un trabajo de 2026 en arXiv (2602.00180) lo define así: *"Spec-driven development (SDD) inverts the traditional workflow by treating specifications as the source of truth and code as a generated or verified secondary artifact."*

- **Especificar**: el agente redacta la spec en notación EARS; tú corriges la intención, no la sintaxis.
- **Planificar**: el agente deriva módulos, modelo de datos y riesgos de la spec ya aprobada.
- **Desglosar**: la spec se parte en tareas atómicas, cada una con un criterio de aceptación verificable.
- **Implementar y verificar**: el agente genera el código y lo contrasta contra los criterios de aceptación.

#### No es TDD con otro nombre: la diferencia es **la dirección de la flecha**. En TDD el test es el primer artefacto y el código nace de él; en SDD la spec es el primer artefacto y de ella se derivan el código y los tests. Con el vibe coding la diferencia es de contrato: allí el prompt es efímero; aquí la spec vive en el repositorio, se versiona y se revisa como el resto del código. Las cuatro prácticas se distinguen en esto:

| Enfoque | Artefacto principal | Quién lo escribe | Cuándo se verifica | Modo de fallo principal |
| --- | --- | --- | --- | --- |
| **Spec-Driven Development** | `spec.md` versionado | El agente redacta, la persona define la intención | Contra los criterios de aceptación, antes del merge | La spec caduca y el código deriva sin que nadie lo note |
| **TDD** | El test | La persona, con apoyo del IDE | En cada ciclo rojo/verde, antes de la implementación | Tests que verifican la implementación en vez del comportamiento |
| **Vibe coding** | El prompt | La persona, iterando en el chat | En la prueba manual, si la hay | Código plausible que nadie ha leído ni puede mantener |
| **Waterfall clásico** | El documento de requisitos | Analistas y responsables de producto | En la fase de pruebas, al final del proyecto | El software llega tarde y el entorno real ya ha cambiado |

### Por qué funciona con agentes de IA

#### Una spec bien escrita funciona como un **super-prompt**: parte un problema grande en componentes modulares que caben en la ventana de contexto del agente y que el modelo puede verificar uno por uno. Ese es el mecanismo por el que un agente deja de divagar y empieza a producir algo repetible.

#### Los datos son modestos y conviene leerlos sin adornos. Estudios controlados citados en arXiv:2602.00180 reportan **reducciones de error de hasta el 50%** en código generado por LLM cuando las specs son refinadas por personas. No es una garantía: es una señal de que el cuello de botella estaba en la definición del trabajo, no en la generación.

#### El marco que mejor explica el fenómeno es **Agent = Model + Harness** (Böckeler y Fowler, 2026, citado en arXiv:2609.00252). El modelo es la misma variable para todos; lo que separa a un agente que entrega código mantenible de otro que no lo entrega es el *harness*: convenciones del repositorio, comandos de verificación, plantillas y contrato de revisión. SDD es, en la práctica, un **harness metodológico** alrededor del agente: define qué artefacto manda, quién lo escribe y cómo se comprueba.

#### El mismo trabajo distingue dos arneses: el **técnico**, que rodea al agente (herramientas, permisos, comandos de test), y el **metodológico**, que rodea al equipo (roles, revisiones, propiedad de la spec). Y fija la regla que separa SDD de las modas: cuando la especificación y el artefacto discrepan, **la especificación es la fuente de verdad**, y la discrepancia se resuelve re-derivando el artefacto o enmendando la spec, **nunca con ediciones silenciosas**. Cada artefacto guarda trazabilidad explícita hacia la spec que lo originó, y un equipo opera bajo SDD cuando todo cambio no trivial planificado nace de una spec escrita y versionada.

### Varios agentes en paralelo con git worktree

#### El paralelismo es donde SDD se separa del uso personal. arXiv:2609.00252 identifica el **git worktree** como la pieza central del trabajo agéntico paralelo: cada agente recibe su propio directorio de trabajo enlazado, su índice privado y su rama, pero todos comparten un único almacén de objetos. No hay copias del repositorio ni conflictos de índice.

```bash
# Un agente, un worktree, una rama, un único almacén de objetos
git worktree add ../wt-agent-a -b agent/a-password-reset main
git worktree add ../wt-agent-b -b agent/b-rate-limiter   main

# Cada agente trabaja en su directorio con su índice privado
cd ../wt-agent-a && npm test && git add -A && git commit -m "feat: issue single-use reset tokens"
cd ../wt-agent-b && npm test && git add -A && git commit -m "feat: sliding window rate limiter"

# De vuelta al worktree principal, se integra una rama cada vez
cd - && git merge --no-ff agent/a-password-reset
git worktree list && git worktree remove ../wt-agent-b && git worktree prune
```

#### Dos reglas prácticas. Cada worktree corre en su rama y **nunca** se hace merge masivo de varios agentes a la vez. Y la integración ocurre en el worktree principal, donde una persona lee el diff contra la spec antes de fusionar: el worktree convierte el merge en el punto de control real.

### La anatomía de una spec: EARS notation

#### Una spec que un agente puede cumplir tiene estructura fija. Lo habitual es una carpeta por funcionalidad, versionada en el mismo repositorio que el código, con un índice de specs en el README:

```bash
specs/
  001-password-reset/
    spec.md      # qué: requisitos EARS y criterios de aceptación
    plan.md      # cómo: módulos, datos, riesgos, fuera de alcance
    tasks.md     # qué sigue: tareas atómicas con criterio verificable
```

#### El cuerpo de `spec.md` usa **EARS notation** (Easy Approach to Requirements Syntax), la notación que reduce la ambigüedad hasta el punto de que un agente puede comprobarla:

- **Event-driven**: `When <trigger>, the system shall <response>`.
- **Unwanted behaviour**: `If <condition>, then the system shall <response>`.
- **State-driven**: `While <state>, the system shall <response>`.
- **Optional feature**: `Where <feature is included>, the system shall <response>`.
- **Ubiquitous**: `The system shall <response>`.

```markdown
---
id: 001-password-reset
status: draft
owner: auth-platform
---

# Password reset

Users lose account access when they forget the password. The flow is spread across a server action, a mail template and a token table, and three bugs shipped in 2025 because the intended behaviour only lived in a PR body.

**REQ-1 Request the reset link**
Acceptance criteria:
1. WHEN a registered email is submitted, THEN the system SHALL respond 202.
2. IF the email is not registered, THEN the system SHALL respond 202 with an identical body and SHALL NOT reveal account existence.
3. IF the source IP made more than 5 requests in 10 minutes, THEN the system SHALL respond 429 and SHALL NOT send any email.

**REQ-2 Consume the token**
Acceptance criteria:
1. WHEN a valid token is submitted, THEN the system SHALL rotate the session and invalidate every other session of that user.
2. WHEN a token is consumed, THEN the system SHALL reject any second use.
3. WHEN a token is older than 30 minutes, THEN the system SHALL reject it.
```

```markdown
# Plan: password reset

**Approach.** Server action plus a token table: tokens stored hashed, 30 minute expiry, single use, and session rotation on success.

**Affected modules**
- `src/app/(auth)/forgot-password/page.tsx` - new request form
- `src/server/auth/reset-password.ts` - issue and consume tokens
- `src/server/mail/templates/reset-password.tsx` - email template

**Risks**
- Account enumeration through timing: same code path, constant time compare.
- Token reuse: consume and rotate inside a single transaction.
- Out of scope: MFA enrollment, SSO recovery and SMS fallback.
```

```markdown
# Tasks: password reset
- [ ] T1 Link every acceptance criterion id to its future test
- [ ] T2 Implement `createResetToken` with hashed storage and 30 minute expiry
- [ ] T3 Implement the `requestPasswordReset` action with the rate limit
- [ ] T4 Implement `confirmPasswordReset` that consumes the token and rotates
- [ ] T5 Render the reset email template with the single use link
- [ ] T6 Write property based tests for the expiry and single use invariants
- [ ] T7 Wire the verification gate: every criterion maps to a passing test
```

#### El reparto es deliberado. `spec.md` dice **qué** y es lo único normativo; `plan.md` dice **cómo** y puede cambiar sin romper el contrato; `tasks.md` es el tablero de trabajo. Cuando una spec se ensucia con decisiones de implementación, es que se ha mezclado el plan con la spec. Cada criterio lleva identificador (`REQ-1.2`) para que más adelante se pueda mapear a tests y commits.

### El ecosistema de herramientas en 2026

#### El movimiento lo empezó **AWS Kiro** en **julio de 2025**, con un flujo por fases (`requirements.md`, `design.md`, `tasks.md`) ejecutado por un agente; **GitHub Spec Kit** se anunció el mismo mes. Para 2026, cada herramienta grande trae su variante: Kiro, Spec Kit, Claude Code, Cursor, OpenSpec, **BMAD** (Breakthrough Method for Agile AI-Driven Development) y Tessl.

| Herramienta | Qué genera | Dónde viven las specs | Cómo verifica | Mejor para |
| --- | --- | --- | --- | --- |
| **GitHub Spec Kit** | Estructura `spec → plan → tasks` desde la CLI | `.specify/` y `specs/NNN-nombre/` | Checklist de tareas enlazado a los criterios de aceptación | Repos con pull requests y personas revisando |
| **AWS Kiro** | `requirements.md`, `design.md`, `tasks.md` por fases | `specs/` dentro del repositorio | Requisitos EARS y tareas verificadas por fase | Equipos que quieren el flujo guiado paso a paso |
| **BMAD** | Artefactos de especificación y planificación con agentes por rol | Carpeta de agente por tipo de agente | Agentes de QA que derivan las pruebas de los criterios | Equipos grandes con varios roles y procesos |
| **OpenSpec** | Cambios propuestos con su especificación | `openspec/changes/{id}/` | Revisión del cambio antes de aplicarlo al código | Repos con muchos cambios incrementales |
| **Tessl** | Código **y** tests a partir de la spec (spec-as-source) | Specs en el repositorio, junto al código | Los tests se generan con el código, no después | Equipos que quieren la spec ejecutable |
| **Claude Code / Cursor** | Comandos de slash que rellenan plantillas | Carpeta `specs/` que creas tú | Depende de ti: el agente ejecuta los tests que le pidas | Control manual, sin dependencia de plataforma |

#### **BMAD** merece un detalle: trata la especificación y la planificación como artefactos de primera clase y define agentes con función separada (Analyst, Product Manager, Architect, Developer, Scrum Master). No es un prompt gigante, es un reparto de roles, y ese reparto es lo que permite dividir el trabajo entre personas. Kiro, por su parte, usa un directorio `specs/` en el repositorio; Spec Kit es de CLI y genera el andamiaje `spec → plan → tasks`; Tessl usa el modelo spec-as-source, donde la spec es la fuente que genera código y tests.

### Un bucle completo, de la spec al test

#### Este es el ciclo real, con Spec Kit como ejemplo. La sintaxis exacta cambia entre versiones y herramientas; el flujo, no.

```bash
npm install -g @github/spec-kit
specify init --here --ai claude
# Especificar: el agente redacta, tu corriges la intención
/specify "Password reset with single use tokens, 30 minute expiry, no enumeration"
# Revisar la spec como si fuera un pull request
$EDITOR specs/001-password-reset/spec.md
# Planificar: el plan se deriva de la spec ya aprobada
/plan specs/001-password-reset/spec.md
# Desglosar: tareas atómicas y verificables
/tasks specs/001-password-reset/plan.md
# Implementar una tarea en su propio worktree
git worktree add ../wt-001-t3 -b feature/001-password-reset-t3
/implement specs/001-password-reset/tasks.md --task T3
# Verificar: el agente mapea cada criterio a su test
/verify specs/001-password-reset/spec.md
```

#### El paso que más importa es el último. El agente no termina cuando el código compila: tiene que devolver un mapa entre cada criterio de aceptación de la spec y el test que lo cubre.

```json
{
  "spec": "specs/001-password-reset/spec.md",
  "criteria": [
    { "id": "REQ-1.2", "given": "an unregistered email", "when": "a reset is requested",
      "then": "the body matches the registered branch", "test": "tests/auth/reset.property.test.ts#no-enumeration" },
    { "id": "REQ-2.3", "given": "a token older than 30 minutes", "when": "it is consumed",
      "then": "the request is rejected", "test": "tests/auth/reset.property.test.ts#expiry" }
  ],
  "gate": "npm test && every criterion maps to a passing test"
}
```

#### Si un criterio no tiene test asignado, la tarea no está terminada. Esa es la distancia entre "el agente dijo que funciona" y "hay evidencia versionada de que funciona". Y como el modelo es no determinista, la evidencia se refuerza con **property-based testing** (PBT): en vez de comprobar casos concretos se comprueban invariantes de la spec sobre miles de entradas generadas, de modo que el test no depende de la implementación que el agente escribió hoy.

```typescript
import { expect, it } from "vitest";
import fc from "fast-check";
import { createResetToken, consumeResetToken } from "@/server/auth/reset-password";

// REQ-2.2 a token can be consumed at most once, whatever the implementation is.
it("consumes a token exactly once", async () => {
  await fc.assert(fc.asyncProperty(fc.uuid(), async (id) => {
    const token = await createResetToken(id);
    expect(await consumeResetToken(token)).toBe(true);
    expect(await consumeResetToken(token)).toBe(false);
  }), { numRuns: 100 });
});
// REQ-2.3 a token older than 30 minutes is always rejected
it("rejects tokens older than 30 minutes", async () => {
  await fc.assert(fc.asyncProperty(fc.date({ max: new Date("2026-01-01") }), async (issuedAt) => {
    expect(await consumeResetToken(await createResetToken("user-1", { issuedAt }))).toBe(false);
  }), { numRuns: 100 });
});
```

### Los fallos honestos de Spec-Driven Development

#### Un estudio de SDD como se practica, no como se predica (arXiv:2608.25202), encontró cosas incómodas que conviene tener en la cabeza antes de montar el proceso en tu equipo. Los agentes redactaban las specs mientras los participantes aportaban la intención y revisaban; las specs se refinaban de forma iterativa; el código se verificaba sobre todo con tests escritos por los propios agentes.

| Fallo | Qué pasa en la práctica | Mitigación |
| --- | --- | --- |
| **Spec decay** | La spec se escribe una vez y nunca se actualiza; el código y el documento divergen en silencio | Archivar specs, detectar cambios de código sin spec asociada y redactar la actualización a partir de tickets y diffs para que una persona la confirme |
| **El "cómo" se filtra en la spec** | Casi todo el mundo mete decisiones de implementación dentro de la spec; ayuda al agente, pero la hace frágil | Mantener `spec.md` en el "qué" y `plan.md` en el "cómo", y revisar el diff de la spec en el pull request |
| **El coste se desplaza, no desaparece** | SDD mueve esfuerzo del código a la planificación; el tiempo total no baja de forma clara | Medir el coste real por funcionalidad (spec, plan, tareas, revisión) y compararlo con el tiempo de codificación que sustituye |
| **Los agentes se desvían de la spec** | Implementan algo cercano pero no exacto, y el test lo deja pasar | Exigir el mapa criterio a test y tratar la desviación como bug, no como mejora |
| **Coste de tokens** | Escribir, refinar y verificar consume bastante más contexto que pedir un fragmento de código | Dividir la spec en tareas atómicas: el contexto se paga una vez por tarea |
| **Ceremonia para cambios triviales** | Un arreglo de una línea genera el mismo proceso que una migración de datos | Definir un umbral por debajo del cual el cambio va como pull request normal |
| **La evidencia del vendedor no es neutral** | Las métricas de reducción de errores las publica quien vende el arnés, sin control externo | Contrastar con estudios externos y con tus propias métricas antes de reorganizar el equipo |

#### Contra el no-determinismo del modelo la respuesta no es rezar: es **property-based testing**, que verifica invariantes de la spec sea cual sea la implementación que salga. Y contra la deriva de la spec, las mitigaciones son operativas: archivar las specs, detectar cambios de código que no tienen spec asociada y redactar la actualización de la spec a partir de tickets y diffs, con confirmación humana. Una advertencia de método lo acompaña: **la evidencia de los vendedores de herramientas no es evidencia neutral**. Las reducciones de error que salen de un blog de producto no tienen grupo de control externo. Sirven como señal, no como argumento para reorganizar un equipo entero.

### Cómo adoptar SDD sin morir por ceremonia

#### La forma rápida de arruinar SDD es aplicarlo a todo. Empieza por un tipo de funcionalidad y deja que la evidencia decida si sigues.

- **Empieza por un tipo de feature**: por ejemplo endpoints nuevos o cambios de contrato de API, donde el comportamiento se puede enumerar sin ambigüedad.
- **Specs cortas**: de una a tres páginas. Si se pasa de eso, probablemente estés documentando el diseño en el sitio equivocado.
- **Revisa la spec como un pull request**: entra en el repositorio con la misma disciplina de revisión, auditoría y rollback que el código.
- **Un commit, un origen**: cada commit que implementa una tarea referencia el identificador de la spec, para poder volver del código a la spec.
- **La spec sobrevive al código**: es un documento durable; guarda el porqué de una decisión aunque el código cambie después.
- **Define el umbral de ceremonia**: si el cambio cabe en un pull request pequeño y no hay ambigüedad de requisitos, no hay spec.

- [ ] Hay un `specs/NNN-nombre/` por funcionalidad, versionado en el mismo repositorio.
- [ ] `spec.md` usa EARS y cada criterio de aceptación tiene identificador.
- [ ] `plan.md` y `tasks.md` están separados, y `tasks.md` mapea cada tarea a un criterio.
- [ ] El agente devuelve el mapa criterio a test antes de dar la tarea por terminada.
- [ ] Existe al menos una prueba de propiedad para las invariantes críticas.
- [ ] Hay un proceso para actualizar la spec cuando el código cambia: ticket, diff, spec.

### Conclusiones

#### **Spec-Driven Development es ingeniería real**, pero no es la respuesta a todo. Lo que aporta no es una técnica nueva de codificación: es una regla de precedencia entre artefactos (la spec manda) y un arnés metodológico alrededor del agente. Eso sobrevive al cambio de herramienta; el vendedor de este mes, no.

#### Los datos son reales pero modestos: reducciones de error de hasta el 50% en código generado por LLM cuando la spec la refina una persona, y una literatura académica que ya distingue entre SDD prescrita y SDD practicada. Lo que no es real es la promesa de que el coste total baja: los estudios muestran que el coste se desplaza de codificar a planificar, y que el equipo tiene que aprender a escribir specs, que es una habilidad nueva.

#### Mañana, en tu equipo: una funcionalidad, una spec de dos páginas en EARS, revisada como pull request, con tareas que mapean a criterios de aceptación y una prueba de propiedad para la invariante crítica. Nada más. Si en dos meses esa funcionalidad sale mejor, más rápido y con menos sorpresas que antes, sigues. Si no, ya tienes datos para cambiar de estrategia. Y una regla que no se negocia: cuando la spec y el código discrepen no hay ediciones silenciosas. O se re-deriva el artefacto, o se enmenda la spec y se explica por qué. Sin esa regla, el desarrollo guiado por especificaciones degenera en documentación decorativa.
