---
name: agent-native-development
description: Apply Factory AI's agent-native development trilogy — ban direct `useEffect` (use derived state, event handlers, `useMountEffect`, or data-fetching libraries); adopt Lint-Driven Development (encode architectural rules as ESLint/lint rules, not conventions in a style guide); and maintain Agent Readiness (AGENTS.md, predictable structure, named exports, colocated tests) so AI coding agents can operate reliably. ALWAYS ACTIVATE when writing or reviewing React components, refactoring side effects, adding or discussing lint rules, auditing a codebase for AI-agent readiness, setting up AGENTS.md, enforcing architectural boundaries, planning a codebase for use with Claude Code / Droid / Cursor / Copilot, or whenever a user mentions `useEffect`, side effects, data fetching, state sync, component lifecycle, lint-driven development, LDD, agent readiness, or agent-native codebases.
---

# Agent-Native Development

A codebase that is easy for AI agents is easy for humans too — but the reverse is not guaranteed. Agents read snapshots, not debugger timelines, and they operate inside a fixed context window. When patterns are implicit, agents guess; when patterns are enforced, agents comply. This skill teaches three compounding practices that Factory AI uses to keep agents effective:

1. **Ban direct `useEffect`** — timelines become trees; trees are parseable.
2. **Lint-Driven Development (LDD)** — architecture becomes a check, not a conversation.
3. **Agent Readiness** — the codebase itself is the interface agents work against.

Use them together. Each one reinforces the others: LDD enforces the no-`useEffect` rule; Agent Readiness is what LDD measures; and banning `useEffect` is one of the cleanest tree-shaped refactors you can do.

---

## Why Agent-Native?

`useEffect` turns a component *tree* into a *timeline*. To understand the code, an agent must mentally simulate renders, dependency changes, and cleanup — in a context window, without a debugger. Agents do this poorly. So do humans under time pressure.

Replacing effects with derived values, event handlers, and one-shot mount hooks restores the tree. Encoding those replacements as lint rules makes the tree a law. Measuring the codebase's adherence to those laws (Agent Readiness) turns it into a scoreboard you can improve against.

The goal is not "no side effects." The goal is **no hidden side effects**: every async, every cross-boundary write, every lifecycle dependency is named, located, and enforced.

---

## Pillar 1 — Never Call `useEffect` Directly

> **Rule.** Components must not import or call `useEffect`. The only escape hatch for true mount-time external-system sync is `useMountEffect`, defined once, project-wide.

```tsx
// src/shared/hooks/useMountEffect.ts
import { useEffect } from 'react';

export function useMountEffect(effect: () => void | (() => void)) {
  /* eslint-disable react-hooks/exhaustive-deps, no-restricted-syntax */
  useEffect(effect, []);
}
```

Direct `useEffect` is allowed *only* inside reusable custom hooks (like `useMountEffect` itself, or a data-fetching hook when no library is available). Components never import it.

### Rule 1: Derive state — don't sync it

If it can be calculated from existing state or props, calculate it during render.

```tsx
// BAD — two render cycles, stale intermediate state
const [filtered, setFiltered] = useState<Product[]>([]);
useEffect(() => {
  setFiltered(products.filter((p) => p.inStock));
}, [products]);

// GOOD — one render, no duplicate state
const filtered = products.filter((p) => p.inStock);
```

**Smell test.** You're writing `useEffect(() => setX(f(y)), [y])`, or a piece of state whose only job is to mirror another piece of state/props.

### Rule 2: Fetch with a data-fetching library

Effect-based fetching reinvents cancellation, caching, and staleness — and usually gets at least one of them wrong.

```tsx
// BAD — race condition, no cache, no retry
useEffect(() => {
  fetchProduct(productId).then(setProduct);
}, [productId]);

// GOOD — React Query / SWR / TanStack Query
const { data: product } = useQuery(['product', productId], () => fetchProduct(productId));
```

**React 19+.** Prefer the `use()` hook with `<Suspense>` to unwrap promises without state or effects:

```tsx
function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);
  return <h1>{user.name}</h1>;
}
```

**Smell test.** Your effect does `fetch()` then `setState()`, or you're writing retry/cancellation/cache code by hand.

### Rule 3: Event handlers, not effects

If a user action triggered it, do the work in the handler. Shared logic between handlers is a *function*, not an effect.

```tsx
// BAD — flag-relay through an effect
const [liked, setLiked] = useState(false);
useEffect(() => {
  if (liked) { postLike(); setLiked(false); }
}, [liked]);

// GOOD — direct
<button onClick={() => postLike()}>Like</button>
```

```tsx
// Shared logic — extract a function, not an effect
function buyProduct() {
  addToCart(product);
  showNotification(`Added ${product.name}`);
}
```

**Smell test.** State used as a flag so an effect can do the real action; "set flag → effect runs → reset flag" choreography.

