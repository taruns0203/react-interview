# The Ultimate React & Next.js Interview Handbook (2026 Edition)

## Complete Blueprint

> **Subtitle:** Everything You Need to Crack Senior Frontend Interviews at Google, Meta, Amazon, Microsoft, Netflix, Airbnb, Uber, Stripe, Shopify & Vercel
>
> **Target Reader:** Engineers with 3–10 years React experience preparing for Senior, Staff, and FAANG frontend interviews
>
> **Reading Goal:** Finish in 7–10 days · Each chapter: 30–60 minutes
>
> **Total Estimated Pages:** ~1,200–1,400 pages

---

# 1. Complete Table of Contents

---

## PART I — FOUNDATIONS & INTERNALS (Chapters 1–6)

> **Goal:** Master how React actually works under the hood. This is where FAANG interviews separate Senior from Mid-level.

### Chapter 1: React Fiber Architecture
**Pages:** 45–55 · **Reading Time:** 50 min

| # | Subchapter |
|---|-----------|
| 1.1 | Quick Revision — Fiber in One Page |
| 1.2 | Why Fiber Exists — The Stack Reconciler Problem |
| 1.3 | Fiber Node Data Structure — Fields That Matter |
| 1.4 | The Fiber Tree — Current vs. Work-in-Progress (Double Buffering) |
| 1.5 | Work Loop — `workLoopSync` vs. `workLoopConcurrent` |
| 1.6 | `beginWork` and `completeWork` — Phase-by-Phase Walkthrough |
| 1.7 | `commitWork` — The Commit Phase Internals |
| 1.8 | Lanes & Priority Model (Replacing `expirationTime`) |
| 1.9 | Time Slicing — How React Yields to the Browser |
| 1.10 | Interview Explanations — 30s / 2min / 5min |
| 1.11 | Common Interview Questions (25 questions) |
| 1.12 | Coding Questions (5 questions) |
| 1.13 | Common Mistakes Candidates Make |
| 1.14 | Performance Implications of Fiber |
| 1.15 | Production Example — How Netflix Uses Concurrent Features |
| 1.16 | Cheat Sheet |

**Learning Outcomes:**
- Explain Fiber architecture and why it replaced the Stack Reconciler
- Describe the double-buffering technique and its purpose
- Walk through the render and commit phases at the Fiber node level
- Explain the Lanes priority model and time slicing
- Answer any Fiber-related question at Staff-level depth

**Diagram Checklist:**
- [ ] Fiber Node data structure diagram
- [ ] Current Tree vs. WIP Tree (double buffering)
- [ ] Work Loop flowchart (`beginWork` → `completeWork` → `commitWork`)
- [ ] Lanes priority bitmap visualization
- [ ] Time slicing timeline diagram (5ms chunks yielding to browser)
- [ ] Stack Reconciler vs. Fiber comparison diagram

**Interview Questions:** 25
**Coding Questions:** 5

---

### Chapter 2: Reconciliation & Diffing Algorithm
**Pages:** 40–50 · **Reading Time:** 45 min

| # | Subchapter |
|---|-----------|
| 2.1 | Quick Revision — Reconciliation in One Page |
| 2.2 | The O(n) Heuristic — Two Assumptions That Make React Fast |
| 2.3 | Element Type Comparison — Same Type vs. Different Type |
| 2.4 | Key-Based Reconciliation — Why Keys Are Critical |
| 2.5 | List Diffing — Insertions, Deletions, Moves |
| 2.6 | Component Reconciliation vs. DOM Reconciliation |
| 2.7 | `shouldComponentUpdate` and `React.memo` in Reconciliation |
| 2.8 | Bailout Mechanism — When React Skips Re-rendering |
| 2.9 | Fragment, Portal, and Suspense Reconciliation |
| 2.10 | Interview Explanations — 30s / 2min / 5min |
| 2.11 | Common Interview Questions (20 questions) |
| 2.12 | Coding Questions (6 questions) |
| 2.13 | Common Mistakes — Key Anti-patterns |
| 2.14 | Performance — Minimizing Reconciliation Work |
| 2.15 | Production Example — Instagram Feed Infinite Scroll |
| 2.16 | Cheat Sheet |

**Learning Outcomes:**
- Explain the O(n) diffing algorithm and its two key assumptions
- Demonstrate how keys affect reconciliation behavior
- Identify when React bails out of rendering
- Optimize component trees for minimal reconciliation work

**Diagram Checklist:**
- [ ] Tree diffing: O(n³) vs. React's O(n) heuristic
- [ ] Same-type vs. different-type element comparison flowchart
- [ ] Key-based list reconciliation (insertion, deletion, move)
- [ ] Bailout decision tree
- [ ] Reconciliation pipeline (render → diff → commit)

**Interview Questions:** 20
**Coding Questions:** 6

---

### Chapter 3: Virtual DOM & Rendering Pipeline
**Pages:** 35–45 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 3.1 | Quick Revision — Rendering Pipeline in One Page |
| 3.2 | What the Virtual DOM Actually Is (Not What You Think) |
| 3.3 | React Element vs. Fiber Node vs. DOM Node |
| 3.4 | `createElement` → Fiber → DOM — The Full Pipeline |
| 3.5 | Batching — Automatic Batching in React 18+ |
| 3.6 | `flushSync` — When You Need Synchronous Updates |
| 3.7 | Rendering vs. Painting — What "Render" Actually Means in React |
| 3.8 | Browser Rendering Pipeline — Layout, Paint, Composite |
| 3.9 | React's Scheduler & `requestIdleCallback` vs. `MessageChannel` |
| 3.10 | Interview Explanations — 30s / 2min / 5min |
| 3.11 | Common Interview Questions (20 questions) |
| 3.12 | Coding Questions (4 questions) |
| 3.13 | Common Mistakes — VDOM Misconceptions |
| 3.14 | Performance — Rendering Bottlenecks & Profiling |
| 3.15 | Production Example — Google Docs Collaborative Rendering |
| 3.16 | Cheat Sheet |

**Learning Outcomes:**
- Distinguish between React Element, Fiber Node, and DOM Node
- Trace the complete pipeline from JSX to pixels on screen
- Explain automatic batching and when to use `flushSync`
- Understand the browser rendering pipeline and how React interacts with it

**Diagram Checklist:**
- [ ] React Element → Fiber Node → DOM Node mapping
- [ ] Full rendering pipeline flowchart (JSX → createElement → Fiber → DOM → Pixels)
- [ ] Automatic batching timeline diagram
- [ ] Browser rendering pipeline (DOM → CSSOM → Layout → Paint → Composite)
- [ ] React Scheduler architecture (MessageChannel-based)
- [ ] `flushSync` vs. batched update comparison timeline

**Interview Questions:** 20
**Coding Questions:** 4

---

### Chapter 4: Event System & Synthetic Events
**Pages:** 30–35 · **Reading Time:** 35 min

| # | Subchapter |
|---|-----------|
| 4.1 | Quick Revision — Event System in One Page |
| 4.2 | Event Delegation — React's Root-Level Listener Strategy |
| 4.3 | SyntheticEvent — Pooling (Legacy) & Current Implementation |
| 4.4 | Event Propagation in React — Capture, Target, Bubble |
| 4.5 | React 17+ Event Delegation Changes (Root vs. Document) |
| 4.6 | Passive Events, Touch Events & Scroll Performance |
| 4.7 | Custom Events & Event Priority in Concurrent Mode |
| 4.8 | Interview Explanations — 30s / 2min / 5min |
| 4.9 | Common Interview Questions (15 questions) |
| 4.10 | Coding Questions (4 questions) |
| 4.11 | Common Mistakes — `e.persist()`, stale closures in handlers |
| 4.12 | Performance — Event Handler Optimization |
| 4.13 | Production Example — Slack Message Input with Rich Events |
| 4.14 | Cheat Sheet |

**Learning Outcomes:**
- Explain React's event delegation and why it changed in React 17
- Describe how SyntheticEvent works and its relationship to native events
- Handle complex event scenarios (passive, custom, priority-based)

**Diagram Checklist:**
- [ ] Event delegation: document-level vs. root-level (React 16 vs 17+)
- [ ] SyntheticEvent wrapping native event diagram
- [ ] Event propagation phases (capture → target → bubble)
- [ ] Event priority lanes in concurrent mode

**Interview Questions:** 15
**Coding Questions:** 4

---

### Chapter 5: JavaScript Engine & Event Loop for React
**Pages:** 35–40 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 5.1 | Quick Revision — Event Loop in One Page |
| 5.2 | Call Stack, Heap, Task Queue, Microtask Queue |
| 5.3 | Microtasks vs. Macrotasks — How React Leverages Both |
| 5.4 | `requestAnimationFrame` vs. `requestIdleCallback` vs. `setTimeout` |
| 5.5 | How React's Scheduler Cooperates with the Event Loop |
| 5.6 | Why `setState` Is "Asynchronous" — The Real Explanation |
| 5.7 | Memory Management — Garbage Collection & React |
| 5.8 | Web Workers in React Applications |
| 5.9 | Interview Explanations — 30s / 2min / 5min |
| 5.10 | Common Interview Questions (20 questions) |
| 5.11 | Coding Questions (5 questions) |
| 5.12 | Common Mistakes — Blocking the Main Thread |
| 5.13 | Performance — Main Thread Optimization |
| 5.14 | Production Example — Spotify's Smooth Audio Player UI |
| 5.15 | Cheat Sheet |

**Learning Outcomes:**
- Draw the event loop from memory and explain task scheduling
- Explain why `setState` appears asynchronous
- Describe how React's scheduler interacts with browser scheduling APIs
- Identify and fix main thread blocking issues

**Diagram Checklist:**
- [ ] Event loop architecture (call stack, microtask queue, task queue, render steps)
- [ ] Microtask vs. macrotask execution order timeline
- [ ] `rAF` vs. `rIC` vs. `setTimeout` scheduling comparison
- [ ] React scheduler + event loop interaction
- [ ] Memory lifecycle diagram (allocation → use → GC)

**Interview Questions:** 20
**Coding Questions:** 5

---

### Chapter 6: TypeScript for React Interviews
**Pages:** 40–50 · **Reading Time:** 45 min

