---
name: code-guidelines
description: Apply maintainable coding standards for correctness, simplicity, consistency, design, file structure, naming, abstraction, control flow, complexity, and testing. Use when implementing features, fixing bugs, refactoring code, or reviewing proposed code changes in any language or framework.
---

# Code Guidelines

All rules are mandatory. Apply them together. When rules conflict, follow the priority order below.

## Priorities

1. Meet required behaviour and preserve correctness.
2. Use the fewest concepts and least indirection that remain clear and correct.
3. Minimise coupling and keep change boundaries clear.
4. Follow established codebase patterns.

## Design

- Implement the smallest complete design that satisfies current requirements.
- Refactor existing code when it reduces code, simplifies design, or establishes one source of truth.
- Remove obsolete code, compatibility layers, unreachable code, and structure without a current requirement.
- Use direct, explicit code.
- Isolate side effects.
- Always use unidirectional data flow: data down, actions up.
- Derive values instead of storing redundant state.
- Do not rely on hidden mutation, implicit behaviour, or call order; express dependencies through parameters and return values.
- Make setup, cleanup, and cancellation explicit.
- Pass only the values a function uses; do not pass broad context objects.
- Map transport and persistence models to internal types at system boundaries; do not pass mutable DTOs or ORM entities through internal logic.
- Reuse an existing helper when it implements the required behaviour.
- Use APIs as intended and within their explicit contracts; do not exploit internal timing, ordering, or mutation to make them fit another purpose.
- Implement current requirements only; do not solve hypothetical problems.
- Handle an edge case only when supported by requirements, documented behaviour, observed usage, production evidence, or realistic failure modes.

## File Structure

- Make files read like a blog post: put the primary function, component or class first, then its supporting code in the order the reader meets it.
- Within each supporting section, put the main function or type before its helpers. Keep constants and types in the section that uses them.
- Start each section with a titled block comment:

  ```ts
  /* -------------------------------------------------------------------------------------------------
   * createCss
   * -----------------------------------------------------------------------------------------------*/
  ```

- Export at the bottom of the file, after a divider, so its public contract is visible at a glance. Do not export inline.

  ```ts
  /* ---------------------------------------------------------------------------------------------- */

  export { createCss, css };
  export type { TokenamiCSS, Variants };
  ```

- Initialise module-level values before any code that uses them while the file loads.
- Do not reorder existing files as part of unrelated changes.

## Naming and Code Comments

- Name code after its business or domain intent, not its operation.
- Extract conditions into named booleans when they combine multiple conditions or span multiple lines.
- Assign function results to named variables before passing them to another function.
- Add code comments only for context, constraints, assumptions, or behaviour the code cannot express.
- When an invariant is not evident from the code, add a code comment explaining why it exists and what behaviour could break if it changes.

## Abstraction and Duplication

- Do not create speculative abstractions, placeholders, or single-use extractions.
- Evaluate duplication by shared responsibility or behaviour, not just textual or structural similarity.
- Do not create a shared abstraction before two instances exist; two instances trigger evaluation, not automatic abstraction.
- Create an abstraction only when instances share behaviour or responsibility and the same reason to change.
- Abstract only the shared behaviour; do not couple unrelated cases.

## Control Flow and Complexity

- Use guard clauses for invalid or exceptional cases; keep the main path flat.
- Do not use non-null assertions that rely on a separate guard. Validate and narrow nullable values at their own boundary so safety survives moving or removing other code.
- Use `if` for asymmetric decisions.
- Use `switch` for symmetric cases over one finite discriminant.
- Use polymorphism or strategies when branches implement distinct algorithms or have independent reasons to change.
- When the same business field is branched on repeatedly, evaluate a shared abstraction and apply the duplication rule before creating it.
- Always validate and normalise external data at system boundaries.
- Use the simplest algorithm and control flow that meet the requirements and expected data scale.
- Do not add abstraction, indirection, state, or branching without a concrete need.
- Do not use `O(n²)` operations on collections that are not explicitly bounded when a lower-complexity solution meets the requirements.
- Use `match()` or `matchAll()` for regular-expression handling.
- Do not use stateful regular-expression iteration that depends on mutable `lastIndex`.

## React

Follow [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect).

- Derive values from props and state during render; do not sync them into state with an effect. Use `useMemo` only for measured expensive calculations.
- Handle work caused by a user interaction, including notifying parents, in the event handler that caused it.
- Reset a component's state by changing its `key`, not with an effect.
- Use `useEffect` or `useLayoutEffect` only as a last resort to synchronise with an external system.
- Use `useSyncExternalStore` to sync with existing external non-React code only.

## Tests

- Add or update tests only for changes affecting user-visible behaviour, public contracts, error handling, diagnostics, required edge cases, or logic with known regression risk.
- Use focused tests to cover changed behaviour and documented or reachable failure modes.
