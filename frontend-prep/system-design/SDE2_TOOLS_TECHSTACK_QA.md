# SDE 2 Frontend Interview Question Bank: Tools and Tech Stack

This file is focused on tools and stack topics from your resume and this repository.
It goes from basic to advanced and includes real repo examples.

---

## How To Use This File in Interviews

1. Start with the short answer (30-45 sec).
2. Add one repo-backed example.
3. Add one trade-off or alternative.
4. Close with impact.

Recommended structure:
- Context
- Decision
- Example
- Trade-off
- Result

---

## Section A: JavaScript and TypeScript

### Q1. Why TypeScript for frontend at SDE 2 level?
**Answer:**
TypeScript reduces production bugs by catching shape mismatches and invalid assumptions during development. At SDE 2 level, it improves team velocity because contracts become explicit across components, actions, and data layers.

**Repo example:**
- Strong interfaces in apps/uniply/src/types/application.ts
- Shared typed exports in libs/ccl/src/index.ts

---

### Q2. How do you keep TypeScript useful in a large monorepo?
**Answer:**
I centralize path aliases and keep types close to domain modules. I avoid over-generic types unless needed, and enforce type-safe boundaries across libraries.

**Repo example:**
- Workspace alias usage via tsconfig.base.json
- Domain types in apps/uniply/src/types and libs/ccl/src/types

---

### Q3. What are common TypeScript mistakes in React apps?
**Answer:**
- Overuse of any
- Loose API response typing
- Untyped context values
- Missing return types in shared utilities

**Repo example:**
- Context typing patterns in apps/uniply/src/contexts/SocketProvider.tsx
- Typed action/status contracts in shared utilities and actions

---

### Q4. How do you type dynamic form payloads safely?
**Answer:**
Use a base dynamic map for runtime field values and a schema validator for business correctness. TypeScript gives compile-time safety, while schema parsing gives runtime safety.

**Repo example:**
- Zod usage in apps/uniply/src/zschema/auth.ts
- Config-driven form architecture in libs/ccl/src/lib/FormBuilderV2

---

### Q5. TypeScript vs plain JavaScript for startup speed?
**Answer:**
JS can be faster initially, but TS scales better for medium and large teams. For a product with evolving modules, TS prevents expensive regressions and improves onboarding.

---

## Section B: React Fundamentals to Advanced

### Q6. What React patterns are most important for SDE 2?
**Answer:**
- Component composition
- Context for scoped shared state
- Custom hooks for reusable logic
- Memoization only where needed
- Separation of rendering and data-fetch concerns

**Repo example:**
- Custom hooks in apps/uniply/src/hooks
- Provider-driven architecture in apps/uniply/src/contexts

---

### Q7. How do you avoid unnecessary re-renders?
**Answer:**
Use memoized components, keep state local when possible, avoid passing unstable inline props deep down, and use granular updates for large forms.

**Repo example:**
- Dynamic form structure in libs/ccl/src/lib/FormBuilderV2
- Data-heavy UI components in libs/ccl/src/lib/DataTable

---

### Q8. When do you use Context vs local state?
**Answer:**
Use local state when ownership is local and simple. Use Context when state is shared across tree branches and used by multiple feature components.

**Repo example:**
- Global-like app concerns in apps/uniply/src/contexts/AuthProvider.tsx and apps/uniply/src/contexts/SnackBarProvider.tsx

---

### Q9. What are anti-patterns in React Context?
**Answer:**
- One giant context for everything
- Frequent updates in top-level context causing tree re-renders
- No provider boundary by feature

**Better approach:**
Split by domain and compose providers in layout.

---

### Q10. How do you design reusable component libraries?
**Answer:**
Build primitive components with stable props, clear exports, and story/test coverage. Keep them style-system aware but feature-agnostic.

**Repo example:**
- Reusable components in libs/ccl/src/lib
- Library surface in libs/ccl/src/index.ts

---

## Section C: Next.js, SSR, and App Router

### Q11. Why Next.js for this product type?
**Answer:**
It offers built-in routing, middleware, server actions, and strong hybrid rendering options. It reduces custom infra work and speeds secure product delivery.