| # | Subchapter |
|---|-----------|
| 6.1 | Quick Revision — TypeScript Patterns in One Page |
| 6.2 | Component Typing — FC, Props, Children, Generics |
| 6.3 | Hook Typing — useState, useReducer, useRef, useContext |
| 6.4 | Event Typing — FormEvent, MouseEvent, ChangeEvent |
| 6.5 | Generic Components — Tables, Lists, Select, Autocomplete |
| 6.6 | Discriminated Unions for Component Variants |
| 6.7 | Utility Types — `Partial`, `Pick`, `Omit`, `Record`, `Extract`, `Exclude` |
| 6.8 | Advanced Patterns — Conditional Types, Mapped Types, Template Literals |
| 6.9 | Type-Safe API Layer — Zod, tRPC, Tanstack Router |
| 6.10 | `as const`, `satisfies`, and `infer` — Modern TypeScript |
| 6.11 | Interview Explanations — 30s / 2min / 5min |
| 6.12 | Common Interview Questions (25 questions) |
| 6.13 | Coding Questions (8 questions) |
| 6.14 | Common Mistakes — `any` abuse, incorrect generics, over-typing |
| 6.15 | Production Example — Stripe's Type-Safe Payment Form |
| 6.16 | Cheat Sheet |

**Learning Outcomes:**
- Type any React component, hook, or event handler correctly
- Build generic, reusable component APIs with TypeScript
- Use discriminated unions and advanced type patterns
- Demonstrate TypeScript fluency in live coding interviews

**Diagram Checklist:**
- [ ] TypeScript type hierarchy diagram
- [ ] Generic component flow (Props → Component → Output)
- [ ] Discriminated union decision tree
- [ ] Utility types relationship map
- [ ] Type inference flow for hooks

**Interview Questions:** 25
**Coding Questions:** 8

---

## PART II — HOOKS MASTERY (Chapters 7–10)

> **Goal:** Demonstrate deep understanding of every hook, including internals, edge cases, and production patterns.

### Chapter 7: Core Hooks — useState, useEffect, useRef
**Pages:** 50–60 · **Reading Time:** 55 min

| # | Subchapter |
|---|-----------|
| 7.1 | Quick Revision — Core Hooks in One Page |
| 7.2 | useState Internals — The Linked List, Dispatcher, and Queue |
| 7.3 | Functional Updates vs. Direct Updates — When & Why |
| 7.4 | Lazy Initialization — `useState(() => expensiveComputation())` |
| 7.5 | useEffect Internals — The Effect List & Cleanup Lifecycle |
| 7.6 | Dependency Array — How React Compares Dependencies (`Object.is`) |
| 7.7 | useEffect vs. useLayoutEffect — Timing & Use Cases |
| 7.8 | useRef — Beyond DOM Refs: Instance Variables, Previous Values |
| 7.9 | Stale Closures — The #1 Hook Bug (With Visual Explanation) |
| 7.10 | Rules of Hooks — Why & How They're Enforced |
| 7.11 | Interview Explanations — 30s / 2min / 5min |
| 7.12 | Common Interview Questions (30 questions) |
| 7.13 | Coding Questions (8 questions) |
| 7.14 | Common Mistakes — Missing deps, infinite loops, cleanup leaks |
| 7.15 | Performance — Effect optimization patterns |
| 7.16 | Production Example — Facebook Notifications Real-Time Updates |
| 7.17 | Cheat Sheet |

**Learning Outcomes:**
- Explain how hooks are stored as a linked list on Fiber nodes
- Debug stale closures with confidence
- Choose correctly between `useEffect` and `useLayoutEffect`
- Implement production-grade effect patterns (debounce, polling, subscriptions)

**Diagram Checklist:**
- [ ] Hooks linked list on Fiber node
- [ ] useState dispatch queue and state update flow
- [ ] useEffect lifecycle (mount → update → cleanup → unmount)
- [ ] useEffect vs. useLayoutEffect timing in relation to browser paint
- [ ] Stale closure visualization (captured vs. current value)
- [ ] Dependency comparison flow (`Object.is`)

**Interview Questions:** 30
**Coding Questions:** 8

---

### Chapter 8: Performance Hooks — useMemo, useCallback, React.memo
**Pages:** 40–50 · **Reading Time:** 45 min

| # | Subchapter |
|---|-----------|
| 8.1 | Quick Revision — Memoization in One Page |
| 8.2 | useMemo — When Memoization Helps (And When It Hurts) |
| 8.3 | useCallback — Stable References for Child Optimization |
| 8.4 | React.memo — Shallow Comparison & Custom Comparators |
| 8.5 | The React Compiler (React Forget) — Auto-Memoization |
| 8.6 | When NOT to Memoize — The Cost of Memoization |
| 8.7 | Composition Over Memoization — Component Splitting Patterns |
| 8.8 | `use` Hook (React 19) — Promises & Context |
| 8.9 | Interview Explanations — 30s / 2min / 5min |
| 8.10 | Common Interview Questions (20 questions) |
| 8.11 | Coding Questions (6 questions) |
| 8.12 | Common Mistakes — Premature optimization, wrong dependency arrays |
| 8.13 | Performance — Profiling memoization effectiveness |
| 8.14 | Production Example — Airbnb Search Filters with Complex State |
| 8.15 | Cheat Sheet |

**Learning Outcomes:**
- Make informed decisions about when to memoize vs. restructure
- Explain the React Compiler and its impact on manual memoization
- Profile and measure memoization effectiveness
- Use composition patterns as alternatives to memoization

**Diagram Checklist:**
- [ ] Memoization decision tree (when to use useMemo/useCallback/React.memo)
- [ ] Shallow comparison flowchart
- [ ] Component re-render cascade visualization (with and without memo)
- [ ] React Compiler transformation pipeline
- [ ] Cost-benefit analysis: memoize vs. re-render

**Interview Questions:** 20
**Coding Questions:** 6

---

### Chapter 9: Advanced Hooks — useReducer, useContext, useId, useSyncExternalStore
**Pages:** 40–50 · **Reading Time:** 45 min

| # | Subchapter |
|---|-----------|
| 9.1 | Quick Revision — Advanced Hooks in One Page |
| 9.2 | useReducer — Complex State Machines & Action Patterns |
| 9.3 | useReducer vs. useState — Decision Framework |
| 9.4 | useContext — Provider/Consumer Pattern & Performance Traps |
| 9.5 | Context Propagation Internals — How React Finds Consumers |
| 9.6 | useId — SSR-Safe ID Generation |
| 9.7 | useSyncExternalStore — Subscribing to External Stores |
| 9.8 | useInsertionEffect — CSS-in-JS Library Use Case |
| 9.9 | useDeferredValue & useTransition — Concurrent Hooks |
| 9.10 | useOptimistic & useFormStatus (React 19) |
| 9.11 | Interview Explanations — 30s / 2min / 5min |
| 9.12 | Common Interview Questions (25 questions) |
| 9.13 | Coding Questions (6 questions) |
| 9.14 | Common Mistakes — Context re-render issues, reducer anti-patterns |
| 9.15 | Performance — Context optimization techniques |
| 9.16 | Production Example — GitHub Issue Tracker State Management |
| 9.17 | Cheat Sheet |

**Learning Outcomes:**
- Design complex state with useReducer and state machines
- Avoid context performance traps with splitting and memoization
- Use concurrent hooks (`useTransition`, `useDeferredValue`) correctly
- Explain `useSyncExternalStore` and when it's needed

**Diagram Checklist:**
- [ ] useReducer dispatch → action → reducer → state flow
- [ ] useState vs. useReducer decision tree
- [ ] Context propagation through the Fiber tree
- [ ] Context splitting pattern (state + dispatch separation)
- [ ] useTransition vs. useDeferredValue comparison timeline
- [ ] useSyncExternalStore subscription model

**Interview Questions:** 25
**Coding Questions:** 6

---

### Chapter 10: Custom Hooks — Patterns, Architecture & Testing
**Pages:** 35–45 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 10.1 | Quick Revision — Custom Hooks in One Page |
| 10.2 | Custom Hook Design Principles — Composition, Single Responsibility |
| 10.3 | Essential Custom Hooks Library (useDebounce, useThrottle, useLocalStorage, useMediaQuery, useIntersectionObserver, usePrevious, useOnClickOutside) |
| 10.4 | Data Fetching Hooks — useQuery Pattern |
| 10.5 | Form Hooks — Validation, Dirty Tracking, Submission |
| 10.6 | Animation Hooks — useSpring, useAnimation |
| 10.7 | Testing Custom Hooks — `renderHook`, act, async patterns |
| 10.8 | Interview Explanations — 30s / 2min / 5min |
| 10.9 | Common Interview Questions (20 questions) |
| 10.10 | Coding Questions (10 questions) |
| 10.11 | Common Mistakes — Abstraction leaks, over-generalization |
| 10.12 | Production Example — Netflix Video Player Controls |
| 10.13 | Cheat Sheet |

**Learning Outcomes:**
- Design and implement production-quality custom hooks
- Test custom hooks with `renderHook` and `act`
- Build hooks for common patterns (debounce, intersection, media query)
- Demonstrate hook composition in live coding

**Diagram Checklist:**
- [ ] Custom hook composition architecture
- [ ] Hook dependency graph for complex features
- [ ] Testing pyramid for custom hooks
- [ ] Data fetching hook state machine (idle → loading → success/error)

**Interview Questions:** 20
**Coding Questions:** 10

---

## PART III — COMPONENT PATTERNS & ARCHITECTURE (Chapters 11–14)

> **Goal:** Demonstrate senior-level component design thinking and architectural decision-making.

### Chapter 11: Component Design Patterns
**Pages:** 50–60 · **Reading Time:** 55 min

| # | Subchapter |
|---|-----------|
| 11.1 | Quick Revision — Component Patterns in One Page |
| 11.2 | Compound Components — API Design Like Radix/Headless UI |
| 11.3 | Render Props — Still Relevant Patterns |
| 11.4 | Higher-Order Components — Legacy Pattern Understanding |
| 11.5 | Controlled vs. Uncontrolled Components — Decision Framework |
| 11.6 | Headless Components — Logic Without UI |
| 11.7 | Polymorphic Components — `as` Prop Pattern |
| 11.8 | Slot Pattern — Flexible Component Composition |
| 11.9 | Provider Pattern — Dependency Injection in React |
| 11.10 | Container/Presentation Pattern — When It Still Makes Sense |
| 11.11 | Interview Explanations — 30s / 2min / 5min |
| 11.12 | Common Interview Questions (25 questions) |
| 11.13 | Coding Questions (8 questions) |
| 11.14 | Common Mistakes — Pattern misuse, over-engineering |
| 11.15 | Production Example — Stripe Elements Component Architecture |
| 11.16 | Cheat Sheet |

**Learning Outcomes:**
- Choose the right pattern for a given component requirement
- Implement compound components with shared state
- Build type-safe polymorphic components
- Articulate trade-offs between patterns in interviews

**Diagram Checklist:**
- [ ] Component pattern decision tree
- [ ] Compound component data flow diagram
- [ ] HOC wrapping visualization
- [ ] Controlled vs. Uncontrolled comparison table
- [ ] Headless component architecture
- [ ] Polymorphic component type flow

