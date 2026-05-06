# Frontend Developer Interview – Mid to Senior/Architect

## Table of contents

- [1. Session overview (2h)](#1-session-overview-2h)
- [2. Mid-level theory questions](#2-mid-level-theory-questions)
  - [2.1 Frontend and web platform](#21-frontend-and-web-platform)
  - [2.2 JavaScript and async](#22-javascript-and-async)
  - [2.3 TypeScript](#23-typescript)
  - [2.4 Angular basics](#24-angular-basics)
  - [2.5 AI and LLM basics in frontend](#25-ai-and-llm-basics-in-frontend)
- [3. Mid-level practical tasks](#3-mid-level-practical-tasks)
  - [3.1 Code review – Angular component](#31-code-review--angular-component)
  - [3.2 Async reasoning task](#32-async-reasoning-task)
  - [3.3 Function returning a function – rate limiter](#33-function-returning-a-function--rate-limiter)
  - [3.4 Simple TS warm-up – mapping API JSON to UI types](#34-simple-ts-warm-up--mapping-api-json-to-ui-types)
  - [3.5 RxJS warm-up – typeahead](#35-rxjs-warm-up--typeahead)
- [4. Senior and Architect advanced theory](#4-senior-and-architect-advanced-theory)
  - [4.1 Frontend architecture and performance](#41-frontend-architecture-and-performance)
  - [4.2 Angular advanced – zoneless and signals](#42-angular-advanced--zoneless-and-signals)
  - [4.3 Microfrontends and module federation](#43-microfrontends-and-module-federation)
  - [4.4 TypeScript and API design](#44-typescript-and-api-design)
  - [4.5 State management and cross-cutting concerns](#45-state-management-and-cross-cutting-concerns)
  - [4.6 RxJS and async – advanced](#46-rxjs-and-async--advanced)
  - [4.7 AI and LLM – architecture and security](#47-ai-and-llm--architecture-and-security)
  - [4.8 System-level redesign scenario](#48-system-level-redesign-scenario)

---

## 1. Session overview (2h)

- 0–10 min – Intro, candidate background, recent project deep dive.
- 10–40 min – Theory (frontend/web, JS/TS, Angular, AI basics).
- 40–65 min – Theory advanced (RxJS, architecture, senior/architect topics).
- 65–105 min – Practical coding and code review.
- 105–120 min – AI integration, system-level design, Q&A.

Use the **mid-level** set as baseline and jump to **senior/architect** questions when the candidate is clearly strong.

---

## 2. Mid-level theory questions

### 2.1 Frontend and web platform

**Q1. Explain the critical rendering path in the browser. What steps happen from HTML string to pixels on screen?**

Expected points:
- Browser parses HTML into DOM, parses CSS into CSSOM, combines to a render tree.
- It runs layout to compute positions and sizes, then paint/composite to draw pixels.
- Notes on what can block rendering: CSS, sync JS that touches DOM/CSSOM.

**Q2. Which resources are render-blocking, and how would you reduce time to first paint?**

Expected points:
- CSS is render-blocking until CSSOM is ready; sync JS can block HTML parsing.
- Techniques: inline critical CSS, defer/async non-critical scripts, split CSS so above-the-fold styles load first, reduce unused CSS.

**Q3. Semantic HTML vs ARIA: when do you use which?**

Expected points:
- Prefer native semantic elements (`<button>`, `<nav>`, `<h1>`) for built-in accessibility.
- Use ARIA only where native HTML cannot express the widget (complex custom controls).
- Example of good ARIA use: custom combobox with `role="combobox"`, `aria-expanded`, etc.
- Example of overuse: `role="button"` on a `<div>` instead of using `<button>`.

**Q4. Accessibility in a custom modal dialog**

Expected points:
- Proper roles (`role="dialog"`/`alertdialog`), `aria-labelledby` for title.
- Focus trapping and restoring focus on close.
- Background content not focusable; Esc closes; keyboard navigation works.

---

### 2.2 JavaScript and async

**Q5. Walk through the event loop: call stack, microtasks, macrotasks.**

Expected points:
- Synchronous code runs on the call stack first.
- After each turn, microtasks (Promises, `queueMicrotask`, MutationObserver) run before macrotasks.
- Timers, I/O callbacks, UI events are macrotasks.

**Q6. What is the log order and why?**

```js
console.log('A');

setTimeout(() => console.log('B'), 0);

Promise.resolve()
  .then(() => console.log('C'))
  .then(() => console.log('D'));

console.log('E');
```

Expected answer: `A, E, C, D, B`.
- `A` and `E` are synchronous.
- Promise callbacks go to microtasks: `C`, then `D`.
- `setTimeout` callback is a macrotask and executes after microtasks.

**Q7. Difference between `Promise.all` and `Promise.allSettled`. When use which?**

Expected points:
- `Promise.all` short-circuits on first rejection, useful when you need all results or fail.
- `Promise.allSettled` waits for all to settle, useful when you want partial results and per-request status.

---

### 2.3 TypeScript

**Q8. What problems does TypeScript solve in a large frontend codebase, beyond "types"?**

Expected points:
- Catches many bugs at compile time (wrong props, wrong argument types, missing union cases).
- Enables better tooling (autocomplete, refactoring, safer API evolution).
- Makes large refactors feasible and documents contracts between modules.

**Q9. Explain `keyof` and indexed access types (`T[K]`) with an example.**

Expected points:
- `keyof T` is a union of property keys of `T`.
- `T[K]` is the type of property `K` on `T`.
- Example:

```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

**Q10. Utility types like `Partial<T>` and `Pick<T, K>` – what are they for?**

Expected points:
- `Partial<T>`: make all properties optional (e.g. patch/update objects).
- `Pick<T, K>`: construct a type with only a subset of properties (DTOs, child props, etc.).

---

### 2.4 Angular basics

**Q11. How does Angular’s change detection work? Default vs `OnPush`.**

Expected points:
- Angular walks the component tree, comparing bindings and updating DOM where values changed.
- Default: many async events trigger checks for most of the tree.
- `OnPush`: component checked only when input reference changes, an event originates from it, or detection is triggered manually; encourages immutable patterns and can improve performance.

**Q12. Explain Angular’s dependency injection (DI) in terms of providers and scopes.**

Expected points:
- DI resolves tokens to instances based on provider configuration.
- Providers can be root-scoped or limited to modules/components (scoped instances).
- Tokens can be classes or `InjectionToken`s for non-class deps.

**Q13. Why use `ChangeDetectionStrategy.OnPush` on a list component? What pitfalls?**

Expected points:
- Use `OnPush` to avoid re-checking large lists on unrelated events.
- Requires immutable updates or manual marks; mutating arrays/objects in place can prevent updates.
- Use `trackBy` in `*ngFor` to avoid unnecessary DOM re-creation.

---

### 2.5 AI and LLM basics in frontend

**Q14. Describe two ways to integrate an LLM into a frontend app and trade-offs.**

Expected points:
- Server-side API: frontend → backend → LLM API; pros: security, strong models; cons: latency, backend cost.
- Client-side inference: small/quantized models in browser (WASM/WebGPU); pros: lower latency, privacy; cons: weaker models, heavy client requirements.

**Q15. Key UX considerations for a chat-with-AI feature.**

Expected points:
- Streaming output, loading indicators, ability to cancel/redo.
- Clear error messages, preservation of history, good handling of slow responses.

**Q16. Avoiding exposure of LLM API keys.**

Expected points:
- Never ship secret keys to the browser.
- Always route calls through a backend with proper auth, rate limiting, and scoped tokens.

---

## 3. Mid-level practical tasks

### 3.1 Code review – Angular component

**Prompt to candidate**

> "Review this component. Find bugs, bad practices, missing validation, and potential issues for performance or maintainability."

```ts
// user-profile.component.ts
import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-user-profile',
  template: `
    <div *ngIf="user">
      <h2>{{ user.name }}</h2>
      <p>Email: {{ user.email }}</p>
      <button (click)="updateEmail()">Update email</button>
    </div>
  `
})
export class UserProfileComponent implements OnInit {
  user: any;
  loading = false;

  constructor(private http: HttpClient) {}

  ngOnInit() {
    this.http.get('/api/user').subscribe((user: any) => {
      this.user = user;
    });
  }

  updateEmail() {
    const email = prompt('New email:');
    if (!email) { return; }

    this.loading = true;

    this.http.post('/api/user/update-email', { email }).subscribe({
      next: () => {
        this.loading = false;
        this.user.email = email;
        alert('Updated!');
      },
      error: (err) => {
        this.loading = false;
        alert('Error: ' + err.message);
      }
    });
  }
}
```

**What a good mid-level candidate should notice**

- `user: any` – lack of type safety. Should define `User` interface and use `User | null`.
- UX/accessibility issues: `prompt`/`alert` instead of a proper form; no loading indicator/disabled state in template.
- Error handling: leaking raw error messages, poor user feedback.
- No basic client-side validation of email format.
- If using `OnPush`, direct mutation `this.user.email = email` would require a new object or manual mark for check.

---

### 3.2 Async reasoning task

**Prompt to candidate**

> "Explain what logs in what order, and why."

```js
console.log('1');

setTimeout(() => {
  console.log('2');
  Promise.resolve().then(() => console.log('3'));
}, 0);

Promise.resolve()
  .then(() => {
    console.log('4');
  })
  .then(() => {
    console.log('5');
    setTimeout(() => console.log('6'), 0);
  });

console.log('7');
```

**Expected order**

- Sync: `1`, `7`.
- First microtask: `4`.
- Second microtask: `5` and schedule timer for `6`.
- Next macrotask: `2`, then its microtask `3`.
- Next macrotask: `6`.

Final order: `1, 7, 4, 5, 2, 3, 6`.

---

### 3.3 Function returning a function – rate limiter

**Task**

> "Write a TypeScript function `createRateLimiter` that returns a function. The returned function takes a callback and runs it at most once every `intervalMs`, queueing extra calls in order."

**Example solution**

```ts
type Task = () => void;

export function createRateLimiter(intervalMs: number) {
  let queue: Task[] = [];
  let isRunning = false;

  function runNext() {
    if (queue.length === 0) {
      isRunning = false;
      return;
    }

    isRunning = true;
    const task = queue.shift()!;
    task();
    setTimeout(runNext, intervalMs);
  }

  return (task: Task) => {
    queue.push(task);
    if (!isRunning) {
      runNext();
    }
  };
}
```

Checks: closure understanding, queue management, timer usage, tidy design.

---

### 3.4 Simple TS warm-up – mapping API JSON to UI types

**Users API JSON**

```json
{
  "users": [
    {
      "id": 123,
      "full_name": "Alice Doe",
      "email": "alice@example.com",
      "status": "active",
      "roles": ["admin", "editor"],
      "profile": {
        "city": "Lodz",
        "country": "PL",
        "avatar_url": "https://cdn.example.com/avatars/123.png"
      }
    },
    {
      "id": 456,
      "full_name": "Bob Smith",
      "email": "bob@example.com",
      "status": "invited",
      "roles": [],
      "profile": null
    }
  ],
  "meta": {
    "page": 1,
    "pageSize": 50,
    "total": 2
  }
}
```

**Step A – API types**

```ts
export interface UserProfileDto {
  city: string;
  country: string;
  avatar_url: string;
}

export type UserStatusDto = 'active' | 'invited' | 'disabled';

export interface UserDto {
  id: number;
  full_name: string;
  email: string;
  status: UserStatusDto;
  roles: string[];
  profile: UserProfileDto | null;
}

export interface UsersMetaDto {
  page: number;
  pageSize: number;
  total: number;
}

export interface UsersResponseDto {
  users: UserDto[];
  meta: UsersMetaDto;
}
```

**Step B – UI type and mapper**

```ts
export interface UserOption {
  value: number;
  label: string;
  subtitle?: string;
  isDisabled: boolean;
}

function mapUsersToOptions(response: UsersResponseDto): UserOption[] {
  return response.users.map((user) => {
    const subtitle = user.profile
      ? `${user.profile.city}, ${user.profile.country}`
      : undefined;

    const isDisabled = user.status !== 'active';

    return {
      value: user.id,
      label: `${user.full_name} (${user.email})`,
      subtitle,
      isDisabled
    };
  });
}
```

Checks: DTO vs UI model separation, nullable handling, simple business rules.

---

### 3.5 RxJS warm-up – typeahead

**Problem**

> "We want a typeahead search input. As user types, call `/api/users?query=...`, show suggestions, avoid spamming backend, avoid stale results. Design the RxJS stream(s)."

**Baseline solution (Angular + FormControl)**

```ts
searchControl = new FormControl('', { nonNullable: true });

suggestions$ = this.searchControl.valueChanges.pipe(
  debounceTime(300),
  map(value => value.trim()),
  distinctUntilChanged(),
  filter(query => query.length >= 2),
  switchMap(query => this.userService.searchUsers(query))
);
```

Discussion points:
- `debounceTime` + `distinctUntilChanged` + min length for performance.
- `switchMap` to cancel previous HTTP calls and avoid race conditions.

**Extended: loading/error state**

```ts
export interface TypeaheadState<T> {
  query: string;
  loading: boolean;
  results: T[];
  error: string | null;
}

state$ = this.searchControl.valueChanges.pipe(
  debounceTime(300),
  map(value => value.trim()),
  distinctUntilChanged(),
  filter(query => query.length >= 2),
  switchMap(query =>
    this.userService.searchUsers(query).pipe(
      map(results => ({ query, loading: false, results, error: null })),
      startWith({ query, loading: true, results: [] as User[], error: null }),
      catchError(() => of({ query, loading: false, results: [] as User[], error: 'Search failed' }))
    )
  )
);
```

Testing discussion:
- `fakeAsync` + `tick` in Angular tests to simulate debounce.
- Marble tests with `TestScheduler` for pure RxJS logic.

---

## 4. Senior and Architect advanced theory

### 4.1 Frontend architecture and performance

**Q1. Critical rendering path in a complex SPA shell**

> "Angular SPA shell hosts large feature modules and FCP is slow on mobiles. How do you systematically analyse and optimise the critical rendering path?"

Look for:
- Clear explanation of render path and what blocks it.
- Concrete use of tools (Lighthouse, Web Vitals, DevTools) to measure.
- Strategies: route-level code splitting, lazy loading, critical CSS, deferring non-critical JS, bundle analysis.

**Q2. Local vs global change detection in a dashboard**

> "Dashboard with 50+ widgets, some real-time. How do you architect change detection?"

Look for:
- Use of `OnPush` and immutable data or signals.
- Possibly local CD / sub-trees where supported.
- Offloading heavy computations from templates into memoised selectors or computed signals.

---

### 4.2 Angular advanced – zoneless and signals

**Q3. Migrating to zoneless Angular with signals**

> "Existing app uses Zone.js, OnPush, and RxJS. How do you approach migration to zoneless + signals?"

Look for:
- Conceptual understanding of Zone.js vs zoneless.
- Incremental migration: start with a feature, audit places relying on implicit zone triggers.
- Pitfalls: mixing patterns, hidden side-effects, need for explicit triggers.

---

### 4.3 Microfrontends and module federation

**Q4. Choosing a microfrontend strategy**

> "Compare module federation, server-side composition, and iframes. When would you pick each?"

Look for:
- Module federation pros/cons (runtime integration vs complexity/versioning).
- Server-side composition pros/cons (SEO, caching vs less granular, infra cost).
- Iframes pros/cons (isolation vs poor UX and integration).
- Decision in terms of team structure, deployment independence, SEO, performance.

**Q5. Versioning and shared deps in module federation**

> "How do you manage shared dependencies across host and remotes?"

Look for:
- Use of `shared` config, singleton frameworks, strict versioning.
- Coordinated upgrades, shared design system, monitoring for mismatches.

---

### 4.4 TypeScript and API design

**Q6. Designing a type-safe API client layer**

> "Backends evolve quickly. How do you design a client layer that is type-safe but resilient to backend changes and doesn’t leak DTOs?"

Look for:
- Separate DTOs from domain/UI models.
- Mapper layer (adapters) to translate DTOs → domain.
- Optional runtime validation (zod/io-ts) at boundaries.

**Q7. Type-level API for complex configuration (table component)**

> "Reusable table with configurable columns, filters, row actions. How do you design its TS API?"

Look for:
- Generics like `TRow` and `keyof TRow` for columns.
- Mapped/conditional types for filters and actions.

---

### 4.5 State management and cross-cutting concerns

**Q8. Choosing state management: NgRx vs services vs signals**

> "Large Angular app, multiple teams. How do you choose between NgRx, service-based state with RxJS, and signals?"

Look for:
- Clear pros/cons and criteria: team size, debugging needs, domain complexity.
- Hybrid approaches (NgRx for core domain, signals/RxJS for local UI state).

**Q9. Cross-cutting concerns in microfrontend architecture**

> "Nx-based microfrontends. How do you handle auth, logging, feature flags?"

Look for:
- Shell responsible for auth; shared libraries for logging/feature flags.
- Clear contracts between host and remotes; avoid tight coupling.

---

### 4.6 RxJS and async – advanced

**Q10. Real-time data and backpressure**

> "Real-time trading dashboard with WebSocket prices, HTTP fallbacks. How do you design RxJS layer for reconnection, backpressure, UI throttling?"

Look for:
- Clear layering: raw WebSocket stream, reconnection logic, UI throttling with `auditTime`/`sampleTime`.
- Error channels and sane retry policies.

---

### 4.7 AI and LLM – architecture and security

**Q11. Prompt injection in summarise-webpage feature**

> "Frontend sends URL, backend fetches HTML, LLM summarises it. How can this be attacked via prompt injection, and how do you defend?"

Look for:
- Understanding of prompt injection via page content.
- Guardrails: treat content as untrusted data, restrict tools, input/output filters, monitored and rate-limited system.

**Q12. In-app AI helper for code suggestions**

> "AI suggests scripts in a web UI. Key UX, security, governance considerations?"

Look for:
- UX: show diffs, let user approve edits, explain limitations.
- Security: sandboxing, capability-based permissions, data policies.
- Governance: logging/audit, rollbacks, monitoring.

---

### 4.8 System-level redesign scenario

**Q13. Incremental redesign of a legacy monolith frontend**

> "Single large Angular app, global state service, tight coupling to backend, slow deploys. How do you move to a modular, scalable architecture over 12–18 months?"

Look for:
- Identifying bounded contexts and splitting into feature libraries.
- Introducing DTO and mapping layers.
- Gradual adoption of microfrontends or module federation only where needed.
- Clear roadmap with risk mitigation and success metrics.