**Repo example:**
- App Router tree in apps/uniply/src/app
- Middleware auth routing in apps/uniply/src/middleware.ts

---

### Q12. What is your SSR vs CSR decision framework?
**Answer:**
- SSR/Server actions for secure and initial critical data
- CSR for interactive dashboards and live workflows
- Stream where latency is variable

**Repo example:**
- API route proxy streaming in apps/uniply/src/app/api/course-search/route.ts

---

### Q13. How do you secure token handling in Next.js?
**Answer:**
Prefer server-side token forwarding through controlled APIs and cookies instead of exposing secrets to browser code.

**Repo example:**
- Token extraction and forwarding in apps/uniply/src/app/api/course-search/route.ts

---

### Q14. How do you handle large request payloads in Next.js?
**Answer:**
Set explicit limits for server actions and validate payload size. Keep APIs defensive and predictable.

**Repo example:**
- serverActions body size in apps/uniply/next.config.js

---

### Q15. When would you not use Next.js?
**Answer:**
For pure SPA tools with minimal SEO/SSR/server concerns, React + Vite can be simpler and faster to iterate.

---

## Section D: SWR, Data Fetching, and Caching

### Q16. Why SWR in this codebase?
**Answer:**
SWR gives a simple stale-while-revalidate model with low API surface and good ergonomics for dashboard-like pages.

**Repo example:**
- Generic SWR wrapper in apps/uniply/src/hooks/useGetRemoteData.tsx

---

### Q17. How do you use immutable fetching?
**Answer:**
Use immutable mode when data rarely changes during a session to avoid unnecessary network traffic.

**Repo example:**
- useSWRImmutable usage in:
  - apps/uniply/src/components/smartboard/component/AdvancedFilterDrawer/hooks/useGetAdvancedFilterData.tsx
  - apps/uniply/src/components/dashboard/Student/Application/hooks/useGetAdvancedDataApplicationDrawer.tsx

---

### Q18. How do you design reusable fetch hooks?
**Answer:**
Keep hook API consistent: loading, success, error, retry. Accept transform functions to decouple backend shape from UI shape.

**Repo example:**
- useGetRemoteDataSWR and useGetRemoteData in apps/uniply/src/hooks/useGetRemoteData.tsx

---

### Q19. SWR vs React Query: what is your decision logic?
**Answer:**
React Query is richer for heavy mutation workflows and devtools-heavy debugging. SWR is lightweight and enough when revalidate/read patterns dominate.

---

### Q20. What is a common SWR pitfall?
**Answer:**
Using unstable keys and triggering accidental refetch loops. Always stabilize keys and payload serialization.

---

## Section E: HTTP, Axios, and API Layer

### Q21. Why use Axios over fetch directly?
**Answer:**
Axios simplifies interceptors, defaults, and cross-cutting concerns like auth headers and global error handling.

**Repo example:**
- Shared HTTP client in libs/uiutils/src/lib/http/index.ts

---

### Q22. How do you handle request tracing?
**Answer:**
Add request-id headers and source metadata to improve observability and backend correlation.

**Repo example:**
- x-request-id and x-request-source in libs/uiutils/src/lib/http/index.ts

---

### Q23. How do you handle token refresh/invalidation?
**Answer:**
Centralize in interceptor. On invalid token responses, clear token and redirect flow safely.

**Repo example:**
- response interceptor behavior in libs/uiutils/src/lib/http/index.ts

---

### Q24. What API design pattern do you prefer on frontend?
**Answer:**
Use a typed client wrapper and keep components unaware of transport details. Components consume domain-focused functions, not raw HTTP calls.

---

### Q25. REST vs GraphQL for this product?
**Answer:**
REST is easier for current team flow and backend constraints. GraphQL helps when query flexibility and overfetch control become critical at scale.

---

## Section F: Realtime and Streaming (Socket.IO and SSE)

### Q26. When do you choose Socket.IO?
**Answer:**
Choose Socket.IO for bidirectional real-time events, reconnect logic, and room/session patterns.

**Repo example:**
- socket lifecycle and session handling in apps/uniply/src/contexts/SocketProvider.tsx