**Interview Questions:** 25
**Coding Questions:** 8

---

### Chapter 12: State Management Architecture
**Pages:** 50–60 · **Reading Time:** 55 min

| # | Subchapter |
|---|-----------|
| 12.1 | Quick Revision — State Management in One Page |
| 12.2 | Local State vs. Global State — Decision Matrix |
| 12.3 | Lifting State Up vs. Composition vs. Context |
| 12.4 | Redux Toolkit — Modern Redux (When & Why) |
| 12.5 | Zustand — Minimal Global State |
| 12.6 | Jotai — Atomic State Management |
| 12.7 | React Query / TanStack Query — Server State vs. Client State |
| 12.8 | URL State — Search Params as State |
| 12.9 | Form State — React Hook Form, Formik, Conform |
| 12.10 | State Machine Approach — XState for Complex Flows |
| 12.11 | Comparing State Solutions — Feature Matrix |
| 12.12 | Interview Explanations — 30s / 2min / 5min |
| 12.13 | Common Interview Questions (30 questions) |
| 12.14 | Coding Questions (6 questions) |
| 12.15 | Common Mistakes — Global state abuse, unnecessary state, derived state |
| 12.16 | Performance — State update optimization |
| 12.17 | Production Example — Airbnb Booking Flow State Architecture |
| 12.18 | Cheat Sheet |

**Learning Outcomes:**
- Choose the right state management solution for any scenario
- Distinguish server state from client state
- Design state architecture for complex applications
- Articulate trade-offs between Redux, Zustand, Jotai, and React Query

**Diagram Checklist:**
- [ ] State management decision tree
- [ ] Local vs. shared vs. global vs. server state quadrant
- [ ] Redux data flow (action → middleware → reducer → store → view)
- [ ] Zustand store architecture
- [ ] React Query cache lifecycle (fresh → stale → garbage collected)
- [ ] Server state vs. client state Venn diagram
- [ ] State machine diagram for complex booking flow

**Interview Questions:** 30
**Coding Questions:** 6

---

### Chapter 13: Error Handling, Boundaries & Resilience
**Pages:** 30–35 · **Reading Time:** 35 min

| # | Subchapter |
|---|-----------|
| 13.1 | Quick Revision — Error Handling in One Page |
| 13.2 | Error Boundaries — Class Component Necessity |
| 13.3 | Error Boundary Placement Strategy — Granular vs. Global |
| 13.4 | `getDerivedStateFromError` vs. `componentDidCatch` |
| 13.5 | Error Recovery Patterns — Retry, Fallback, Reset |
| 13.6 | Async Error Handling — Promises, Suspense, Error Boundaries |
| 13.7 | Error Reporting — Sentry, DataDog Integration |
| 13.8 | Graceful Degradation Strategies |
| 13.9 | Interview Explanations — 30s / 2min / 5min |
| 13.10 | Common Interview Questions (15 questions) |
| 13.11 | Coding Questions (4 questions) |
| 13.12 | Common Mistakes — Missing boundaries, catching everything |
| 13.13 | Production Example — Stripe Payment Error Recovery |
| 13.14 | Cheat Sheet |

**Learning Outcomes:**
- Design error boundary strategies for production apps
- Implement retry and recovery patterns
- Handle async errors across Suspense and Error Boundaries
- Explain error handling architecture in system design interviews

**Diagram Checklist:**
- [ ] Error boundary placement strategy diagram
- [ ] Error propagation flow (child → boundary → fallback)
- [ ] Error recovery state machine (error → retry → success/fallback)
- [ ] Async error handling decision tree

**Interview Questions:** 15
**Coding Questions:** 4

---

### Chapter 14: Accessibility (a11y) for Frontend Interviews
**Pages:** 30–35 · **Reading Time:** 35 min

| # | Subchapter |
|---|-----------|
| 14.1 | Quick Revision — a11y in One Page |
| 14.2 | ARIA Roles, States, Properties — What Interviewers Expect |
| 14.3 | Keyboard Navigation — Focus Management in React |
| 14.4 | Screen Reader Testing — How Components Announce |
| 14.5 | Accessible Forms — Labels, Errors, Live Regions |
| 14.6 | Color Contrast, Motion, Reduced Motion |
| 14.7 | Focus Trapping — Modals, Dialogs, Dropdowns |
| 14.8 | `aria-live` Regions for Dynamic Content |
| 14.9 | Interview Explanations — 30s / 2min / 5min |
| 14.10 | Common Interview Questions (15 questions) |
| 14.11 | Coding Questions (4 questions) |
| 14.12 | Common Mistakes — Divs with onClick, missing labels, tab order |
| 14.13 | Production Example — Google Search Accessibility Patterns |
| 14.14 | Cheat Sheet |

**Learning Outcomes:**
- Implement accessible components that pass FAANG a11y reviews
- Handle focus management for modals, drawers, and dynamic content
- Use ARIA correctly (and know when NOT to use it)
- Test accessibility during live coding interviews

**Diagram Checklist:**
- [ ] ARIA role hierarchy diagram
- [ ] Focus management flow for modal open/close
- [ ] Keyboard navigation flow for complex components
- [ ] Accessibility testing checklist as a decision tree

**Interview Questions:** 15
**Coding Questions:** 4

---

## PART IV — REACT 18/19 & CONCURRENT FEATURES (Chapters 15–18)

> **Goal:** Master the latest React features that separate 2024 interviews from 2020 interviews.

### Chapter 15: Concurrent React & Transitions
**Pages:** 40–50 · **Reading Time:** 45 min

| # | Subchapter |
|---|-----------|
| 15.1 | Quick Revision — Concurrent React in One Page |
| 15.2 | What Concurrent Rendering Actually Means |
| 15.3 | `startTransition` — Marking Non-Urgent Updates |
| 15.4 | `useTransition` — Pending States for Transitions |
| 15.5 | `useDeferredValue` — Deferring Expensive Renders |
| 15.6 | Automatic Batching in React 18 |
| 15.7 | Concurrent Mode Internals — Lanes, Interruptible Rendering |
| 15.8 | Tearing — What It Is and How `useSyncExternalStore` Prevents It |
| 15.9 | Interview Explanations — 30s / 2min / 5min |
| 15.10 | Common Interview Questions (20 questions) |
| 15.11 | Coding Questions (5 questions) |
| 15.12 | Common Mistakes — Misusing transitions, wrapping everything in transitions |
| 15.13 | Performance — Measuring concurrent rendering benefits |
| 15.14 | Production Example — Facebook Search with Type-Ahead |
| 15.15 | Cheat Sheet |

**Learning Outcomes:**
- Explain concurrent rendering and its benefits for UX
- Use `startTransition` and `useDeferredValue` correctly
- Understand tearing and `useSyncExternalStore`
- Demonstrate concurrent features in live coding

**Diagram Checklist:**
- [ ] Concurrent vs. synchronous rendering timeline comparison
- [ ] Transition update flow (urgent vs. transition lane)
- [ ] `useDeferredValue` rendering timeline
- [ ] Tearing scenario visualization
- [ ] Automatic batching before/after React 18

**Interview Questions:** 20
**Coding Questions:** 5

---

### Chapter 16: Suspense, Lazy Loading & Code Splitting
**Pages:** 40–45 · **Reading Time:** 45 min

| # | Subchapter |
|---|-----------|
| 16.1 | Quick Revision — Suspense in One Page |
| 16.2 | Suspense Internals — How "Throwing Promises" Works |
| 16.3 | `React.lazy` — Component-Level Code Splitting |
| 16.4 | Route-Based Splitting vs. Component-Based Splitting |
| 16.5 | Suspense for Data Fetching — The Promise Integration |
| 16.6 | SuspenseList — Coordinating Multiple Suspense Boundaries |
| 16.7 | Nested Suspense — Reveal Order & Fallback Cascading |
| 16.8 | Streaming SSR with Suspense |
| 16.9 | `use()` Hook — The Future of Data Fetching in React |
| 16.10 | Preloading & Prefetching Strategies |
| 16.11 | Interview Explanations — 30s / 2min / 5min |
| 16.12 | Common Interview Questions (20 questions) |
| 16.13 | Coding Questions (5 questions) |
| 16.14 | Common Mistakes — Suspense boundary placement, waterfall fetching |
| 16.15 | Performance — Bundle analysis & splitting strategies |
| 16.16 | Production Example — Netflix Title Detail Page Progressive Loading |
| 16.17 | Cheat Sheet |

**Learning Outcomes:**
- Explain Suspense internals (promise throwing mechanism)
- Implement effective code splitting strategies
- Use Suspense for data fetching with proper boundary placement
- Design streaming SSR with Suspense

**Diagram Checklist:**
- [ ] Suspense mechanism (throw promise → catch → re-render on resolve)
- [ ] Code splitting decision tree (route vs. component vs. interaction)
- [ ] Nested Suspense reveal order
- [ ] Streaming SSR with Suspense timeline
- [ ] Bundle splitting visualization (before vs. after)

**Interview Questions:** 20
**Coding Questions:** 5

---

### Chapter 17: Server Components & Server Actions
**Pages:** 45–55 · **Reading Time:** 50 min

| # | Subchapter |
|---|-----------|
| 17.1 | Quick Revision — RSC in One Page |
| 17.2 | The Mental Model — Server vs. Client Component Boundary |
| 17.3 | RSC Wire Format — How Server Components Serialize |
| 17.4 | `"use client"` and `"use server"` Directives — What They Actually Do |
| 17.5 | Server Component Rendering Pipeline |
| 17.6 | Composition Patterns — Server Components Wrapping Client Components |
| 17.7 | Data Fetching in Server Components — No Waterfall Pattern |
| 17.8 | Server Actions — Form Handling & Mutations |
| 17.9 | `useActionState` & `useFormStatus` — Progressive Enhancement |
| 17.10 | Serialization Boundaries — What Can Cross Server → Client |
| 17.11 | When to Use Server vs. Client Components — Decision Matrix |
| 17.12 | Interview Explanations — 30s / 2min / 5min |
| 17.13 | Common Interview Questions (25 questions) |
| 17.14 | Coding Questions (6 questions) |
| 17.15 | Common Mistakes — Everything as client, serialization errors |
| 17.16 | Performance — Zero-Bundle-Size Components, Streaming |
| 17.17 | Production Example — Vercel Dashboard Architecture |
| 17.18 | Cheat Sheet |

**Learning Outcomes:**
- Explain the RSC architecture and wire format
- Design component trees with correct server/client boundaries
- Implement Server Actions for mutations
- Articulate the zero-bundle-size benefit of Server Components