### Rule 4: `useMountEffect` for one-time external sync

Only for true mount-time setup against an external system: DOM integration, third-party widgets, browser API subscriptions.

```tsx
// BAD — guard inside the effect
useEffect(() => {
  if (!isLoading) playVideo();
}, [isLoading]);

// GOOD — conditional mounting
function VideoPlayerWrapper({ isLoading }: Props) {
  if (isLoading) return <LoadingScreen />;
  return <VideoPlayer />;
}
function VideoPlayer() {
  useMountEffect(() => playVideo());
}
```

**Smell test.** The behaviour is naturally "set up on mount, tear down on unmount" and the external system is not React.

### Rule 5: Reset with `key`, not dependency choreography

If you need "start fresh when this ID changes," use React's remount semantics.

```tsx
// BAD — effect resets on ID change
useEffect(() => { loadVideo(videoId); }, [videoId]);

// GOOD — key forces a clean remount
<VideoPlayer key={videoId} videoId={videoId} />

function VideoPlayer({ videoId }: Props) {
  useMountEffect(() => loadVideo(videoId));
}
```

Same pattern for resetting forms, clearing selections, etc.

**Smell test.** The effect's only job is to reset local state when an ID/prop changes.

### Rule 6: Never patch a broken effect with a ref

If you're reaching for `useRef` to stop an effect from double-firing, looping, or reading stale state, the effect is the problem. Remove the effect — don't bandage it.

```tsx
// BAD — ref guard hides the real problem
const hasRun = useRef(false);
useEffect(() => {
  if (hasRun.current) return;
  hasRun.current = true;
  showWelcomeToast(userId);
}, [userId]);

// GOOD — useMountEffect for genuine one-time setup
useMountEffect(() => showWelcomeToast(userId));
```

```tsx
// BAD — ref to read the "latest callback," dodging the dependency array
const onMessageRef = useRef(onMessage);
onMessageRef.current = onMessage;
useEffect(() => {
  const conn = createConnection(roomId);
  conn.on('message', (msg) => onMessageRef.current(msg));
  return () => conn.disconnect();
}, [roomId]);

// GOOD — useEffectEvent (experimental) captures latest values automatically
const onMsg = useEffectEvent((msg: Message) => onMessage(msg));
useEffect(() => {
  const conn = createConnection(roomId);
  conn.on('message', onMsg);
  return () => conn.disconnect();
}, [roomId]);
```

The React docs put it sharply: *"The right question isn't 'how to run an Effect once', but 'how to fix my Effect so that it works after remounting'."*

**Smell test.** `hasRun.current`, `isMounted.current`, or any ref whose sole purpose is gating an effect. Or a ref that exists only to keep a callback out of the dependency array.

---

### Memoization — React Compiler First

For expensive derived values, **prefer the React Compiler** over `useMemo`. The compiler auto-memoizes every component and hook; adding `useMemo` on top is redundant and makes refactors noisier.

```tsx
// GOOD — in a React Compiler project, just derive it
const visibleTodos = getFilteredTodos(todos, filter);
```

`useMemo` is a fallback for projects *without* the compiler, or for the specific case where profiling shows the compiler missed an opportunity. Do not reach for `useMemo` reflexively — a compute on render is fine until proven otherwise.

Whatever you do, *never* use `useEffect` + `useState` to cache a derived value. That is always worse than both alternatives.

### Additional patterns worth knowing

- **Notify a parent.** Don't effect-echo a state change — update both in the same handler, or lift state up.
- **External stores** (online status, theme, etc.) → `useSyncExternalStore`, not a subscribe/unsubscribe effect.
- **DOM measurement** → a *callback ref*, not `useRef` + `useMountEffect`. The callback fires exactly when the node attaches.
- **App initialization** (auth token, localStorage hydration) → module-level code guarded by `typeof window !== 'undefined'`, not an effect.
- **Chained computations** → derive inline and batch state updates in the event handler. Chained effects multiply renders and hide ordering.

### Decision checklist

Before writing any effect, answer in order:

1. Can I compute it during render? → derive inline (or `useMemo` if no React Compiler).
2. Is it triggered by a user action? → event handler.
3. Am I fetching data? → data-fetching library, or `use()` + Suspense on React 19+.
4. Am I subscribing to an external store? → `useSyncExternalStore`.
5. Do I need to reset state when a prop changes? → `key` prop.
6. Is it genuine mount-time external system sync? → `useMountEffect`.
7. Am I using refs to control when an effect runs? → remove the refs; move logic to an event handler, derive it, or use `useEffectEvent`.
8. Do I need a DOM side effect when a node mounts? → callback ref.

If none of these apply and you still want `useEffect`, stop. Rewrite the surrounding component instead.

---

## Pillar 2 — Lint-Driven Development (LDD)

> **Slogan.** Agents write the code; linters write the law.