---

### Q27. When do you choose SSE?
**Answer:**
For one-way server-to-client progressive output streams (like AI responses), SSE is simpler than full WebSocket stacks.

**Repo example:**
- streaming proxy route in apps/uniply/src/app/api/course-search/route.ts

---

### Q28. Socket.IO vs SSE in one line?
**Answer:**
Socket.IO for two-way realtime collaboration; SSE for simpler one-way progressive streaming.

---

### Q29. Common realtime bottleneck?
**Answer:**
Over-broadcasting events to all clients. Use scoped channels/rooms and minimal payloads.

---

### Q30. How do you prevent stale session issues?
**Answer:**
Keep session identifiers explicit, persist only what is needed, and refresh auth context on reconnect.

---

## Section G: Build Tools - Vite, Webpack, Babel, SWC, Turbopack

### Q31. Where is Vite used in this repo?
**Answer:**
Vite is primarily used in Storybook tooling here, not as the main app bundler.

**Repo example:**
- Storybook framework is @storybook/react-vite in libs/ccl/.storybook/main.ts
- Vite plugins like vite-tsconfig-paths in same file

---

### Q32. Is Webpack used in this repo?
**Answer:**
Webpack is present in dependencies and relevant via ecosystem compatibility, but the app build path is driven by Nx + Next executors and Storybook Vite setup.

**Repo example:**
- dependency presence in package.json
- Next build executor in apps/uniply/project.json

---

### Q33. Babel vs SWC: what is practical in modern Next.js stacks?
**Answer:**
SWC is usually primary for Next.js speed, while Babel remains useful for specific plugin ecosystems and test/build compatibility.

**Repo example:**
- Babel dependencies present in package.json
- SWC dependencies present in package.json
- Nx generator preference shows babel: true in nx.json

---

### Q34. What is Turbopack and when to consider it?
**Answer:**
Turbopack is a high-performance incremental bundler path in Next ecosystem, useful for faster large-scale dev cycles. Adopt based on plugin compatibility and migration risk.

---

### Q35. Vite vs Webpack interview answer (SDE 2)?
**Answer:**
Vite gives very fast dev startup and HMR via native ES modules. Webpack is more mature for deeply customized plugin pipelines. Selection depends on ecosystem constraints and customization depth.

---

### Q36. Why not migrate everything to Vite immediately?
**Answer:**
Because product stability and framework-level integrations matter more than tool trend adoption. Migration should be justified by measurable developer productivity gains.

---

### Q37. How do you analyze frontend bundle health?
**Answer:**
Use visualizers and track regressions over time in CI or release checks.

**Repo example:**
- rollup-plugin-visualizer integration in libs/ccl/.storybook/main.ts

---

## Section H: Nx Monorepo

### Q38. Why Nx for this workspace?
**Answer:**
Nx gives project graph awareness, affected commands, cache-first execution, and better scale for multiple apps/libs.

**Repo example:**
- target defaults and cache config in nx.json
- CI affected command in .github/workflows/ci.yml

---

### Q39. What is the practical value of affected commands?
**Answer:**
Only changed projects and dependents are built/tested/linted, reducing CI time and cost.

**Repo example:**
- yarn nx affected -t lint test build in .github/workflows/ci.yml

---

### Q40. How do you enforce module boundaries?
**Answer:**
Use Nx ESLint rules to prevent invalid cross-library imports.

**Repo example:**
- @nx/enforce-module-boundaries in .eslintrc.js

---

### Q41. How does Nx caching help developers?
**Answer:**
It reuses previous task results for unchanged inputs, reducing repeat work locally and in CI.

**Repo example:**
- cache true across targetDefaults in nx.json

---

### Q42. What are Nx trade-offs?
**Answer:**
Higher initial setup complexity and stricter project discipline requirements, but better long-term scaling for multi-team codebases.

---

### Q43. Nx vs multiple repositories?
**Answer:**
Monorepo improves code sharing and consistent standards; multi-repo can reduce coordination overhead when teams are fully independent.

---

## Section I: Testing Stack - Jest, Playwright, Storybook