**Diagram Checklist:**
- [ ] Server Component rendering pipeline (Server → Wire Format → Client)
- [ ] Server vs. Client component boundary visualization
- [ ] RSC wire format structure
- [ ] Server Action mutation flow
- [ ] Composition pattern: Server wrapping Client
- [ ] Decision matrix: Server vs. Client component
- [ ] Serialization boundary diagram

**Interview Questions:** 25
**Coding Questions:** 6

---

### Chapter 18: React 19 Features & The `use` API
**Pages:** 30–35 · **Reading Time:** 35 min

| # | Subchapter |
|---|-----------|
| 18.1 | Quick Revision — React 19 in One Page |
| 18.2 | The `use` Hook — Reading Promises and Context |
| 18.3 | `useOptimistic` — Optimistic UI Updates |
| 18.4 | `useFormStatus` — Form Submission State |
| 18.5 | `useActionState` — Action + State Composition |
| 18.6 | Document Metadata — `<title>`, `<meta>`, `<link>` in Components |
| 18.7 | Ref as a Prop — No More `forwardRef` |
| 18.8 | React Compiler (React Forget) — Deep Dive |
| 18.9 | Interview Explanations — 30s / 2min / 5min |
| 18.10 | Common Interview Questions (15 questions) |
| 18.11 | Coding Questions (4 questions) |
| 18.12 | Common Mistakes — Misunderstanding `use` limitations |
| 18.13 | Production Example — Meta's Internal App Migration |
| 18.14 | Cheat Sheet |

**Learning Outcomes:**
- Demonstrate knowledge of React 19 features
- Use the `use` hook for data fetching and context
- Implement optimistic UI with `useOptimistic`
- Explain the React Compiler's impact on development

**Diagram Checklist:**
- [ ] `use` hook resolution flow
- [ ] Optimistic update lifecycle (optimistic → server → confirm/rollback)
- [ ] React Compiler compilation pipeline
- [ ] React 19 feature evolution timeline
- [ ] `forwardRef` → ref-as-prop migration diagram

**Interview Questions:** 15
**Coding Questions:** 4

---

## PART V — NEXT.JS MASTERY (Chapters 19–24)

> **Goal:** Master Next.js at the level expected for Vercel, Shopify, and any company using Next.js in production.

### Chapter 19: Next.js App Router Architecture
**Pages:** 50–60 · **Reading Time:** 55 min

| # | Subchapter |
|---|-----------|
| 19.1 | Quick Revision — App Router in One Page |
| 19.2 | File-System Routing — Conventions & Colocation |
| 19.3 | `page.tsx`, `layout.tsx`, `template.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx` |
| 19.4 | Route Groups — `(group)` Organization |
| 19.5 | Dynamic Routes — `[slug]`, `[...slug]`, `[[...slug]]` |
| 19.6 | Parallel Routes — `@slot` Pattern |
| 19.7 | Intercepting Routes — `(.)`, `(..)`, `(...)` |
| 19.8 | Route Handlers — API Routes in App Router |
| 19.9 | Middleware — Edge Runtime, Matchers, Redirects |
| 19.10 | `generateStaticParams` — Static Generation for Dynamic Routes |
| 19.11 | Linking and Navigation — `<Link>`, `useRouter`, `redirect` |
| 19.12 | App Router vs. Pages Router — Migration Guide |
| 19.13 | Interview Explanations — 30s / 2min / 5min |
| 19.14 | Common Interview Questions (25 questions) |
| 19.15 | Coding Questions (5 questions) |
| 19.16 | Common Mistakes — Layout re-rendering, wrong file conventions |
| 19.17 | Production Example — Shopify Storefront Routing |
| 19.18 | Cheat Sheet |

**Learning Outcomes:**
- Design complex routing architectures using App Router conventions
- Use parallel and intercepting routes for advanced UX patterns
- Configure middleware for authentication and redirects
- Migrate from Pages Router to App Router

**Diagram Checklist:**
- [ ] File-system routing to URL mapping
- [ ] Layout nesting and rendering hierarchy
- [ ] Parallel routes rendering model
- [ ] Intercepting routes flow diagram
- [ ] Middleware execution pipeline
- [ ] App Router vs. Pages Router comparison table
- [ ] Route segment config options tree

**Interview Questions:** 25
**Coding Questions:** 5

---

### Chapter 20: Next.js Rendering Strategies
**Pages:** 45–55 · **Reading Time:** 50 min

| # | Subchapter |
|---|-----------|
| 20.1 | Quick Revision — Rendering Strategies in One Page |
| 20.2 | Static Rendering (SSG) — Build-Time Generation |
| 20.3 | Dynamic Rendering (SSR) — Request-Time Rendering |
| 20.4 | Streaming — Progressive Page Delivery |
| 20.5 | Incremental Static Regeneration (ISR) — Time-Based & On-Demand |
| 20.6 | Partial Prerendering (PPR) — The Future of Rendering |
| 20.7 | Static vs. Dynamic Detection — How Next.js Decides |
| 20.8 | Hydration — Full, Selective, Progressive |
| 20.9 | Hydration Mismatch Debugging |
| 20.10 | Edge Runtime vs. Node.js Runtime |
| 20.11 | Interview Explanations — 30s / 2min / 5min |
| 20.12 | Common Interview Questions (25 questions) |
| 20.13 | Coding Questions (5 questions) |
| 20.14 | Common Mistakes — Accidental dynamic rendering, hydration mismatches |
| 20.15 | Performance — Choosing the right rendering strategy |
| 20.16 | Production Example — Vercel Blog with Mixed Rendering |
| 20.17 | Cheat Sheet |

**Learning Outcomes:**
- Choose the optimal rendering strategy for any page
- Explain Partial Prerendering and its advantages
- Debug hydration mismatches
- Configure ISR with on-demand revalidation

**Diagram Checklist:**
- [ ] Rendering strategy decision tree (Static → Dynamic → Streaming → PPR)
- [ ] SSG vs. SSR vs. ISR vs. Streaming timeline comparison
- [ ] Partial Prerendering architecture (static shell + dynamic holes)
- [ ] Hydration process visualization
- [ ] Edge vs. Node runtime comparison
- [ ] Static/Dynamic detection flowchart

**Interview Questions:** 25
**Coding Questions:** 5

---

### Chapter 21: Next.js Caching — The Complete Mental Model
**Pages:** 45–55 · **Reading Time:** 50 min

| # | Subchapter |
|---|-----------|
| 21.1 | Quick Revision — Caching in One Page |
| 21.2 | The Four Caching Layers — Request, Data, Full Route, Router |
| 21.3 | Request Memoization — `fetch` Deduplication |
| 21.4 | Data Cache — Persistent Cross-Request Cache |
| 21.5 | Full Route Cache — Static Route Caching |
| 21.6 | Router Cache — Client-Side Navigation Cache |
| 21.7 | `revalidatePath` and `revalidateTag` — Cache Invalidation |
| 21.8 | `unstable_cache` and `cacheLife` — Advanced Caching |
| 21.9 | Cache Interactions — How the Four Layers Work Together |
| 21.10 | `no-store`, `force-cache`, `revalidate` — Fetch Options |
| 21.11 | Interview Explanations — 30s / 2min / 5min |
| 21.12 | Common Interview Questions (20 questions) |
| 21.13 | Coding Questions (4 questions) |
| 21.14 | Common Mistakes — Stale data, cache not invalidating |
| 21.15 | Production Example — E-Commerce Product Catalog with ISR |
| 21.16 | Cheat Sheet |

**Learning Outcomes:**
- Explain all four caching layers and their interactions
- Configure cache invalidation strategies
- Debug caching issues in production
- Design caching architecture for complex applications

**Diagram Checklist:**
- [ ] Four caching layers architecture diagram
- [ ] Request memoization flow
- [ ] Data cache lifecycle (HIT → MISS → SET)
- [ ] Full route cache generation and invalidation
- [ ] Router cache prefetch and invalidation
- [ ] Cache interaction matrix (how layers affect each other)
- [ ] Cache invalidation strategies decision tree

**Interview Questions:** 20
**Coding Questions:** 4

---

### Chapter 22: Next.js Data Fetching Patterns
**Pages:** 35–45 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 22.1 | Quick Revision — Data Fetching in One Page |
| 22.2 | Server-Side Data Fetching — `async` Server Components |
| 22.3 | Parallel Data Fetching — Avoiding Waterfalls |
| 22.4 | Sequential vs. Parallel — When Each Is Appropriate |
| 22.5 | Client-Side Fetching — SWR vs. TanStack Query |
| 22.6 | Server Actions for Mutations |
| 22.7 | Streaming with Suspense for Data |
| 22.8 | Preloading Data — `preload` Pattern |
| 22.9 | Database Queries in Server Components — Prisma, Drizzle |
| 22.10 | Interview Explanations — 30s / 2min / 5min |
| 22.11 | Common Interview Questions (20 questions) |
| 22.12 | Coding Questions (5 questions) |
| 22.13 | Common Mistakes — Waterfall fetching, N+1 queries |
| 22.14 | Production Example — Dashboard with Real-Time Data |
| 22.15 | Cheat Sheet |

**Learning Outcomes:**
- Design waterfall-free data fetching architectures
- Choose between server-side and client-side fetching
- Implement streaming data patterns with Suspense
- Use Server Actions for mutations with proper error handling

**Diagram Checklist:**
- [ ] Waterfall vs. parallel data fetching timeline
- [ ] Server Component data fetching flow
- [ ] Client-side fetching with SWR/TanStack Query cache flow
- [ ] Server Action mutation → revalidation cycle
- [ ] Streaming data delivery timeline
- [ ] Data fetching pattern decision tree

**Interview Questions:** 20
**Coding Questions:** 5

---

### Chapter 23: Next.js Authentication & Authorization
**Pages:** 30–40 · **Reading Time:** 35 min

| # | Subchapter |
|---|-----------|
| 23.1 | Quick Revision — Auth in One Page |
| 23.2 | Authentication Strategies — JWT, Session, OAuth |
| 23.3 | NextAuth.js / Auth.js — Setup & Configuration |
| 23.4 | Middleware-Based Route Protection |
| 23.5 | Server Component Auth Checks |
| 23.6 | Client Component Auth — `useSession` Pattern |
| 23.7 | Role-Based Access Control (RBAC) |
| 23.8 | CSRF Protection & Security Headers |
| 23.9 | Interview Explanations — 30s / 2min / 5min |
| 23.10 | Common Interview Questions (15 questions) |
| 23.11 | Coding Questions (4 questions) |
| 23.12 | Common Mistakes — Client-only auth checks, token exposure |
| 23.13 | Production Example — SaaS Dashboard Auth Architecture |
| 23.14 | Cheat Sheet |