Code review and style guides do not survive contact with agents. Agents don't reliably remember last week's PR discussion, and "try to follow the existing patterns" is not a verifiable instruction. Lint rules are verifiable. They run on save, in pre-commit, in CI, and — most importantly — inside the agent's own tool loop. "Lint green" becomes the definition of "done."

### Seven categories of rules to codify

Pick any one to start; adopt all seven over time.

1. **Grep-ability** — named exports (not default), consistent error types, explicit DTOs. If you only adopt one category, adopt this.
2. **Glob-ability** — predictable file locations (`enums.ts`, `types.ts`, `constants.ts`, `errors.ts`, colocated `*.test.ts`) so both humans and agents can reach code by pattern, not memory.
3. **Architectural boundaries** — prevent cross-layer imports; enforce module boundaries (e.g. FSD, clean architecture layers).
4. **Security & privacy** — block hard-coded secrets, require input validation, ban dangerous functions/sinks.
5. **Testability & coverage** — one-to-one source↔test file mapping, no network calls in unit tests, enforce async patterns.
6. **Observability** — structured logging, required error metadata, consistent telemetry names.
7. **Documentation signals** — module-level docstrings, links to ADRs, required JSDoc on public exports.

### The lint development cycle

A repeatable way to turn human insight into machine-enforced policy:

1. **Observe drift.** Spot the anti-pattern in PRs or production incidents.
2. **Codify the rule.** Write an ESLint rule with severity, autofix, tests, and doc.
3. **Surface violations.** Run across the repo; count instances; identify hot files.
4. **Remediate at scale.** Send an agent to apply the autofix; batch into reviewable PRs; verify with tests.
5. **Prevent regressions.** Put the rule on the continuous path. Track compliance in CI.

### `AGENTS.md` — the *why*

Lint rules enforce behaviour; `AGENTS.md` explains it. Keep it short, keep it current, and keep it next to the code.

```md
# AGENTS.md

## Architecture
- FSD layers: shared → entities → features → widgets → pages → app.
- Cross-layer imports are blocked by lint rule `@acme/fsd-boundaries`.

## React
- Direct `useEffect` is banned. Use `useMountEffect`, event handlers, or data-fetching libraries.
- Enforced by `@acme/no-use-effect-in-components`.

## Testing
- Every `foo.ts` has a `foo.test.ts` in the same folder. Enforced by `@acme/require-test-file`.
```

Agents read `AGENTS.md` to understand intent; linters stop them when they drift.

### Reference: Factory's ESLint plugin