### Q44. Why Jest for unit tests?
**Answer:**
It is mature, stable, and integrated well with React Testing Library and Nx plugin ecosystem.

**Repo example:**
- root jest config in jest.config.ts and jest.preset.js
- library configs in libs/*/jest.config.ts

---

### Q45. How do you configure E2E in Nx?
**Answer:**
Use Nx Playwright preset and run app via Nx serve command in test web server config.

**Repo example:**
- apps/uniply-e2e/playwright.config.ts

---

### Q46. Why Storybook in shared component libraries?
**Answer:**
It decouples component development from app runtime and improves UI regression checks and review quality.

**Repo example:**
- stories under libs/ccl/src/lib/**/*.stories.tsx
- Storybook config in libs/ccl/.storybook/main.ts

---

### Q47. How do you choose unit vs integration vs e2e?
**Answer:**
- Unit for logic and isolated component behavior
- Integration for module interactions
- E2E for business-critical flows

---

### Q48. Jest vs Vitest at SDE 2 level?
**Answer:**
Vitest can be faster and modern for Vite ecosystems; Jest remains deeply integrated and battle-tested in many Nx workspaces.

**Repo example:**
- both jest and vitest dependencies present in package.json

---

### Q49. Common E2E instability causes?
**Answer:**
- Timing assumptions
- Overly broad selectors
- Uncontrolled test data state

**Fix:** deterministic fixtures, robust selectors, retry-aware waits.

---

## Section J: Linting, Formatting, and Code Quality

### Q50. Why both ESLint and Prettier?
**Answer:**
ESLint enforces correctness and quality rules, Prettier enforces consistent formatting. Keeping responsibilities separate avoids tool conflict.

**Repo example:**
- ESLint root config in .eslintrc.js
- Prettier style in .prettierrc
- editor integration in .vscode/settings.json

---

### Q51. What lint rules matter most for reliability?
**Answer:**
No-shadow, no-unused-vars, module boundary rules, and strict equality checks prevent common maintainability and runtime bugs.

**Repo example:**
- rule set in .eslintrc.js

---

### Q52. How do you keep import boundaries clean in monorepo?
**Answer:**
Use Nx boundary rules and path conventions, and review library public APIs.

---

### Q53. How does formatting on save help teams?
**Answer:**
It removes style debates and reduces noisy diffs, making PR reviews focus on logic.

---

### Q54. Prettier vs ESLint formatting rules conflict: how to handle?
**Answer:**
Use eslint-config-prettier to disable conflicting style rules and let Prettier be the formatter authority.

---

## Section K: CSS/SCSS and UI Engineering

### Q55. Why SCSS modules in this stack?
**Answer:**
SCSS modules provide scoped styles, predictable naming, and support for design tokens/mixins without global collisions.

**Repo example:**
- style files in apps/uniply/styles
- SCSS use in app and component modules

---

### Q56. SCSS modules vs Tailwind?
**Answer:**
SCSS modules fit teams with existing style architecture and deep custom design systems; Tailwind can accelerate utility-driven UI iteration.

---

### Q57. What is a CSS performance trap in large apps?
**Answer:**
Overly broad global selectors and expensive layout-triggering styles on dynamic screens.

---

## Section L: DevOps Tooling - Docker, CI, Git

### Q58. How do you explain CI in this repo?
**Answer:**
CI checks out code, installs dependencies, computes affected scope, runs lint/test/build, then applies Nx CI recommendations.

**Repo example:**
- pipeline steps in .github/workflows/ci.yml

---

### Q59. Why Docker in frontend workflows?
**Answer:**
Docker standardizes environments across machines and CI, reducing setup inconsistencies and "works on my machine" issues.

**Repo example:**
- Dockerfile.dev and Dockerfile.prod
- docker-compose.dev.yml with nx serve

---

### Q60. Git practices you enforce as SDE 2?
**Answer:**
Small focused commits, meaningful commit messages, clean PR boundaries, and pre-merge quality gates.

---

## Section M: Architecture and Decision-Making Questions

### Q61. How do you select tech stack for a new frontend product?
**Answer:**
Evaluate by team skill, product constraints, expected scale, debugging experience, hiring market, and migration cost.