**Learning Outcomes:**
- Design secure authentication flows for Next.js applications
- Implement middleware-based route protection
- Handle auth in both Server and Client Components
- Explain authentication architecture in system design interviews

**Diagram Checklist:**
- [ ] Authentication flow diagram (login → token → session)
- [ ] Middleware auth check pipeline
- [ ] OAuth flow (Authorization Code Grant)
- [ ] RBAC permission matrix
- [ ] Server vs. client auth check flow

**Interview Questions:** 15
**Coding Questions:** 4

---

### Chapter 24: Next.js Performance & Deployment
**Pages:** 35–40 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 24.1 | Quick Revision — Performance in One Page |
| 24.2 | Core Web Vitals — LCP, FID/INP, CLS |
| 24.3 | Image Optimization — `next/image` Deep Dive |
| 24.4 | Font Optimization — `next/font` |
| 24.5 | Script Optimization — `next/script` Strategies |
| 24.6 | Bundle Analysis — `@next/bundle-analyzer` |
| 24.7 | Edge Functions & Serverless Functions |
| 24.8 | Deployment — Vercel, AWS, Docker, Self-Hosted |
| 24.9 | Monitoring — Analytics, Speed Insights |
| 24.10 | Interview Explanations — 30s / 2min / 5min |
| 24.11 | Common Interview Questions (15 questions) |
| 24.12 | Coding Questions (3 questions) |
| 24.13 | Common Mistakes — Unoptimized images, layout shifts |
| 24.14 | Production Example — E-Commerce Performance Optimization |
| 24.15 | Cheat Sheet |

**Learning Outcomes:**
- Optimize Core Web Vitals for Next.js applications
- Configure image, font, and script optimization
- Analyze and reduce bundle sizes
- Deploy Next.js to various platforms

**Diagram Checklist:**
- [ ] Core Web Vitals measurement timeline
- [ ] Image optimization pipeline (srcSet, blur placeholder, lazy loading)
- [ ] Bundle splitting visualization
- [ ] Deployment architecture comparison (Vercel vs. AWS vs. Docker)
- [ ] Performance optimization checklist flowchart

**Interview Questions:** 15
**Coding Questions:** 3

---

## PART VI — TESTING & QUALITY (Chapters 25–26)

> **Goal:** Demonstrate the testing maturity expected of Senior/Staff engineers.

### Chapter 25: Testing React Applications
**Pages:** 45–55 · **Reading Time:** 50 min

| # | Subchapter |
|---|-----------|
| 25.1 | Quick Revision — Testing Strategy in One Page |
| 25.2 | Testing Philosophy — What to Test & What Not to Test |
| 25.3 | Unit Testing — Vitest / Jest Setup & Patterns |
| 25.4 | Component Testing — React Testing Library Best Practices |
| 25.5 | Testing Hooks — `renderHook`, `act`, Async Patterns |
| 25.6 | Integration Testing — Multi-Component Flows |
| 25.7 | E2E Testing — Playwright / Cypress for React |
| 25.8 | Mocking — API Calls (MSW), Modules, Timers |
| 25.9 | Snapshot Testing — When & How |
| 25.10 | Testing Server Components & Server Actions |
| 25.11 | Visual Regression Testing — Chromatic, Percy |
| 25.12 | Test Coverage Strategy — Meaningful Metrics |
| 25.13 | Interview Explanations — 30s / 2min / 5min |
| 25.14 | Common Interview Questions (20 questions) |
| 25.15 | Coding Questions (8 questions) |
| 25.16 | Common Mistakes — Testing implementation details, brittle tests |
| 25.17 | Production Example — Stripe Checkout Test Suite Architecture |
| 25.18 | Cheat Sheet |

**Learning Outcomes:**
- Design a comprehensive testing strategy for React applications
- Write meaningful tests using React Testing Library
- Test complex async scenarios and Server Components
- Articulate testing philosophy in behavioral interviews

**Diagram Checklist:**
- [ ] Testing pyramid (unit → integration → E2E)
- [ ] React Testing Library query priority diagram
- [ ] MSW request interception flow
- [ ] Testing strategy decision tree
- [ ] Test coverage heat map example

**Interview Questions:** 20
**Coding Questions:** 8

---

### Chapter 26: Performance Profiling & Optimization
**Pages:** 40–50 · **Reading Time:** 45 min

| # | Subchapter |
|---|-----------|
| 26.1 | Quick Revision — Performance in One Page |
| 26.2 | React DevTools Profiler — Flamegraph & Ranked Chart |
| 26.3 | Chrome DevTools — Performance Tab Deep Dive |
| 26.4 | Lighthouse Audit — Interpreting & Improving Scores |
| 26.5 | Identifying Re-render Issues — `why-did-you-render` |
| 26.6 | Virtualization — `react-window`, `react-virtuoso`, `@tanstack/virtual` |
| 26.7 | Web Workers for Heavy Computation |
| 26.8 | Memory Leak Detection & Prevention |
| 26.9 | Bundle Size Optimization — Tree Shaking, Dynamic Imports |
| 26.10 | Network Optimization — Prefetching, Preloading, Service Workers |
| 26.11 | Interview Explanations — 30s / 2min / 5min |
| 26.12 | Common Interview Questions (20 questions) |
| 26.13 | Coding Questions (5 questions) |
| 26.14 | Common Mistakes — Premature optimization, wrong bottleneck |
| 26.15 | Production Example — Google Docs Editor Performance |
| 26.16 | Cheat Sheet |

**Learning Outcomes:**
- Profile React applications using DevTools
- Identify and fix re-render issues
- Implement virtualization for large lists
- Optimize bundle size and network performance

**Diagram Checklist:**
- [ ] React Profiler flamegraph interpretation guide
- [ ] Re-render cascade visualization
- [ ] Virtualization rendering window diagram
- [ ] Memory leak detection flow
- [ ] Bundle optimization decision tree
- [ ] Network waterfall optimization

**Interview Questions:** 20
**Coding Questions:** 5

---

## PART VII — MACHINE CODING ROUNDS (Chapters 27–30)

> **Goal:** Ace the machine coding round — the most practical interview format at FAANG companies.

### Chapter 27: Machine Coding Strategy & Framework
**Pages:** 25–30 · **Reading Time:** 30 min

| # | Subchapter |
|---|-----------|
| 27.1 | What Interviewers Look For in Machine Coding |
| 27.2 | Time Management — 45min / 60min / 90min Strategies |
| 27.3 | Project Structure for Machine Coding |
| 27.4 | Component API Design Under Pressure |
| 27.5 | State Management Decisions in Live Coding |
| 27.6 | When to Use Libraries vs. Build from Scratch |
| 27.7 | Communication During Machine Coding |
| 27.8 | Code Quality vs. Feature Completeness Trade-off |
| 27.9 | Common Machine Coding Scoring Rubrics |
| 27.10 | Cheat Sheet |

**Learning Outcomes:**
- Structure machine coding attempts for maximum points
- Make rapid architecture decisions under time pressure
- Communicate effectively during live coding

**Diagram Checklist:**
- [ ] Machine coding time allocation strategy
- [ ] Project scaffolding template
- [ ] Feature prioritization matrix
- [ ] Communication framework timeline

**Interview Questions:** 0
**Coding Questions:** 0 (framework chapter)

---

### Chapter 28: UI Component Machine Coding
**Pages:** 60–70 · **Reading Time:** 60 min

| # | Subchapter |
|---|-----------|
| 28.1 | Autocomplete / Typeahead Search |
| 28.2 | Modal / Dialog System |
| 28.3 | Dropdown / Select Component |
| 28.4 | Data Table with Sort, Filter, Pagination |
| 28.5 | Infinite Scroll List |
| 28.6 | Tabs Component |
| 28.7 | Accordion / Collapsible |
| 28.8 | Toast / Notification System |
| 28.9 | Carousel / Image Slider |
| 28.10 | File Upload with Progress |
| 28.11 | Star Rating Component |
| 28.12 | Multi-Select with Tags |
| 28.13 | Date Picker (Simplified) |
| 28.14 | Tooltip / Popover |
| 28.15 | Tree View / Nested List |

*Each component includes:*
- Requirements specification
- Component API design
- State management approach
- Keyboard accessibility
- Edge cases
- Complete implementation
- Testing approach
- Follow-up questions interviewers ask

**Learning Outcomes:**
- Build any common UI component from scratch in 45 minutes
- Handle accessibility, keyboard navigation, and edge cases
- Design flexible, extensible component APIs

**Diagram Checklist:**
- [ ] Component state machine for each component
- [ ] Event handling flow for complex interactions
- [ ] Accessibility tree for each component

**Interview Questions:** 30 (follow-up questions per component)
**Coding Questions:** 15 (full implementations)

---

### Chapter 29: Application Machine Coding
**Pages:** 50–60 · **Reading Time:** 55 min

| # | Subchapter |
|---|-----------|
| 29.1 | Todo App with Filters, Drag & Drop (Standard Warmup) |
| 29.2 | Shopping Cart with Inventory Management |
| 29.3 | Kanban Board (Trello Clone) |
| 29.4 | Chat Application UI |
| 29.5 | Email Client (Gmail-Inspired) |
| 29.6 | Calendar / Event Scheduler |
| 29.7 | Photo Gallery with Lightbox |
| 29.8 | Comment System with Nested Replies |
| 29.9 | Poll / Survey Creator |
| 29.10 | Spreadsheet (Simple Google Sheets) |
| 29.11 | Markdown Editor with Preview |
| 29.12 | Multi-Step Form Wizard |

*Each application includes:*
- Feature requirements
- Component hierarchy
- State architecture
- Data flow
- 45-min scope vs. 90-min scope
- Implementation approach

**Learning Outcomes:**
- Decompose application requirements into components rapidly
- Design state architecture for multi-feature applications
- Prioritize features based on time constraints

**Diagram Checklist:**
- [ ] Component hierarchy for each application
- [ ] State flow diagram for each application
- [ ] Feature prioritization matrix per time constraint

**Interview Questions:** 24 (follow-ups per application)
**Coding Questions:** 12 (full implementations)

---

### Chapter 30: Hooks & Utility Machine Coding
**Pages:** 35–40 · **Reading Time:** 35 min

| # | Subchapter |
|---|-----------|
| 30.1 | Implement `useDebounce` |
| 30.2 | Implement `useThrottle` |
| 30.3 | Implement `useLocalStorage` |
| 30.4 | Implement `usePrevious` |
| 30.5 | Implement `useIntersectionObserver` |
| 30.6 | Implement `useOnClickOutside` |
| 30.7 | Implement `useFetch` with caching |
| 30.8 | Implement `useMediaQuery` |
| 30.9 | Implement `useEventListener` |
| 30.10 | Implement `useInterval` / `useTimeout` |
| 30.11 | Implement `useKeyPress` |
| 30.12 | Implement `useClipboard` |
| 30.13 | Implement `useUndoRedo` |
| 30.14 | Implement `useForm` with validation |
| 30.15 | Implement `useVirtualScroll` |