Factory ships [`@factory/eslint-plugin`](https://github.com/Factory-AI/eslint-plugin) (Apache-2.0) with rules you can adopt or mirror:

| Rule | Enforces |
|------|----------|
| `@factory/no-use-effect-in-hooks` | `useEffect` only in sanctioned hooks |
| `@factory/filename-match-export` | file name equals exported symbol |
| `@factory/enum-file-organization` | enums live in `enums.ts` |
| `@factory/types-file-organization` | types live in `types.ts` |
| `@factory/constants-file-organization` | constants live in `constants.ts` |
| `@factory/errors-file-organization` | error classes live in `errors.ts` |
| `@factory/test-file-location` | tests colocated with source |
| `@factory/require-test-files` | every `.ts` has a `.test.ts` |
| `@factory/structured-logging` | use the structured logger |
| `@factory/no-exported-string-union-types` | prefer enums over string unions |
| `@factory/no-exported-function-expressions` | prefer function declarations for exports |
| `@factory/require-route-middleware` | route files must go through middleware |
| `@factory/no-dynamic-styled-components` | no runtime-computed styled-components |

Adopt as-is, or fork the shape and substitute your framework's idioms.

---

## Pillar 3 — Agent Readiness

Teams roll out AI agents and see uneven results. They blame the model, swap the agent, or tune prompts. The variable that moves the needle is usually the *codebase*. A more agent-ready codebase improves every agent you try, not just the current one.

### Eight technical pillars (what to measure)

| # | Pillar | Representative checks |
|---|--------|-----------------------|
| 1 | Style & Validation | ESLint, TypeScript `strict`, Prettier, Biome |
| 2 | Build System | single-command build, cache-friendly, deterministic |
| 3 | Testing | one-to-one test files, fast unit suite, flake budget |
| 4 | Documentation | `AGENTS.md`, ADRs, module-level docstrings |
| 5 | Dev Environment | reproducible setup (devcontainer / `bun install`), single-command bootstrap |
| 6 | Code Quality | complexity budgets, dead-code detection, cyclomatic thresholds |
| 7 | Observability | structured logs, error metadata, trace IDs |
| 8 | Security & Governance | secret scanning, dependency CVE gates, input validation |

### Five maturity levels (what to aim for)

1. **Functional** — the code runs.
2. **Documented** — intent is discoverable (`README`, `AGENTS.md`, ADRs).
3. **Standardized** — rules are enforced automatically; this is the threshold for reliable agent work.
4. **Optimized** — feedback loops are fast (seconds, not minutes).
5. **Autonomous** — agents can open, review, and land PRs against foundational gaps without hand-holding.

Eighty-percent pass on a level's criteria unlocks the next level. Binary pass/fail; no partial credit. Keep the criteria boring — the point is that they're *checkable*.

### How to self-audit

Run this loop quarterly, or whenever an agent's output quality drops:

1. List every pillar and pick the 3–5 most important checks per pillar *for your team*.
2. Encode each check as a lint rule, a CI step, or a test. If it's not machine-checkable, it's aspirational — move it to `AGENTS.md` or drop it.
3. Score the repo. Where are the cliffs? Missing `AGENTS.md`? No test colocation? Default exports everywhere?
4. Dispatch an agent to remediate the cheapest high-impact gaps first (adding `AGENTS.md`, flipping named exports, colocating tests). Let the agent open PRs; humans review.
5. Re-score. Repeat.

Factory publishes a readiness report tool and an [open-source alternative exists too](https://github.com/kodustech/agent-readiness); the framework matters more than the tool.

---

## How the pillars compose

- **No-`useEffect`** gives you a cleaner tree — the kind of code that's easy to lint.
- **LDD** is how you *keep* the tree clean after the first refactor lands.
- **Agent Readiness** is the scoreboard — it tells you whether the first two are actually working across the whole repo, not just in the files you last edited.

Don't try to ship all three in a week. Pick the pillar where your codebase is weakest and invest for a quarter. The effect compounds: every rule you codify reduces review overhead, eliminates a class of regressions, and turns drift into an auto-fixed diff.

---

## Quick reference — before you edit React code

- Did I reach for `useEffect`? Stop. Walk the decision checklist above.
- Did I add a `useRef` to gate an effect? Remove both — rewrite around the root cause.
- Did I pull a custom rule into an existing file? Put it in the canonical file (`types.ts`, `enums.ts`, `errors.ts`, `constants.ts`) and add a lint rule so the next agent doesn't re-make the mistake.
- Did I introduce a cross-layer import? Add a boundary lint rule.
- Did I add new behaviour that isn't covered by tests? Colocate the test; add it to the `AGENTS.md` list.
- Did I leave `AGENTS.md` out of date? Update it in the same PR.

---

## Common gotchas

1. **`useMemo` is not the default.** In a React Compiler project, derive inline. Reach for `useMemo` only after profiling or in pre-compiler codebases.
2. **`useMountEffect` is for external systems, not internal state.** If you'd achieve the same result by deriving a value or handling an event, those are still better.
3. **`key` remounts the subtree.** That's the point. Make sure there's no expensive work that shouldn't re-run.
4. **Named exports break default-import tooling if you're not careful.** Configure your bundler and IDE before flipping the rule on a large repo.
5. **`AGENTS.md` that lies is worse than no `AGENTS.md`.** If a rule isn't actually enforced, either enforce it or drop the claim.
6. **Agent Readiness scores mean nothing without remediation.** The point of the score is to make the next quarter's work legible — not to decorate the README.

---

## Sources & attribution

This skill consolidates the "agent-native development" trilogy from Factory AI, primarily written by Alvin Sng, plus community commentary.

- Alvin Sng (Factory AI) — *Why we banned React's useEffect* — [thread](https://x.com/alvinsng/status/2033969062834045089), [skill gist](https://gist.github.com/alvinsng/5dd68c6ece355dbdbd65340ec2927b1d)
- Alvin Sng (Factory AI) — *Using Linters to Direct Agents* — [factory.ai/news/using-linters-to-direct-agents](https://factory.ai/news/using-linters-to-direct-agents)
- Factory AI — *Introducing Agent Readiness* — [factory.ai/news/agent-readiness](https://factory.ai/news/agent-readiness)
- Rachel Cantor — *Why Banning useEffect Is Really About Agents* — [rachel.fyi](https://rachel.fyi/posts/why-banning-useeffect-is-really-about-agents)
- Alejandro Bailo — [`no-use-effect` skill (reference implementation)](https://github.com/alejandrobailo/no-use-effect)
- Factory AI — [`@factory/eslint-plugin`](https://github.com/Factory-AI/eslint-plugin) (Apache-2.0)
- React team — [*You Might Not Need an Effect*](https://react.dev/learn/you-might-not-need-an-effect), [*Separating Events from Effects*](https://react.dev/learn/separating-events-from-effects)
- Kodus — [open-source Agent Readiness tool](https://github.com/kodustech/agent-readiness)

Original ideas and examples belong to their respective authors. This skill restates, re-organizes, and adapts them into a single place so an agent can apply them consistently.