---

### Q62. How do you handle stack disagreement in team?
**Answer:**
Use decision records with constraints, alternatives, trade-offs, and measurable success criteria. Run small PoCs for high-risk decisions.

---

### Q63. What does “SDE 2 ownership” look like in tooling decisions?
**Answer:**
Not just choosing tools, but creating conventions, rollout plans, migration safety, and observability for long-term reliability.

---

### Q64. How do you measure if a tooling change was successful?
**Answer:**
Track build time, test time, hot reload speed, regression rate, CI pass stability, and developer cycle time.

---

### Q65. When should you avoid introducing a new framework?
**Answer:**
When the current stack meets product needs and migration risk outweighs clear productivity or reliability gains.

---

## Section N: Advanced Comparison Questions (Rapid Fire)

### Q66. Vite vs Turbopack?
**Answer:**
Vite is mature and fast for SPA/dev tooling ecosystems; Turbopack is compelling in Next-centric workflows with strong incremental behavior.

---

### Q67. Babel vs SWC?
**Answer:**
Babel has broad plugin maturity; SWC offers strong speed gains. Pick by compatibility requirements and performance targets.

---

### Q68. Jest vs Vitest?
**Answer:**
Jest is stable and deeply adopted; Vitest is faster in Vite-native setups. Hybrid repos may use both during transition phases.

---

### Q69. Axios vs fetch?
**Answer:**
fetch is lightweight and native; Axios simplifies interceptors and shared client patterns in large apps.

---

### Q70. SSR vs SSG vs CSR?
**Answer:**
SSR for personalized or rapidly changing pages, SSG for mostly static pages, CSR for highly interactive client-driven dashboards.

---

### Q71. Monorepo vs polyrepo?
**Answer:**
Monorepo for strong shared ownership and dependency visibility; polyrepo for independently moving teams with minimal coupling.

---

### Q72. Socket.IO vs polling?
**Answer:**
Socket.IO for low-latency realtime collaboration; polling for simpler low-frequency updates where realtime is not critical.

---

## Section O: Repo-Backed Scenario Questions

### Q73. Explain how this repo supports scalable frontend development.
**Answer:**
It separates app and shared libs, uses Nx target defaults and caching, enforces boundaries through lint, and keeps testing/storybook integrated in the same workspace.

**Repo references:**
- nx.json
- libs/ccl/src/index.ts
- .eslintrc.js
- .github/workflows/ci.yml

---

### Q74. Explain a data-fetching strategy from this repo.
**Answer:**
The repo uses SWR wrappers for standardized loading/error/retry behavior and an Axios-based shared transport layer for request metadata and auth handling.

**Repo references:**
- apps/uniply/src/hooks/useGetRemoteData.tsx
- libs/uiutils/src/lib/http/index.ts

---

### Q75. Explain a real-time architecture path from this repo.
**Answer:**
Socket provider handles connection/session lifecycle for bidirectional events, while a Next API route streams AI responses with controlled token forwarding.

**Repo references:**
- apps/uniply/src/contexts/SocketProvider.tsx
- apps/uniply/src/app/api/course-search/route.ts

---

### Q76. Explain test strategy from this repo.
**Answer:**
Jest is used for unit-level testing across libs/apps, and Playwright handles browser-level E2E with Nx preset and app bootstrapping via Nx serve.

**Repo references:**
- jest.config.ts
- apps/uniply-e2e/playwright.config.ts

---

### Q77. Explain code quality governance from this repo.
**Answer:**
Quality is enforced via ESLint rules (including Nx module boundaries), Prettier defaults, and editor settings for format-on-save consistency.

**Repo references:**
- .eslintrc.js
- .prettierrc
- .vscode/settings.json

---

## Section P: “Why Not Alternative Stack?” Interview Answers

### Q78. Why not React + Vite only?
**Answer:**
Because this product benefits from Next middleware, server actions, and App Router conventions. Vite is excellent, but for this architecture Next reduced custom backend glue.

---

### Q79. Why not move all tests to Vitest now?
**Answer:**
Jest is already integrated and stable across Nx targets. Migration should be phased and justified with measurable speed and maintenance gains.