*Each hook includes:*
- Specification
- Implementation
- Tests
- Edge cases
- TypeScript types
- Follow-up extensions

**Learning Outcomes:**
- Implement any common custom hook from memory
- Handle edge cases (SSR, cleanup, race conditions)
- Write TypeScript-safe hook APIs

**Diagram Checklist:**
- [ ] Hook lifecycle for each custom hook
- [ ] State transitions for stateful hooks

**Interview Questions:** 15
**Coding Questions:** 15 (full implementations)

---

## PART VIII — FRONTEND SYSTEM DESIGN (Chapters 31–36)

> **Goal:** Ace the frontend system design interview — the highest-signal round at Staff/Senior level.

### Chapter 31: Frontend System Design Framework
**Pages:** 40–50 · **Reading Time:** 45 min

| # | Subchapter |
|---|-----------|
| 31.1 | How Frontend System Design Differs from Backend |
| 31.2 | The RADIO Framework (Requirements, Architecture, Data, Interface, Optimization) |
| 31.3 | Gathering Requirements — Functional & Non-Functional |
| 31.4 | Component Architecture — Top-Down Design |
| 31.5 | Data Model Design — API Contracts, State Shape |
| 31.6 | API Design — REST vs. GraphQL vs. tRPC |
| 31.7 | State Management at Scale |
| 31.8 | Real-Time Updates — WebSocket, SSE, Polling |
| 31.9 | Offline Support & Service Workers |
| 31.10 | Performance Budgets & Optimization |
| 31.11 | Accessibility & Internationalization |
| 31.12 | Monitoring & Error Tracking |
| 31.13 | Scoring Rubric — What Gets You Hired |
| 31.14 | Cheat Sheet |

**Learning Outcomes:**
- Apply a structured framework to any frontend system design problem
- Design component architectures for complex applications
- Handle real-time, offline, and performance requirements
- Communicate design decisions clearly

**Diagram Checklist:**
- [ ] RADIO framework overview
- [ ] System design template architecture
- [ ] API design comparison (REST vs GraphQL vs tRPC)
- [ ] Real-time communication options decision tree
- [ ] Performance budget visualization

**Interview Questions:** 15
**Coding Questions:** 0

---

### Chapter 32: Design a Social Media Feed (Facebook/Instagram)
**Pages:** 35–45 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 32.1 | Requirements Gathering |
| 32.2 | Component Architecture |
| 32.3 | Feed Rendering — Virtualization & Infinite Scroll |
| 32.4 | Media Handling — Images, Videos, Carousels |
| 32.5 | Interaction System — Likes, Comments, Shares |
| 32.6 | Real-Time Updates — New Posts, Live Reactions |
| 32.7 | Optimistic Updates |
| 32.8 | Accessibility |
| 32.9 | Performance Optimization |
| 32.10 | Complete Architecture Diagram |

**Learning Outcomes:**
- Design a production-grade social media feed
- Handle virtualization, real-time updates, and optimistic UI
- Discuss feed ranking and infinite scroll at scale

**Diagram Checklist:**
- [ ] Feed system architecture
- [ ] Component hierarchy
- [ ] Data flow (API → Store → Virtual List → Rendered Items)
- [ ] Optimistic update flow
- [ ] Intersection observer-based infinite scroll

**Interview Questions:** 10
**Coding Questions:** 2

---

### Chapter 33: Design a Real-Time Chat Application (Slack/WhatsApp)
**Pages:** 35–45 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 33.1 | Requirements Gathering |
| 33.2 | Component Architecture |
| 33.3 | WebSocket Connection Management |
| 33.4 | Message List — Virtualization & Scroll Anchoring |
| 33.5 | Message Input — Rich Text, Mentions, Emoji |
| 33.6 | Typing Indicators & Read Receipts |
| 33.7 | Offline Support & Message Queue |
| 33.8 | Thread & Reply System |
| 33.9 | Search & Navigation |
| 33.10 | Complete Architecture Diagram |

**Learning Outcomes:**
- Design a real-time messaging system frontend
- Handle WebSocket lifecycle and reconnection
- Implement scroll anchoring and virtualization for message lists
- Design offline-first message delivery

**Diagram Checklist:**
- [ ] Chat system architecture
- [ ] WebSocket connection state machine
- [ ] Message delivery lifecycle (send → optimistic → confirm/retry)
- [ ] Scroll anchoring mechanism
- [ ] Offline queue and sync flow

**Interview Questions:** 10
**Coding Questions:** 2

---

### Chapter 34: Design a Collaborative Editor (Google Docs)
**Pages:** 35–45 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 34.1 | Requirements Gathering |
| 34.2 | Component Architecture |
| 34.3 | Content Model — Tree vs. Flat Document |
| 34.4 | Conflict Resolution — OT vs. CRDT |
| 34.5 | Cursor & Selection Synchronization |
| 34.6 | Real-Time Collaboration Protocol |
| 34.7 | Undo/Redo with Collaboration |
| 34.8 | Rich Text Formatting |
| 34.9 | Performance — Large Document Handling |
| 34.10 | Complete Architecture Diagram |

**Learning Outcomes:**
- Design a collaborative editing system
- Explain OT vs. CRDT trade-offs
- Handle cursor synchronization and conflict resolution
- Design undo/redo in a collaborative context

**Diagram Checklist:**
- [ ] Collaborative editor architecture
- [ ] OT vs. CRDT comparison
- [ ] Real-time sync protocol sequence diagram
- [ ] Cursor synchronization flow
- [ ] Document model tree structure

**Interview Questions:** 10
**Coding Questions:** 2

---

### Chapter 35: Design an E-Commerce Platform (Amazon/Shopify)
**Pages:** 35–45 · **Reading Time:** 40 min

| # | Subchapter |
|---|-----------|
| 35.1 | Requirements Gathering |
| 35.2 | Component Architecture |
| 35.3 | Product Listing — Filters, Sort, Faceted Search |
| 35.4 | Product Detail Page — Images, Variants, Reviews |
| 35.5 | Shopping Cart — Client-Side State & Sync |
| 35.6 | Checkout Flow — Multi-Step Form Design |
| 35.7 | Search — Debounce, Autocomplete, Highlighting |
| 35.8 | SEO — SSR/SSG Strategy for Product Pages |
| 35.9 | A/B Testing & Feature Flags |
| 35.10 | Complete Architecture Diagram |

**Learning Outcomes:**
- Design a full e-commerce frontend system
- Handle complex filtering, sorting, and search
- Design a multi-step checkout flow
- Optimize for SEO with proper rendering strategies

**Diagram Checklist:**
- [ ] E-commerce system architecture
- [ ] Product listing filter pipeline
- [ ] Cart state synchronization
- [ ] Checkout flow state machine
- [ ] SEO rendering strategy decision tree

**Interview Questions:** 10
**Coding Questions:** 2

---

### Chapter 36: More System Design Problems
**Pages:** 50–60 · **Reading Time:** 55 min

| # | Subchapter |
|---|-----------|
| 36.1 | Design a Video Streaming Platform (Netflix/YouTube) |
| 36.2 | Design a Dashboard with Real-Time Analytics (Datadog) |
| 36.3 | Design a Design Tool (Figma/Canva) |
| 36.4 | Design a Maps Application (Google Maps) |
| 36.5 | Design a Music Streaming App (Spotify) |
| 36.6 | Design a File Storage System (Google Drive/Dropbox) |
| 36.7 | Design a Calendar Application (Google Calendar) |
| 36.8 | Design a Notification System |

*Each problem includes:*
- Condensed requirements
- High-level architecture
- Key technical challenges
- Discussion points interviewers focus on

**Learning Outcomes:**
- Apply system design framework to any frontend problem
- Identify unique technical challenges per domain
- Discuss trade-offs at Staff engineer level

**Diagram Checklist:**
- [ ] Architecture diagram for each system
- [ ] Key component hierarchies
- [ ] Data flow diagrams

**Interview Questions:** 24 (3 per system)
**Coding Questions:** 0

---

## PART IX — BEHAVIORAL & SOFT SKILLS (Chapters 37–38)

> **Goal:** The technical interview is only half the battle. Behavioral rounds at FAANG are equally weighted.

### Chapter 37: Behavioral Interview for Frontend Engineers
**Pages:** 30–35 · **Reading Time:** 35 min

| # | Subchapter |
|---|-----------|
| 37.1 | STAR Method — Structured Answers |
| 37.2 | Leadership Principles — Amazon, Google, Meta Mapped |
| 37.3 | Frontend-Specific Behavioral Questions (30 questions) |
| 37.4 | "Tell Me About a Time You Optimized Performance" |
| 37.5 | "Tell Me About a Technical Disagreement" |
| 37.6 | "Tell Me About a Project You Led" |
| 37.7 | "How Do You Mentor Junior Engineers?" |
| 37.8 | "How Do You Handle Ambiguous Requirements?" |
| 37.9 | Questions to Ask the Interviewer |
| 37.10 | Cheat Sheet |

**Learning Outcomes:**
- Prepare 10+ STAR stories mapped to common themes
- Answer behavioral questions with frontend-specific examples
- Demonstrate Staff-level thinking in behavioral rounds

**Diagram Checklist:**
- [ ] STAR method template
- [ ] Leadership principles mapping across companies

**Interview Questions:** 30
**Coding Questions:** 0

---

### Chapter 38: Career Growth — Senior to Staff Engineer
**Pages:** 20–25 · **Reading Time:** 25 min

| # | Subchapter |
|---|-----------|
| 38.1 | IC Levels — L5, L6, L7 Across Companies |
| 38.2 | Senior vs. Staff — Expectations Matrix |
| 38.3 | Technical Vision & Architecture Documents |
| 38.4 | Cross-Team Influence & Technical Leadership |
| 38.5 | Owning Frontend Platform & DX |
| 38.6 | Building a Staff Portfolio |
| 38.7 | Negotiation Basics |
| 38.8 | Cheat Sheet |

**Learning Outcomes:**
- Understand leveling expectations across FAANG companies
- Position yourself for Staff-level interviews
- Demonstrate technical leadership in interviews

**Diagram Checklist:**
- [ ] IC levels comparison across companies
- [ ] Staff engineer responsibility areas
- [ ] Technical leadership influence model

**Interview Questions:** 10
**Coding Questions:** 0

---

## APPENDICES

### Appendix A: React API Quick Reference
**Pages:** 10–15

### Appendix B: Next.js API Quick Reference
**Pages:** 10–15

### Appendix C: TypeScript Quick Reference
**Pages:** 8–10

### Appendix D: Browser APIs Every Frontend Engineer Should Know
**Pages:** 10–12

### Appendix E: Company-Specific Interview Formats
**Pages:** 15–20
- Google Frontend Interview Format
- Meta Frontend Interview Format
- Amazon Frontend Interview Format
- Netflix Frontend Interview Format
- Microsoft Frontend Interview Format
- Uber Frontend Interview Format
- Stripe Frontend Interview Format
- Airbnb Frontend Interview Format
- Shopify Frontend Interview Format
- Vercel Frontend Interview Format

### Appendix F: 7-Day Crash Course Condensed Notes
**Pages:** 20–25

### Appendix G: Glossary of Terms
**Pages:** 5–8

---

# 2. Summary Statistics

## Page Estimates by Part

| Part | Title | Chapters | Est. Pages |
|------|-------|----------|------------|
| I | Foundations & Internals | 1–6 | 225–275 |
| II | Hooks Mastery | 7–10 | 165–205 |
| III | Component Patterns & Architecture | 11–14 | 160–190 |
| IV | React 18/19 & Concurrent Features | 15–18 | 155–185 |
| V | Next.js Mastery | 19–24 | 240–295 |
| VI | Testing & Quality | 25–26 | 85–105 |
| VII | Machine Coding Rounds | 27–30 | 170–200 |
| VIII | Frontend System Design | 31–36 | 230–290 |
| IX | Behavioral & Soft Skills | 37–38 | 50–60 |
| — | Appendices | A–G | 78–105 |
| | **TOTAL** | **38 + 7 Appendices** | **~1,558–1,910** |

> **Practical Target:** ~1,400–1,600 pages (optimized with dense formatting, tables, and diagrams)

## Interview & Coding Question Counts

| Part | Interview Q's | Coding Q's |
|------|--------------|------------|
| I. Foundations | 125 | 32 |
| II. Hooks | 95 | 30 |
| III. Patterns | 80 | 20 |
| IV. Concurrent | 80 | 20 |
| V. Next.js | 120 | 26 |
| VI. Testing | 40 | 13 |
| VII. Machine Coding | 69 | 42 |
| VIII. System Design | 79 | 8 |
| IX. Behavioral | 40 | 0 |
| **TOTAL** | **~728** | **~191** |

## Diagram Count

| Part | Estimated Diagrams |
|------|-------------------|
| I. Foundations | 27 |
| II. Hooks | 18 |
| III. Patterns | 16 |
| IV. Concurrent | 21 |
| V. Next.js | 30 |
| VI. Testing | 11 |
| VII. Machine Coding | 12 |
| VIII. System Design | 28 |
| IX. Behavioral | 5 |
| **TOTAL** | **~168 diagrams** |

---

# 3. Machine Coding Chapters Summary

| Chapter | Focus | # Components/Apps |
|---------|-------|-------------------|
| 27 | Strategy & Framework | — |
| 28 | UI Components | 15 components |
| 29 | Applications | 12 applications |
| 30 | Custom Hooks | 15 hooks |
| **TOTAL** | | **42 implementations** |

---

# 4. System Design Chapters Summary

| Chapter | Problem |
|---------|---------|
| 31 | Framework & Methodology |
| 32 | Social Media Feed |
| 33 | Real-Time Chat |
| 34 | Collaborative Editor |
| 35 | E-Commerce Platform |
| 36 | 8 Additional Problems (Video, Dashboard, Design Tool, Maps, Music, Files, Calendar, Notifications) |
| **TOTAL** | **13 system design problems** |

---

# 5. Chapter Dependency Graph

```mermaid
graph TD
    subgraph "PART I: Foundations"
        C1["Ch 1: Fiber"]
        C2["Ch 2: Reconciliation"]
        C3["Ch 3: VDOM & Rendering"]
        C4["Ch 4: Event System"]
        C5["Ch 5: Event Loop"]
        C6["Ch 6: TypeScript"]
    end

    subgraph "PART II: Hooks"
        C7["Ch 7: Core Hooks"]
        C8["Ch 8: Performance Hooks"]
        C9["Ch 9: Advanced Hooks"]
        C10["Ch 10: Custom Hooks"]
    end

    subgraph "PART III: Patterns"
        C11["Ch 11: Component Patterns"]
        C12["Ch 12: State Management"]
        C13["Ch 13: Error Handling"]
        C14["Ch 14: Accessibility"]
    end

    subgraph "PART IV: Concurrent"
        C15["Ch 15: Concurrent React"]
        C16["Ch 16: Suspense"]
        C17["Ch 17: Server Components"]
        C18["Ch 18: React 19"]
    end

    subgraph "PART V: Next.js"
        C19["Ch 19: App Router"]
        C20["Ch 20: Rendering"]
        C21["Ch 21: Caching"]
        C22["Ch 22: Data Fetching"]
        C23["Ch 23: Auth"]
        C24["Ch 24: Performance"]
    end

    subgraph "PART VI: Testing"
        C25["Ch 25: Testing"]
        C26["Ch 26: Profiling"]
    end

    subgraph "PART VII: Machine Coding"
        C27["Ch 27: Strategy"]
        C28["Ch 28: UI Components"]
        C29["Ch 29: Applications"]
        C30["Ch 30: Custom Hooks"]
    end

    subgraph "PART VIII: System Design"
        C31["Ch 31: Framework"]
        C32["Ch 32: Social Feed"]
        C33["Ch 33: Chat"]
        C34["Ch 34: Collab Editor"]
        C35["Ch 35: E-Commerce"]
        C36["Ch 36: More Problems"]
    end

    subgraph "PART IX: Behavioral"
        C37["Ch 37: Behavioral"]
        C38["Ch 38: Career Growth"]
    end

    %% Foundation Dependencies
    C1 --> C2
    C1 --> C3
    C3 --> C4
    C5 --> C1

    %% Hooks depend on Foundations
    C1 --> C7
    C2 --> C7
    C6 --> C7
    C7 --> C8
    C7 --> C9
    C8 --> C10
    C9 --> C10

    %% Patterns depend on Hooks
    C7 --> C11
    C9 --> C12
    C7 --> C13
    C11 --> C14

    %% Concurrent depends on Foundations + Hooks
    C1 --> C15
    C9 --> C15
    C15 --> C16
    C16 --> C17
    C17 --> C18

    %% Next.js depends on Concurrent
    C17 --> C19
    C19 --> C20
    C20 --> C21
    C21 --> C22
    C19 --> C23
    C20 --> C24

    %% Testing depends on everything
    C10 --> C25
    C8 --> C26

    %% Machine Coding depends on Hooks + Patterns
    C10 --> C27
    C11 --> C27
    C27 --> C28
    C27 --> C29
    C10 --> C30

    %% System Design depends on Architecture + Next.js
    C12 --> C31
    C22 --> C31
    C31 --> C32
    C31 --> C33
    C31 --> C34
    C31 --> C35
    C31 --> C36

    %% Behavioral is independent
    C38 --> C37

    style C1 fill:#e74c3c,color:#fff
    style C7 fill:#3498db,color:#fff
    style C15 fill:#9b59b6,color:#fff
    style C19 fill:#2ecc71,color:#fff
    style C31 fill:#f39c12,color:#fff
```

### Reading Order Constraints

| Prerequisite | Must Read Before |
|---|---|
| Ch 1 (Fiber) | Ch 2, 3, 7, 15 |
| Ch 5 (Event Loop) | Ch 1 |
| Ch 7 (Core Hooks) | Ch 8, 9, 11, 13 |
| Ch 8, 9 | Ch 10 |
| Ch 1, 9 | Ch 15 (Concurrent) |
| Ch 15 → 16 → 17 | Ch 18, 19 |
| Ch 19 | Ch 20 → 21 → 22, 23, 24 |
| Ch 10, 11 | Ch 27 (Machine Coding) |
| Ch 12, 22 | Ch 31 (System Design) |
| Ch 6 (TypeScript) | Can be read anytime, recommended before Ch 7 |
| Ch 37, 38 (Behavioral) | Independent — read anytime |

---

# 6. Reading Plans

## 7-Day Intensive Reading Plan

> **Pace:** ~200–230 pages/day · ~6–8 hours/day

| Day | Chapters | Focus | Pages |
|-----|----------|-------|-------|
| **Day 1** | Ch 1–3 | Fiber, Reconciliation, VDOM | ~120–150 |
| **Day 2** | Ch 4–7 | Events, Event Loop, TypeScript, Core Hooks | ~145–175 |
| **Day 3** | Ch 8–12 | Performance Hooks, Advanced Hooks, Custom Hooks, Patterns, State Mgmt | ~215–265 |
| **Day 4** | Ch 13–18 | Error Handling, a11y, Concurrent, Suspense, RSC, React 19 | ~175–210 |
| **Day 5** | Ch 19–24 | Next.js Complete | ~240–295 |
| **Day 6** | Ch 25–30 | Testing, Profiling, Machine Coding | ~255–305 |
| **Day 7** | Ch 31–38 + Appendices | System Design, Behavioral | ~358–460 |

> [!WARNING]
> Day 7 is very heavy. If possible, extend to Day 8 for System Design.

## 14-Day Comfortable Reading Plan

> **Pace:** ~100–120 pages/day · ~3–4 hours/day

| Day | Chapters | Focus |
|-----|----------|-------|
| **Day 1** | Ch 1–2 | Fiber & Reconciliation |
| **Day 2** | Ch 3–4 | VDOM, Events |
| **Day 3** | Ch 5–6 | Event Loop, TypeScript |
| **Day 4** | Ch 7 | Core Hooks (Deep Dive) |
| **Day 5** | Ch 8–9 | Performance & Advanced Hooks |
| **Day 6** | Ch 10–11 | Custom Hooks, Component Patterns |
| **Day 7** | Ch 12–14 | State Management, Errors, a11y |
| **Day 8** | Ch 15–16 | Concurrent React, Suspense |
| **Day 9** | Ch 17–18 | Server Components, React 19 |
| **Day 10** | Ch 19–21 | Next.js Router, Rendering, Caching |
| **Day 11** | Ch 22–24 | Data Fetching, Auth, Performance |
| **Day 12** | Ch 25–26, 27–28 | Testing, Machine Coding (UI) |
| **Day 13** | Ch 29–30, 31 | Machine Coding (Apps/Hooks), System Design Framework |
| **Day 14** | Ch 32–38 + Appendices | System Design Problems, Behavioral |