---

### Q80. Why not remove Babel completely?
**Answer:**
In mixed ecosystems, Babel dependencies may still be required by parts of toolchain or libraries. Remove only after validating all build/test paths.

---

### Q81. Why not use only WebSockets and remove SSE?
**Answer:**
SSE is simpler and sufficient for one-way progressive AI output. WebSockets should be reserved for flows requiring full duplex communication.

---

### Q82. Why not split monorepo into many repos?
**Answer:**
Current shared component and utility usage strongly benefits from monorepo consistency, affected tasks, and unified release quality controls.

---

## Section Q: Advanced SDE 2 Discussion Prompts

### Q83. If build times regress by 40%, what is your plan?
**Answer:**
- Identify impacted targets and changed graph nodes
- Analyze cache misses and input invalidation
- Profile heavy bundles and dependencies
- Parallelize and split costly targets
- Add regression guardrails in CI

---

### Q84. If live updates start dropping events, how do you debug?
**Answer:**
- Verify socket reconnect/session lifecycle
- Inspect server emit scope and room mapping
- Add event-level tracing with request/session IDs
- Add fallbacks for missed event reconciliation

---

### Q85. If API cost spikes due to refetches, what is your mitigation?
**Answer:**
- Stabilize keys
- Use immutable mode where valid
- Tune revalidate behavior
- Batch requests and add dedupe windows
- Audit accidental rerender-driven fetches

---

### Q86. If team asks to migrate from SCSS to utility-first CSS, how do you decide?
**Answer:**
Run a scoped pilot in one module, evaluate velocity/readability/consistency, estimate migration cost, then decide based on measurable outcomes.

---

### Q87. If you had to modernize stack in 6 months, what roadmap?
**Answer:**
- Phase 1: baseline metrics
- Phase 2: quick wins (cache, lint rules, test speed)
- Phase 3: selective tool migrations (if justified)
- Phase 4: retire legacy paths safely
- Phase 5: long-term governance and docs

---

## Final Prep Tip

For each tool question, keep 3 versions ready:
1. 20-second short answer
2. 60-second with one repo example
3. 2-minute deep answer with trade-off and alternative

That structure makes your responses sound structured, practical, and senior.

---

# Detailed Learning Mode (Expanded Explanations)

This section is intentionally long-form for learning.
Use it to build conceptual depth, not just interview recall.

## 1) Build Systems and Toolchain (Vite, Webpack, Babel, SWC, Turbopack)

### What problem does a build tool actually solve?
At a high level, a modern frontend build system solves five things:
1. Module resolution: maps imports to files/packages.
2. Transformation: converts TypeScript/JSX/modern syntax to browser-compatible output.
3. Bundling/chunking: creates optimized assets for fast loading.
4. Dev experience: fast startup and fast hot updates during coding.
5. Production optimization: minification, tree-shaking, dead code elimination, cache-friendly output.

When interviewers ask "Vite vs Webpack", they are often testing whether you understand these constraints, not just benchmark numbers.

### Vite vs Webpack in practical terms
- Vite is optimized for development speed using native ESM and on-demand transforms.
- Webpack is more mature in legacy/custom ecosystems with deep plugin patterns.

In this repo, your main app path is Nx + Next executors, while Vite is clearly used in Storybook builder configuration:
- libs/ccl/.storybook/main.ts

This is a strong talking point: "We used the right tool in the right layer instead of forcing one tool everywhere."

### Babel vs SWC: when each matters
- SWC is very fast for common transpilation paths.
- Babel still matters where ecosystem plugins/custom transforms are needed.

In this repo, both are present in dependencies, which reflects real-world compatibility strategy rather than ideology:
- package.json
- nx.json (generator option with babel: true)

### Turbopack discussion angle
If asked "why not Turbopack now?", a strong SDE 2 answer is:
- "I evaluate migration based on plugin compatibility, debugging parity, and measurable DX improvement."
- "I do not migrate core tooling only for trend value."

That shows ownership and risk awareness.

---

## 2) Nx Monorepo Thinking (How to Explain Like SDE 2)

### Why monorepo helped in your setup
You have one app and multiple shared libs. That creates natural need for:
- shared contracts
- shared UI primitives
- coordinated versioning
- consistent lint/test/build policy

Nx gives this with project graph + affected execution + cache-aware targets.

Real references:
- nx.json (targetDefaults, namedInputs, cache)
- .github/workflows/ci.yml (affected pipeline)
- apps/uniply/project.json (target executors)

### How to explain affected commands deeply
Affected is not magic. It compares changed files against dependency graph and runs targets only for impacted projects.

Interview framing:
- "Without affected: every push triggers full lint/test/build across workspace."
- "With affected: only impacted projects + dependents run."
- "Result: lower CI time and cost, faster feedback loops."

### Trade-off of Nx
You should also mention downside:
- initial configuration complexity
- team must follow module boundary discipline
- graph/cache understanding needed

This honest trade-off makes your answer stronger.

---

## 3) Next.js Architecture (App Router, Middleware, API Proxy, Server Limits)

### Why Next.js fits this product profile
Your product has authentication, dashboard flows, API routing concerns, and server-side controls.
Next.js gives integrated primitives:
- filesystem routing
- middleware for route security
- API routes for controlled backend access
- server action capability for secure operations

Repo references:
- apps/uniply/next.config.js
- apps/uniply/src/middleware.ts
- apps/uniply/src/app/api/course-search/route.ts

### How to explain middleware like a senior engineer
Do not say "middleware checks token" only.
Say:
- "Middleware enforces edge-level access policy before page code executes."
- "It reduces accidental leakage of protected screens and centralizes route intent."

### Why API proxy route is valuable here
In course search route, token is read server-side and forwarded to backend endpoint.
This pattern gives:
- better secret/token boundary
- request shaping/control
- room for rate limiting and policy checks

That is a better explanation than "it just calls backend".

---

## 4) Data Fetching and Caching (SWR + Axios)

### SWR mental model (important for learning)
SWR means:
- return cached data fast
- revalidate in background
- refresh UI when fresh data arrives

This improves perceived performance and resilience.

Repo references:
- apps/uniply/src/hooks/useGetRemoteData.tsx

### Why immutable mode exists
For data that effectively does not change during session (for example reference/filter options), auto revalidation creates noise and cost.
Using immutable mode avoids unnecessary fetches and improves stability.

### Axios centralization pattern
Shared HTTP client in this repo handles:
- request metadata headers
- token setup and cleanup
- shared response error behavior

Repo reference:
- libs/uiutils/src/lib/http/index.ts

When asked "fetch vs axios", mention not only syntax, but cross-cutting concerns and operational consistency.

### Learning point: transport vs domain
Your component should not care if request is Axios/fetch.
It should consume domain-specific functions/hooks and render states.
That separation is visible in this repo’s hook layering.

---

## 5) Realtime and Streaming (Socket.IO vs SSE)

### Different problem classes
- Socket.IO: bidirectional, event-rich, collaborative or stateful realtime.
- SSE: one-way continuous output from server to client.

Your repo demonstrates both patterns in meaningful ways:
- Socket context lifecycle: apps/uniply/src/contexts/SocketProvider.tsx
- Streaming proxy route: apps/uniply/src/app/api/course-search/route.ts

### What interviewers really test here
They test if you can choose simpler architecture when sufficient.

Strong answer:
- "For AI stream output, one-way progressive response is enough, so SSE reduces complexity."
- "For multi-event state sync with reconnect/session semantics, Socket.IO is better."

### Common pitfalls and mitigations
- Pitfall: event floods and oversized payloads.
  Mitigation: scoped channels, compact event contracts.
- Pitfall: stale connections/session drift.
  Mitigation: reconnect flow and explicit session handling.

---

## 6) Testing Strategy in Real Teams (Jest + Playwright + Storybook)

### What "good testing strategy" means at SDE 2
Not "more tests".
It means right test at right layer:
- unit for deterministic logic and utilities
- integration for module interaction
- e2e for critical user journeys

Repo references:
- jest.config.ts
- apps/uniply-e2e/playwright.config.ts
- libs/ccl/.storybook/main.ts