---

# 7. Revision Strategy

## 3-Day Pre-Interview Revision

| Day | Activity | Time |
|-----|----------|------|
| **Day 1** | Read ALL Cheat Sheets (Ch 1–18) | 3–4 hrs |
| **Day 2** | Read ALL Cheat Sheets (Ch 19–36) + Practice 3 Machine Coding | 4–5 hrs |
| **Day 3** | Do 2 System Design mock + Review STAR Stories + Quick Revision pages | 4–5 hrs |

## Quick Revision Checklist

- [ ] All 38 Quick Revision pages (1 page each = 38 pages total)
- [ ] All 38 Cheat Sheets (1 page each = 38 pages total)
- [ ] All 30-second interview answers (38 topics)
- [ ] 5 STAR stories prepared and rehearsed
- [ ] 3 machine coding components practiced (Autocomplete, Modal, Data Table)
- [ ] 2 system design problems practiced (Feed, Chat)
- [ ] Company-specific format reviewed (from Appendix E)

---

# 8. Interview Preparation Roadmap

```mermaid
gantt
    title Interview Preparation Roadmap (14 Days)
    dateFormat  YYYY-MM-DD
    
    section Phase 1: Foundations
    React Internals (Ch 1-5)    :a1, 2026-01-01, 3d
    TypeScript (Ch 6)           :a2, after a1, 1d
    
    section Phase 2: Core Skills
    Hooks Deep Dive (Ch 7-10)   :b1, after a2, 3d
    Patterns & State (Ch 11-14) :b2, after b1, 2d
    
    section Phase 3: Modern React
    Concurrent & RSC (Ch 15-18) :c1, after b2, 2d
    Next.js (Ch 19-24)          :c2, after c1, 2d
    
    section Phase 4: Interview Prep
    Machine Coding (Ch 27-30)   :d1, after c2, 2d
    System Design (Ch 31-36)    :d2, after d1, 2d
    Behavioral (Ch 37-38)       :d3, after d2, 1d
    
    section Phase 5: Revision
    Cheat Sheets & Mock         :e1, after d3, 1d
```

### Priority Tiers (If Short on Time)

| Priority | Topics | Why |
|----------|--------|-----|
| **P0 — Must Know** | Fiber, Hooks, Component Patterns, State Management, Concurrent React, Server Components, Machine Coding | Asked in 90%+ of interviews |
| **P1 — Should Know** | Reconciliation, TypeScript, Next.js Routing/Rendering/Caching, Testing, System Design | Asked in 60-80% of interviews |
| **P2 — Nice to Know** | Event System, Event Loop, Accessibility, React 19 specifics, Advanced System Design | Differentiates good from great |

---

# 9. Complete Topic Checklist

> Every topic below MUST be covered in the book. This is the master validation checklist.

## React Core

- [ ] JSX compilation (Babel → createElement → Fiber)
- [ ] Fiber architecture (node structure, tree, lanes)
- [ ] Reconciliation algorithm (O(n) heuristic, keys)
- [ ] Virtual DOM (what it is, what it isn't)
- [ ] Rendering pipeline (render → commit → paint)
- [ ] Batching (automatic in React 18)
- [ ] Synthetic events (delegation, propagation)
- [ ] Component lifecycle (mount, update, unmount)
- [ ] Error boundaries
- [ ] Portals
- [ ] Fragments
- [ ] Strict Mode
- [ ] Refs (DOM refs, callback refs, forwarding)
- [ ] Context API (Provider, Consumer, performance)
- [ ] Controlled vs. uncontrolled components
- [ ] Keys (why, how, anti-patterns)
- [ ] Pure Components / React.memo
- [ ] React.lazy and Suspense
- [ ] Code splitting
- [ ] Concurrent rendering
- [ ] Transitions (startTransition, useTransition)
- [ ] Deferred values (useDeferredValue)
- [ ] Server Components
- [ ] Server Actions
- [ ] React Compiler (Forget)

## Hooks

- [ ] useState (internals, lazy init, functional updates)
- [ ] useEffect (lifecycle, cleanup, dependencies)
- [ ] useLayoutEffect (timing, use cases)
- [ ] useRef (DOM, instance variables, previous values)
- [ ] useMemo
- [ ] useCallback
- [ ] useReducer
- [ ] useContext
- [ ] useId
- [ ] useSyncExternalStore
- [ ] useInsertionEffect
- [ ] useTransition
- [ ] useDeferredValue
- [ ] useOptimistic (React 19)
- [ ] useFormStatus (React 19)
- [ ] useActionState (React 19)
- [ ] use (React 19)
- [ ] Custom hooks (design, testing, patterns)
- [ ] Rules of hooks
- [ ] Stale closures

## Patterns

- [ ] Compound components
- [ ] Render props
- [ ] Higher-order components
- [ ] Headless components
- [ ] Polymorphic components
- [ ] Provider pattern
- [ ] Container/Presentation
- [ ] Slot pattern
- [ ] Controlled/Uncontrolled

## State Management

- [ ] Local state
- [ ] Lifted state
- [ ] Context
- [ ] Redux Toolkit
- [ ] Zustand
- [ ] Jotai
- [ ] React Query / TanStack Query
- [ ] URL state
- [ ] Form state (React Hook Form)
- [ ] XState

## Next.js

- [ ] App Router (file conventions, routing)
- [ ] Layouts and Templates
- [ ] Route Groups
- [ ] Dynamic Routes
- [ ] Parallel Routes
- [ ] Intercepting Routes
- [ ] Route Handlers
- [ ] Middleware
- [ ] Static Rendering (SSG)
- [ ] Dynamic Rendering (SSR)
- [ ] Streaming
- [ ] ISR (time-based, on-demand)
- [ ] Partial Prerendering (PPR)
- [ ] Hydration
- [ ] Four caching layers
- [ ] Data fetching patterns
- [ ] Server Actions
- [ ] Authentication
- [ ] next/image
- [ ] next/font
- [ ] next/script
- [ ] Metadata API
- [ ] Edge runtime

## TypeScript

- [ ] Component typing (FC, Props, Children)
- [ ] Hook typing
- [ ] Event typing
- [ ] Generic components
- [ ] Discriminated unions
- [ ] Utility types
- [ ] Conditional types
- [ ] Template literal types
- [ ] `as const`, `satisfies`, `infer`
- [ ] Zod, tRPC integration

## Testing

- [ ] Testing philosophy
- [ ] Vitest / Jest
- [ ] React Testing Library
- [ ] Testing hooks
- [ ] Integration tests
- [ ] E2E (Playwright / Cypress)
- [ ] MSW (API mocking)
- [ ] Snapshot testing
- [ ] Testing Server Components
- [ ] Visual regression
- [ ] Coverage strategy

## Performance

- [ ] Core Web Vitals (LCP, INP, CLS)
- [ ] React Profiler
- [ ] Chrome DevTools Performance tab
- [ ] Lighthouse
- [ ] Virtualization
- [ ] Web Workers
- [ ] Memory leaks
- [ ] Bundle size optimization
- [ ] Tree shaking
- [ ] Network optimization
- [ ] Image optimization
- [ ] Font optimization

## Accessibility

- [ ] ARIA roles, states, properties
- [ ] Keyboard navigation
- [ ] Screen readers
- [ ] Focus management
- [ ] Color contrast
- [ ] Reduced motion
- [ ] Live regions

## System Design

- [ ] RADIO framework
- [ ] Social media feed
- [ ] Real-time chat
- [ ] Collaborative editor
- [ ] E-commerce platform
- [ ] Video streaming
- [ ] Dashboard
- [ ] Design tool
- [ ] Maps application
- [ ] Music streaming
- [ ] File storage
- [ ] Calendar
- [ ] Notification system

## Machine Coding

- [ ] Autocomplete / Typeahead
- [ ] Modal / Dialog
- [ ] Dropdown / Select
- [ ] Data Table
- [ ] Infinite Scroll
- [ ] Tabs
- [ ] Accordion
- [ ] Toast System
- [ ] Carousel
- [ ] File Upload
- [ ] Star Rating
- [ ] Multi-Select
- [ ] Date Picker
- [ ] Tooltip / Popover
- [ ] Tree View
- [ ] 15 custom hook implementations
- [ ] 12 application implementations

## Behavioral

- [ ] STAR method
- [ ] Leadership principles per company
- [ ] 30 frontend-specific behavioral questions
- [ ] IC levels across companies
- [ ] Senior vs. Staff expectations

## Browser & Web

- [ ] Event loop (call stack, microtask, macrotask)
- [ ] requestAnimationFrame
- [ ] requestIdleCallback
- [ ] Memory management & GC
- [ ] Web Workers
- [ ] Service Workers
- [ ] WebSocket
- [ ] Server-Sent Events
- [ ] Intersection Observer
- [ ] Mutation Observer
- [ ] ResizeObserver
- [ ] Performance API

---

# 10. Writing Guidelines for Each Chapter

Every chapter MUST contain:

| Section | Requirement |
|---------|-------------|
| Quick Revision | 1 page max, bulleted summary |
| Core Concept | Interview-focused explanation, no textbook language |
| Internal Working | How it works under the hood with diagrams |
| Interview Explanations | 30-second, 2-minute, 5-minute versions |
| Interview Questions | 15–40 tagged by company |
| Coding Questions | 3–10, categorized by difficulty |
| Common Mistakes | What candidates do wrong |
| Performance | Memory, CPU, rendering implications |
| Production Example | Real app, never Counter App |
| Cheat Sheet | 1-page revision card |

---

# 11. Book Differentiation

What makes this handbook different from every other React resource:

| Feature | This Book | Other Resources |
|---------|-----------|----------------|
| Interview-Optimized | ✅ Every page has interview value | ❌ Tutorial-focused |
| 30s/2m/5m Answers | ✅ For every topic | ❌ Not available |
| Fiber Internals | ✅ Deep with diagrams | ❌ Surface level |
| React 19 | ✅ Complete coverage | ❌ Outdated |
| Machine Coding | ✅ 42 implementations | ❌ 5–10 at best |
| System Design | ✅ 13 problems | ❌ Backend-focused |
| Company-Tagged Q's | ✅ 728 questions | ❌ Generic |
| 168 Diagrams | ✅ Mermaid + illustrations | ❌ Text-heavy |
| 7/14-Day Plans | ✅ Structured roadmap | ❌ No guidance |
| Cheat Sheets | ✅ Every chapter | ❌ Separate resource |

---

> [!IMPORTANT]
> This blueprint is complete. No chapter should be written until this blueprint is reviewed and approved.
> The dependency graph, topic checklist, and diagram checklist serve as the validation framework — every item must be checked off before the book is considered complete.