### How to explain Storybook value beyond visuals
Storybook is not only UI demo.
It is useful for:
- isolated component development
- design/dev alignment
- visual drift detection when combined with review workflows

### Jest vs Vitest (balanced answer)
If asked migration question, avoid binary answers.
Say:
- "Jest is deeply integrated and stable in current Nx workflow."
- "Vitest can be introduced where Vite-native speed gains are meaningful."
- "Migration should be incremental with measurable gain targets."

---

## 7) Linting, Formatting, and Governance

### Why this matters more than style
At scale, linting and formatting are productivity and reliability tools:
- reduce avoidable defects
- reduce PR churn
- preserve architectural boundaries

Repo references:
- .eslintrc.js
- .prettierrc
- .vscode/settings.json

### Module boundaries as architecture guardrails
Nx boundary rules prevent tight coupling between libraries and domains.
This is architecture enforcement through tooling, which is a strong SDE 2 trait.

---

## 8) Decision-Making Framework You Can Reuse

Use this whenever asked "why this tool?":

1. Constraint
- What exact problem were you solving? (speed, reliability, team scale, security)

2. Options
- Which alternatives were realistic in your context?

3. Decision
- Why this option best fit current constraints?

4. Trade-off
- What downside did you knowingly accept?

5. Mitigation
- How did you reduce the downside operationally?

6. Evidence
- What metric improved? (build time, CI duration, defect rate, API calls, latency)

This structure turns an average answer into a senior one.

---

## 9) Expanded Sample Answers (Long Form)

### Long-form Q: "Why not move this codebase to Vite-only right now?"
**Detailed answer:**
I would treat this as a migration program, not a one-line tool switch. This repo already has a stable app build flow with Nx + Next executors, while Vite is used effectively in Storybook tooling. So the first question is not "is Vite good?" but "what measurable problem does migration solve now?"

I would baseline current pain: cold start time, HMR latency, CI duration, and flaky build incidence. Then I would run a scoped proof for one non-critical module and compare outcomes. If we gain substantial productivity with low migration risk, I would phase rollout by domain. If not, I would keep current stack and invest in bottleneck fixes within existing architecture.

This approach avoids unnecessary platform churn and protects product delivery while still allowing modernization.

### Long-form Q: "How do you think about Babel, SWC, and compatibility in teams?"
**Detailed answer:**
I treat transpilers as part of a compatibility envelope. SWC generally gives faster transforms and better developer feedback loops. Babel has broader historical plugin compatibility. In mixed ecosystems, both may coexist temporarily. I avoid hardline removal until I verify all paths: app build, tests, Storybook, and any custom transforms.

In this repository, both Babel and SWC dependencies exist, and Nx generator config reflects Babel preference in some generation defaults. That indicates practical compatibility-first evolution.

### Long-form Q: "What makes Nx valuable beyond just monorepo folder structure?"
**Detailed answer:**
The real value is graph-aware execution. Nx knows project dependencies and can run only affected targets. Combined with cacheable target defaults, this significantly reduces repeated work in CI and local workflows.

I also value boundary enforcement through lint rules, because architecture drift is one of the biggest problems in growing frontend systems. So Nx is not just workspace management; it is execution optimization + architecture governance.

---

## 10) Study Plan (7 Days)

### Day 1
- Build tools: Vite, Webpack, Babel, SWC basics + trade-offs

### Day 2
- Nx deep dive: graph, affected, cache, boundary rules

### Day 3
- Next.js architecture: middleware, API routes, server limits

### Day 4
- SWR + Axios: caching, retries, immutable mode, hook abstraction

### Day 5
- Realtime: Socket.IO vs SSE decision scenarios

### Day 6
- Testing matrix: Jest + Playwright + Storybook strategy

### Day 7
- Mock interviews: answer with decision framework + repo examples

---

## 11) Final Learning Advice

For each topic, prepare these three layers:
1. Concept layer: explain like to a junior.
2. Decision layer: explain why you picked it.
3. Ownership layer: explain trade-offs, risk, and measurable impact.

If you consistently answer in these three layers, you will sound strong for SDE 2 interviews.
