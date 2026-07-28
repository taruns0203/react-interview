# Chapter 1
# React Fiber Architecture

**Part I — Foundations & Internals**

---

## 1. Quick Revision — Fiber Ek Page Mein

Agar tumhare paas sirf 2 minute hain interview se pehle, toh yeh padho:

| Concept | Yaad Rakho |
|---------|------------|
| **Fiber kya hai?** | React ka internal rendering engine. React 16 mein aaya. Rendering ko **todne** aur **priority set karne** ki ability deta hai |
| **Kyun aaya?** | Purana Stack Reconciler poora tree ek baar mein process karta tha — UI freeze ho jata tha |
| **Fiber Node** | Ek JS object jo ek unit of work represent karta hai. Har React element ka ek Fiber node hota hai |
| **Double Buffering** | React 2 trees maintain karta hai — `current` (screen pe hai) aur `workInProgress` (ban raha hai) |
| **Work Loop** | Ek ek Fiber node process karta hai. Beech mein ruk sakta hai browser ko time dene ke liye |
| **2 Phases** | **Render Phase** (rok sakta hai) → **Commit Phase** (rokna nahi, seedha DOM update) |
| **Lanes** | Priority system — 31-bit bitmask. Click = high priority, transition = low priority |
| **Time Slicing** | ~5ms kaam karo, browser ko do, phir wapas karo |

> 💡 **Interview Tip:** Jab interviewer pooche "React internally kaise kaam karta hai?" — Fiber se shuru karo. Yeh har modern React feature ki foundation hai.

---

## 2. Kyun Fiber Introduce Hua?

Socho tumhare paas Instagram jaisi app hai.

User scroll kar raha hai feed mein.

Usi time ek nayi story aa rahi hai.

Notification bhi pop ho rahi hai.

Like button bhi press ho raha hai.

**Ab agar React poora screen ek saath update karega — toh kya hoga?**

UI freeze. Scroll rukk jayega. Button respond nahi karega. User ko lagega app hang ho gayi.

**Yahi problem thi React 15 tak.**

React sabkuch ek saath karta tha — bina roke, bina priority set kiye.

Isi problem ko solve karne ke liye **React Fiber** introduce hua.

Fiber ne React ko 3 superpower diye:

1. **Kaam tod sakta hai** — Poora tree ek shot mein nahi, todke process karta hai
2. **Priority set kar sakta hai** — User click pehle, background update baad mein
3. **Kaam cancel kar sakta hai** — Agar beech mein kuch zaroori aaye, toh purana kaam chhod do

---

## 3. Purana React — Stack Reconciler (React ≤ 15)

React 15 tak **Stack Reconciler** use hota tha.

Iska kaam simple tha — component tree ko recursively traverse karo, har component ka output lo, aur DOM update karo.

**Problem?** Yeh **recursive** tha. Matlab ek baar shuru hua toh ruk nahi sakta tha.

```
renderComponent(App)
  → renderComponent(Header)
    → renderComponent(Nav)
      → renderComponent(NavItem) × 20
  → renderComponent(Feed)
    → renderComponent(Post) × 100
      → renderComponent(Comment) × 50
```

Yeh poora call stack ek baar mein process hota tha.

Agar tree mein 5,000 nodes hain — toh **200–500ms tak main thread block** rehta tha.

Browser us time na painting kar sakta tha, na user events handle kar sakta tha.

---

## 4. Stack Reconciler Ki Problems

| Problem | Kya hota tha |
|---------|-------------|
| **Synchronous rendering** | Poora tree ek shot mein — beech mein rokna possible nahi |
| **No priority** | Sabhi updates equal — click bhi, analytics bhi |
| **Main thread block** | 200ms+ rendering → jank, dropped frames |
| **No interruption** | Ek baar shuru toh khatam hone tak nahi rukta |
| **Poor UX** | User ko lagta hai app slow hai ya hang ho gayi |

> 🎯 **Why Interviewers Ask This:**
> Interviewer yeh check karte hain ki tum sirf React use karte ho ya **samajhte** bhi ho. Stack vs Fiber explain karna = Senior level signal.

> 💬 **30 Second Answer:**
> "React 15 tak Stack Reconciler tha jo recursively poora tree process karta tha bina roke. Isse large apps mein UI freeze hota tha. React 16 mein Fiber aaya jo rendering ko interruptible banata hai — kaam chhote chunks mein hota hai aur priority ke hisaab se schedule hota hai."

---

## 5. Fiber Introduction

**React Fiber** = React ka naya **reconciliation engine**.

Simple shabdon mein: **Fiber wo system hai jo decide karta hai ki kya change hua, kya update karna hai, aur kis order mein karna hai.**

Fiber ne rendering ko ek **linked list** mein convert kar diya — jahan har node ek unit of work hai.

Ab React:

- Ek node process karta hai
- Check karta hai — "Browser ko time dena hai kya?"
- Agar haan → ruk jaata hai, browser kaam kare
- Phir wapas aata hai aur agle node se shuru karta hai

**Stack Reconciler vs Fiber — Ek Analogy:**

| Stack Reconciler | Fiber |
|---|---|
| Poori kitaab ek baithak mein padhna | Ek chapter padho, break lo, phir agle chapter |
| Exam ke din raat bhar padhna | Daily 1 ghanta padhai |
| Ek baar shuru toh khatam tak | Beech mein ruk sakta hai |

---

## 6. Fiber Tree

React Fiber tree ek normal tree nahi hai — yeh ek **linked list** hai jahan har node ke paas 3 pointers hote hain:

- **`child`** → Pehla child node
- **`sibling`** → Agle bhai (next sibling)
- **`return`** → Parent node

### Illustration 1

**Title:** React Fiber Tree Structure

**Purpose:** Dikhata hai ki parent, child aur sibling Fiber nodes kaise connected hain.

![React Fiber Tree — Linked List Structure](./images/01-fiber-tree.svg)

**Caption:** Fiber nodes child, sibling aur return pointers se connected hote hain — yeh linked list structure hi Fiber ko pausable banata hai.

**Explanation:**

Dekhke samjho:
- `App` ka **child** → `Header` hai
- `Header` ka **sibling** → `Main` hai
- `Main` ka **sibling** → `Footer` hai
- `Main` ka **child** → `Post #1` hai
- `Post #1` ka **sibling** → `Post #2` hai
- Har node ka **return** apne parent ko point karta hai

Yeh structure isliye zaroori hai kyunki React ab recursion use nahi karta. Yeh ek simple `while` loop chalata hai:

```typescript
let node = root;
while (node !== null) {
  process(node);         // is node pe kaam karo
  if (node.child) { node = node.child; continue; }
  while (node) {
    if (node.sibling) { node = node.sibling; break; }
    node = node.return;  // parent pe jao
  }
}
```

Iska fayda? **Kisi bhi point pe ruk sakta hai** aur wapas aake baaki kaam kar sakta hai.

---

## 7. Fiber Node

Har React element ka ek **Fiber Node** banta hai. Yeh ek JavaScript object hai jismein sab information hoti hai — kya render karna hai, kya change hua, priority kya hai.

### Illustration 2

**Title:** Fiber Node — Important Fields

**Purpose:** Dikhata hai ek Fiber node ke andar kya kya hota hai.

![Fiber Node — Key Fields](./images/02-fiber-node.svg)

```

**Caption:** Ek Fiber node ke andar identity, tree structure, state, effects, priority aur double buffering — sab ek object mein.

**Explanation:**

Saare fields yaad karne ki zaroorat nahi. Interview ke liye yeh yaad rakho:

- **`child` / `sibling` / `return`** → Tree traverse karne ke liye
- **`memoizedState`** → Yahan hooks ki linked list rehti hai
- **`flags`** → DOM mein kya karna hai (add, update, delete)
- **`lanes`** → Priority kya hai
- **`alternate`** → Doosre tree ka mirror node

> 🔥 **FAANG Tip:** Meta interviews mein kaafi baar pucha hai — "Hooks kahan store hote hain?" Answer: `fiber.memoizedState` pe ek linked list mein. Isliye hooks ka order consistent hona chahiye — React hooks ko position se identify karta hai, naam se nahi.

---

## 8. Render Phase

Render Phase wo phase hai jahan React kaam karta hai — components call karta hai, hooks run karta hai, changes figure out karta hai.

**Important:** Is phase mein koi DOM update nahi hota. Sirf plan banta hai.

### Key Points:
- Yeh phase **interruptible** hai — beech mein ruk sakta hai
- `beginWork` → top-down (component call karo, children banao)
- `completeWork` → bottom-up (DOM elements banao, flags bubble karo)
- Sab kuch **workInProgress tree** pe hota hai — screen pe koi effect nahi

### Illustration 3

**Title:** Render Phase — beginWork & completeWork Flow

**Purpose:** Dikhata hai render phase mein React kaise har node ko process karta hai.

![Render Phase — beginWork & completeWork Flow](./images/03-render-phase.svg)

**Caption:** React pehle neeche jaata hai (beginWork) phir upar aata hai (completeWork) — har node pe ek baar.

**Explanation:**

Samjho step by step:

1. `beginWork(App)` — App function call hota hai, children milte hain
2. `beginWork(Header)` — Header function call hota hai
3. `completeWork(Header)` — Header leaf hai (koi child nahi), toh complete ho gaya
4. Header ka sibling `Main` — `beginWork(Main)`
5. Main ka child `Post` — `beginWork(Post)`
6. `completeWork(Post)` — Post complete
7. `completeWork(Main)` — Main complete, flags bubble up
8. Main ka sibling `Footer` — `beginWork(Footer)`
9. `completeWork(Footer)` — Footer complete
10. `completeWork(App)` — Sab kuch complete, render phase khatam

> ⚠️ **Common Mistake:** Bahut log sochte hain "render" ka matlab DOM update hai. **Galat.** Render phase mein sirf component functions call hote hain. DOM mutations commit phase mein hote hain.

---

## 9. Commit Phase

Render phase ke baad aata hai **Commit Phase** — yeh phase **synchronous** hai, beech mein rokna allowed nahi.

Kyun? Kyunki DOM half-updated state mein nahi chhod sakte — user ko inconsistent UI dikhega.

### 3 Sub-Phases:

| Phase | Kya hota hai | Example |
|-------|-------------|---------|
| **beforeMutation** | DOM padhna (read) | `getSnapshotBeforeUpdate` |
| **mutation** | DOM likhna (write) | `appendChild`, `removeChild`, `setAttribute` |
| **layout** | DOM ready, paint pending | `useLayoutEffect`, `componentDidMount` |
| **After paint** | Browser ne paint kar diya | `useEffect` callbacks |

### Illustration 4

**Title:** Commit Phase Timeline

**Purpose:** Dikhata hai commit phase ke sub-phases aur useEffect/useLayoutEffect ka timing.

![Commit Phase Timeline](./images/04-commit-phase.svg)

**Caption:** Commit phase synchronous hai — beforeMutation, mutation, layout ek saath hote hain. useEffect paint ke baad async chalta hai.

> 💬 **2 Minute Answer** (Render vs Commit):
> "React ka rendering 2 phases mein hota hai. **Render phase** mein React component functions call karta hai, hooks run karta hai, aur figure out karta hai ki kya change hua — yeh sab workInProgress tree pe hota hai, DOM pe koi effect nahi. Yeh phase interruptible hai — React beech mein ruk ke browser ko time de sakta hai.
>
> **Commit phase** mein React actually DOM ko touch karta hai — elements add, update ya remove karta hai. Yeh synchronous hai kyunki half-updated DOM user ko inconsistent dikhega. Commit ke 3 sub-phases hain: beforeMutation (DOM read), mutation (DOM write, current pointer swap), aur layout (useLayoutEffect run). useEffect paint ke baad async chalta hai."

---

## 10. Scheduler

React ka apna **Scheduler** hai jo decide karta hai ki kaunsa kaam kab hoga.

Socho aise — React ke paas ek **priority queue** hai:
- Click events → **Turant karo** (SyncLane)
- Normal setState → **Jaldi karo** (DefaultLane)
- startTransition → **Jab time mile** (TransitionLane)
- Offscreen rendering → **Free time mein** (IdleLane)

### Illustration 5

**Title:** React Scheduler — Priority Queue

**Purpose:** Dikhata hai React kaise different updates ko priority ke hisaab se schedule karta hai.

![React Scheduler — Priority Queue](./images/05-scheduler.svg)

**Caption:** React ka scheduler updates ko priority ke hisaab se manage karta hai — user interactions pehle, background work baad mein.

**Explanation:**

Jab bhi koi `setState` call hota hai, React:

1. **Lane assign karta hai** — Event type ke hisaab se priority decide hoti hai
2. **Queue mein daalta hai** — Scheduler apne queue mein daalta hai
3. **Schedule karta hai** — `MessageChannel` ke through next macrotask mein kaam start hota hai
4. **Work loop chalata hai** — 5ms kaam karo, phir browser ko do

### Kaise schedule hota hai?

```typescript
// React MessageChannel use karta hai (NOT requestIdleCallback)
const channel = new MessageChannel();
channel.port1.onmessage = () => {
  const deadline = performance.now() + 5; // 5ms budget
  while (hasWork && performance.now() < deadline) {
    doWork();
  }
  if (hasWork) channel.port2.postMessage(null); // aur kaam hai
};
```

> 🔥 **FAANG Tip:** "React kyun `requestIdleCallback` use nahi karta?"
> 3 reasons: (1) Scroll ke time fire nahi hota, (2) 50ms max timeout hai, (3) Web Workers mein available nahi. React ka apna scheduler `MessageChannel` use karta hai.

---

## 11. Lane Priorities

Lanes React ka modern priority system hai — **31-bit bitmask** jahan har bit ek priority level represent karta hai.

```typescript
const SyncLane            = 0b0000000000000000000000000000010;
const InputContinuousLane = 0b0000000000000000000000000001000;
const DefaultLane         = 0b0000000000000000000000000100000;
const TransitionLane1     = 0b0000000000000000000001000000000;
const IdleLane            = 0b0100000000000000000000000000000;
```

### Illustration 6

**Title:** Lane Priority Bitmask

**Purpose:** Dikhata hai ki Lanes kaise bitmask operations se kaam karti hain.

![Lane Priority Bitmask](./images/06-lane-priorities.svg)

**Caption:** Lanes bitmask hai — har bit ek priority. Bitwise operations se O(1) mein priority check, merge aur remove hota hai.

> 💬 **Staff Engineer Answer:**
> "React ne Lanes isliye introduce kiya kyunki pehle ka expirationTime model ek number tha — usme aap different priorities ko ek saath batch nahi kar sakte the. Lanes bitmask hai — har bit ek priority lane represent karti hai. Isse React multiple updates ko alag alag priorities pe simultaneously process kar sakta hai. For example, ek SyncLane update aur ek TransitionLane update — dono alag se schedule ho sakte hain, aur SyncLane TransitionLane ko interrupt kar sakta hai."

---

## 12. Concurrent Rendering

**Concurrent rendering** ka matlab hai — React **ek saath multiple render attempts** kar sakta hai aur beech mein rok ke zaroori kaam pehle kar sakta hai.

### Purana React vs Concurrent React:

| Feature | React 15 (Stack) | React 18+ (Concurrent) |
|---------|-------------------|----------------------|
| Rendering | Synchronous — ek shot mein | Interruptible — tod ke hota hai |
| Priority | Sab equal | Lanes se priority set |
| User Input | Render khatam hone tak wait | Turant respond |
| Background work | Nahi | `startTransition` se |
| Interruption | Impossible | Built-in |

### Illustration 7

**Title:** Synchronous vs Concurrent Rendering

**Purpose:** Comparison — purana React sab ek saath karta tha, naya React todke karta hai.

![Synchronous vs Concurrent Rendering](./images/07-concurrent-rendering.svg)

**Caption:** Concurrent rendering mein React kaam todke karta hai — har 5ms ke baad browser ko time deta hai. Total kaam same hai, par user ko jank feel nahi hota.

---

## 13. Time Slicing

Time slicing ka matlab — React apna kaam **5ms ke chunks** mein karta hai.

Har chunk ke baad check karta hai: "Browser ko main thread chahiye kya?"

Agar haan → ruk jaata hai, browser events handle kare aur paint kare. Phir wapas aata hai.

**60fps pe har frame = 16.67ms.** React sirf ~5ms leta hai, baaki ~11ms browser ke liye chhod deta hai.

```
|-- React (5ms) --|-- Browser Events (2ms) --|-- Layout (3ms) --|-- Paint (3ms) --|-- Free (3ms) --|
```

### Work Loop Code:

```typescript
// Concurrent work loop — yeh hai asli magic
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) {
    performUnitOfWork(workInProgress);
  }
}

// 5ms budget check
function shouldYield(): boolean {
  return performance.now() >= deadline; // deadline = startTime + 5ms
}
```

> ⚠️ **Common Mistake:** Log sochte hain React `requestIdleCallback` use karta hai. **Nahi.** React apna scheduler `MessageChannel` se implement karta hai.

---

## 14. Interruptible Rendering

Yeh Fiber ki sabse powerful feature hai.

**Scenario socho:**

User Instagram mein search type kar raha hai: "S" → "SP" → "SPO" → "SPOT" → "SPOTI" → "SPOTIFY"

Har keystroke pe:
1. **Input update** → High priority (SyncLane) → Turant dikhao
2. **Search results** → Low priority (TransitionLane) → Background mein karo

Ab jab user "SP" type karta hai aur React "S" ke results render kar raha hai:

→ React **"S" ka render cancel** kar deta hai
→ Input "SP" turant dikhata hai
→ "SP" ke results ka naya render shuru karta hai

```tsx
function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e) => {
    setQuery(e.target.value);          // 🔴 Sync — input turant update
    startTransition(() => {
      setResults(search(e.target.value)); // 🟢 Transition — background mein
    });
  };

  return (
    <>
      <input value={query} onChange={handleChange} />
      {isPending && <Spinner />}
      <ResultList results={results} />
    </>
  );
}
```

> 🎯 **Why Interviewers Ask This:** Yeh directly `useTransition` aur `useDeferredValue` se juda hai. Agar tum Fiber level pe explain kar sako — Staff level signal hai.

---

## 15. Real Production Example — Instagram Feed

### Problem

Instagram feed mein hazaaron posts, stories, reels hain. User scroll kar raha hai, story aa rahi hai, notification pop ho rahi hai, like animation chal rahi hai — sab ek saath.

Purane React mein yeh sab ek saath process hota — result? **Scroll jank, dropped frames, slow interactions.**

### Illustration 8

**Title:** Instagram Feed — Concurrent React Architecture

**Purpose:** Dikhata hai ki real production app mein Fiber kaise different priorities ko handle karta hai.

![Instagram Feed — Fiber Priority Architecture](./images/08-instagram-feed.svg)

**Caption:** Instagram feed mein Fiber har action ko uski priority ke hisaab se handle karta hai — like turant, feed scroll background mein.

### Solution Architecture

```tsx
function InstagramFeed() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [isPending, startTransition] = useTransition();

  // Scroll pe naye posts — low priority
  const loadMore = () => {
    startTransition(() => {
      setPosts(prev => [...prev, ...fetchMorePosts()]);
    });
  };

  // Like button — high priority (default setState = SyncLane)
  const handleLike = (postId: string) => {
    setPosts(prev =>
      prev.map(p => p.id === postId ? { ...p, liked: !p.liked } : p)
    );
  };

  return (
    <div onScroll={handleScroll}>
      <StoryTray />
      {posts.map(post => (
        <PostCard key={post.id} post={post} onLike={handleLike} />
      ))}
      {isPending && <LoadingSpinner />}
    </div>
  );
}
```

---

## 16. Performance

| Aspect | Impact |
|--------|--------|
| **Memory** | 2 Fiber trees = ~2× metadata memory (DOM nodes same rehte hain). `alternate` reuse se mitigate hota hai |
| **CPU** | 5ms chunks mein overhead (~0.1ms per yield). But bailout optimization se zyada tree skip hota hai |
| **Rendering** | 10,000 components ka initial mount = ~100-300ms. Single state change with bailouts = ~1-5ms |
| **Bundle Size** | Fiber reconciler ~42KB gzipped (react-dom mein included) |

---

## 17. Memory Usage

React Fiber mein memory yahan use hoti hai:

1. **Fiber Nodes** — Har element ka ek node (~36 properties per node)
2. **Double Buffering** — 2 trees (current + WIP) = ~2× nodes
3. **Hooks Linked List** — Har hook = ek linked list node on `memoizedState`
4. **Effect List** — Cleanup functions aur dependencies store hoti hain
5. **Update Queue** — Pending state updates ka queue

> ⚠️ **Common Mistake:** Log sochte hain React har render mein nayi tree banata hai. **Nahi.** `alternate` pointer se purane nodes recycle hote hain. Bahut kam nayi memory allocate hoti hai.

---

## 18. Tradeoffs

| Benefit | Cost |
|---------|------|
| Interruptible rendering | ~2× memory for double buffering |
| Priority-based updates | Scheduler complexity |
| Time slicing | Small overhead per yield (~0.1ms) |
| Concurrent features | Mental model complexity for developers |
| Better UX | More code in React internals (~42KB) |

> 💬 **30 Second Answer** (Tradeoffs):
> "Fiber ka main tradeoff hai memory vs responsiveness. Double buffering mein 2 trees maintain honi hain toh memory zyada lagti hai. Time slicing mein har 5ms pe yield karne ka overhead hai. Par benefit yeh hai ki user ko kabhi jank feel nahi hota — interactions always responsive rehte hain. Yeh tradeoff almost har case mein worth it hai."

---

## 19. Interview Questions

### 🔥 Q1: React Fiber kya hai aur kyun introduce hua?
**Company:** Meta, Google, Netflix

> **Answer:** Fiber React ka reconciliation engine hai (React 16 se). Purana Stack Reconciler synchronously poora tree process karta tha — large apps mein UI freeze hota tha. Fiber ne rendering ko interruptible bana diya — kaam 5ms chunks mein hota hai, priority set hoti hai, aur zaroori updates pehle process hote hain.

### 🔥 Q2: Double buffering kya hai React mein?
**Company:** Meta, Stripe

> React 2 Fiber trees maintain karta hai — `current` (screen pe) aur `workInProgress` (ban raha hai). Render phase mein sab kuch WIP tree pe hota hai. Commit mein `FiberRoot.current` swap hota hai. Agar render interrupt ho — WIP discard, current safe. User ko kabhi half-updated state nahi dikhta.

### Q3: Render phase aur commit phase mein kya farak hai?
**Company:** Meta, Google, Amazon

> **Render:** Interruptible. Component functions call, hooks run, changes figure out. DOM touch nahi karta. WIP tree pe hota hai.
> **Commit:** Synchronous. DOM mutations — appendChild, removeChild, setAttribute. 3 sub-phases: beforeMutation, mutation, layout.

### Q4: React `requestIdleCallback` kyun use nahi karta?
**Company:** Google, Amazon

> 3 reasons: (1) Scroll ke time fire nahi hota — unreliable, (2) Max 50ms timeout — bohot lamba, (3) Web Workers mein available nahi. React apna scheduler `MessageChannel` se banaya hai.

### Q5: `beginWork` aur `completeWork` kya karte hain?
**Company:** Meta

> `beginWork` top-down process karta hai — component function call, hooks run, child Fibers create. Bail out kar sakta hai agar props same hain. `completeWork` bottom-up — DOM elements create, props diff, effect flags bubble up `subtreeFlags` mein.

### 🔥 Q6: Hooks kahan store hote hain?
**Company:** Meta, Google

> `fiber.memoizedState` pe ek linked list mein. Har hook ek node hai. Position se identify hote hain, naam se nahi — isliye hooks ka order consistent hona chahiye (Rules of Hooks).

### Q7: Lanes kya hain aur expirationTime se better kyun hain?
**Company:** Meta, Netflix

> Lanes 31-bit bitmask hai. expirationTime ek single number tha — different priorities ko batch nahi kar sakte the. Lanes mein bitwise operations se O(1) mein priority check, merge, remove hota hai. Multiple priority levels simultaneously handle ho sakte hain.

### Q8: `setState` call karne pe internally kya hota hai?
**Company:** Google, Meta, Amazon

> (1) Update object create hota hai with Lane, (2) Fiber ke `updateQueue` mein enqueue, (3) `scheduleUpdateOnFiber` call hota hai, (4) Scheduler priority assign karta hai, (5) Work loop mein `beginWork` update process karta hai, (6) Reconciliation se effect flags set, (7) Commit phase mein DOM update.

### 🔥 Q9: React.memo Fiber ke bailout mechanism se kaise interact karta hai?
**Company:** Meta, Netflix

> Without `React.memo` — bailout sirf referential equality pe (`oldProps === newProps`). Parent re-render mein naye prop objects bante hain, toh children always re-render. `React.memo` shallow comparison add karta hai — har prop value individually compare hoti hai (`Object.is`). Sab equal hain toh Fiber bail out karta hai.

### Q10: Concurrent render interrupt hone pe kya hota hai?
**Company:** Meta, Vercel

> WIP tree discard ho jata hai. Current tree (screen pe) untouched rehta hai. Higher priority update ke liye naya WIP tree shuru hota hai. Commit hone ke baad interrupted kaam restart ho sakta hai agar abhi bhi relevant hai. User ko koi inconsistency nahi dikhti.

---

## 20. Coding Questions

### Problem 1: Fiber Tree Traversal
**Difficulty:** Medium

Fiber tree traversal implement karo — `beginWork` (top-down) aur `completeWork` (bottom-up) order mein.

**Hint:** `child` → aage jao, `sibling` → next pe jao, `return` → upar jao.

```typescript
interface SimpleFiber {
  tag: string;
  child: SimpleFiber | null;
  sibling: SimpleFiber | null;
  return: SimpleFiber | null;
}

function traverseFiber(root: SimpleFiber): void {
  let node: SimpleFiber | null = root;

  while (true) {
    console.log(`beginWork: ${node.tag}`);

    if (node.child) {
      node = node.child;
      continue;
    }

    while (true) {
      console.log(`completeWork: ${node.tag}`);
      if (node === root) return;
      if (node.sibling) {
        node = node.sibling;
        break;
      }
      node = node.return!;
    }
  }
}
```

**Complexity:** O(n) time, O(1) extra space
**Follow-up:** `shouldYield()` add karke interruptible banao.

---

### Problem 2: Priority Queue Scheduler
**Difficulty:** Hard

Simple scheduler banao jo tasks ko priority ke hisaab se execute kare. Higher priority tasks pehle run hone chahiye.

**Hint:** Min-heap ya sorted array use karo.

```typescript
type Priority = 1 | 2 | 3 | 4; // 1 = highest

interface Task {
  id: string;
  priority: Priority;
  callback: () => void;
}

class SimpleScheduler {
  private queue: Task[] = [];

  schedule(task: Task): void {
    this.queue.push(task);
    this.queue.sort((a, b) => a.priority - b.priority);
  }

  flush(): void {
    while (this.queue.length > 0) {
      const task = this.queue.shift()!;
      task.callback();
    }
  }
}

// Usage
const scheduler = new SimpleScheduler();
scheduler.schedule({ id: 'analytics', priority: 4, callback: () => console.log('Analytics') });
scheduler.schedule({ id: 'click', priority: 1, callback: () => console.log('Click handler') });
scheduler.schedule({ id: 'transition', priority: 3, callback: () => console.log('Transition') });
scheduler.schedule({ id: 'setState', priority: 2, callback: () => console.log('setState') });

scheduler.flush();
// Output: Click handler → setState → Transition → Analytics
```

**Complexity:** O(n log n) per schedule, O(n) flush
**Follow-up:** Time slicing add karo — 5ms ke baad yield karo.

---

### Problem 3: Time Slicing Simulator
**Difficulty:** Hard

Time slicing simulate karo — 5ms ke chunks mein kaam karo, beech mein yield karo.

```typescript
function workLoopWithTimeSlicing(tasks: (() => void)[], budgetMs: number = 5): void {
  let index = 0;

  function processChunk() {
    const deadline = performance.now() + budgetMs;

    while (index < tasks.length && performance.now() < deadline) {
      tasks[index]();
      index++;
    }

    if (index < tasks.length) {
      console.log(`Yielded after ${index} tasks. Resuming...`);
      // MessageChannel se next macrotask mein resume
      const channel = new MessageChannel();
      channel.port1.onmessage = processChunk;
      channel.port2.postMessage(null);
    } else {
      console.log('All tasks complete!');
    }
  }

  processChunk();
}
```

**Complexity:** O(n) total, O(budget) per chunk
**Follow-up:** Priority interruption add karo — high priority task aaye toh current chunk cancel karo.

---

### Problem 4: Predict Re-render Behavior
**Difficulty:** Medium

Batao kaunse components re-render honge jab `setCount` call hoga:

```tsx
function Parent() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <MemoHeader />                    {/* React.memo wrapped */}
      <Counter count={count} />         {/* count prop change hoga */}
      <MemoFooter />                    {/* React.memo wrapped */}
      <Sidebar />                       {/* Not memoized */}
    </div>
  );
}
```

**Answer:**
- `Parent` → ✅ Re-render (state change)
- `MemoHeader` → ❌ Skip (React.memo, no props)
- `Counter` → ✅ Re-render (count prop changed)
- `MemoFooter` → ❌ Skip (React.memo, no props)
- `Sidebar` → ✅ Re-render (NOT memoized, new JSX reference)

**Follow-up:** Sidebar ko bina React.memo ke kaise optimize karoge? (Answer: children pattern ya state neeche le jao)

---

### Problem 5: Lane Bitmask Operations
**Difficulty:** Easy

Lane operations implement karo:

```typescript
const SyncLane       = 0b0000010;
const DefaultLane    = 0b0000100;
const TransitionLane = 0b0001000;
const IdleLane       = 0b0010000;

// Check: kya SyncLane present hai?
function includesSyncLane(lanes: number): boolean {
  return (lanes & SyncLane) !== 0;
}

// Merge: do lanes combine karo
function mergeLanes(a: number, b: number): number {
  return a | b;
}

// Remove: ek lane hatao
function removeLane(lanes: number, lane: number): number {
  return lanes & ~lane;
}

// Highest priority lane nikalo
function getHighestPriorityLane(lanes: number): number {
  return lanes & -lanes; // lowest set bit = highest priority
}
```

**Follow-up:** Explain karo `lanes & -lanes` kaise kaam karta hai.

---

### Problem 6–10: Quick Problems

| # | Problem | Difficulty |
|---|---------|-----------|
| 6 | `useEffect` aur `useLayoutEffect` ka timing difference demonstrate karo with DOM measurement | Medium |
| 7 | Stale closure bug create karo aur fix karo | Medium |
| 8 | Interruptible rendering simulate karo — high priority update low priority ko cancel kare | Hard |
| 9 | `React.memo` custom comparator implement karo deep comparison ke saath | Medium |
| 10 | Double buffering simulate karo — 2 objects alternate karke use karo bina GC pressure ke | Hard |

---

## 21. Common Mistakes

| ❌ Galti | 🔍 Interviewer kaise pakadta hai | ✅ Sahi samjho |
|---------|--------------------------------|----------------|
| "Fiber Virtual DOM hai" | Concept vs implementation confuse | Fiber engine hai, VDOM concept hai |
| "React `requestIdleCallback` use karta hai" | Outdated knowledge | `MessageChannel` use hota hai |
| "Har re-render mein DOM update hota hai" | Fundamental misunderstanding | Re-render = function call + diff. DOM sirf commit mein |
| "Fiber React ko fast banata hai" | Imprecise | Fiber React ko **responsive** banata hai. Total kaam same hai |
| "Commit phase interrupt ho sakta hai" | Critical error | Sirf render phase interruptible hai |
| "setState async hai" | Misleading | Batched aur scheduled hai, truly async nahi. Promise return nahi karta |
| "Har render mein nayi Fiber tree banti hai" | Memory misconception | `alternate` se nodes recycle hote hain |
| "Concurrent mode opt-in hai" | React 18 se default hai | Specific features (`useTransition`, Suspense) ek `createRoot` se enable |

---

## 22. Cheat Sheet

```
┌───────────────────────────────────────────────────────────────┐
│                   REACT FIBER CHEAT SHEET                     │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  FIBER = Linked list of work units (ek element = ek node)     │
│                                                               │
│  POINTERS: child → sibling → return (parent)                  │
│  TRAVERSAL: depth-first, iterative (recursive NAHI)           │
│                                                               │
│  DOUBLE BUFFERING:                                            │
│    current (screen pe) ←alternate→ workInProgress (ban raha)  │
│    Commit pe swap. Interrupt pe discard.                       │
│                                                               │
│  PHASES:                                                      │
│    Render (INTERRUPTIBLE)                                     │
│      beginWork: top-down → component call, hooks run          │
│      completeWork: bottom-up → DOM create, flags bubble       │
│    Commit (SYNCHRONOUS)                                       │
│      beforeMutation → mutation → layout                       │
│      useEffect paint ke BAAD (async)                          │
│      useLayoutEffect paint se PEHLE (sync)                    │
│                                                               │
│  LANES (Priority):                                            │
│    SyncLane     → click, input, flushSync                     │
│    DefaultLane  → normal setState                             │
│    Transition   → startTransition                             │
│    IdleLane     → offscreen                                   │
│                                                               │
│  TIME SLICING: 5ms kaam → yield → browser paint → wapas      │
│  SCHEDULING: MessageChannel (NOT requestIdleCallback)         │
│                                                               │
│  BAILOUT:                                                     │
│    oldProps === newProps (referential equality)                │
│    + No pending state updates                                 │
│    + React.memo = shallow prop comparison                     │
│                                                               │
│  KEY FIELDS: memoizedState (hooks), flags (effects),          │
│              lanes (priority), alternate (other tree)          │
│                                                               │
│  YAAD RAKHO:                                                  │
│    • "Render" ≠ DOM update                                    │
│    • Commit phase CANNOT be interrupted                       │
│    • Fiber nodes recycle hote hain (alternate se)             │
│    • Total kaam same — sirf responsive hota hai               │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

---

## 23. Flash Cards

| Front (Question) | Back (Answer) |
|---|---|
| Fiber kya hai? | React ka reconciliation engine (React 16+) jo rendering ko interruptible banata hai |
| Stack Reconciler ki problem? | Synchronous — poora tree ek shot mein, main thread block |
| Double buffering kya hai? | 2 trees: current (screen) + WIP (building). Commit pe swap |
| Render phase interrupt ho sakta hai? | ✅ Haan — `shouldYield()` check karta hai har node pe |
| Commit phase interrupt ho sakta hai? | ❌ Nahi — always synchronous |
| Hooks kahan store hote hain? | `fiber.memoizedState` pe linked list mein |
| Rules of Hooks kyun hai? | Kyunki hooks position se identify hote hain, naam se nahi |
| React kaunsa scheduling API use karta hai? | `MessageChannel` (NOT `requestIdleCallback`) |
| Time slicing budget kitna hai? | ~5ms per chunk |
| Lanes kya hain? | 31-bit bitmask priority system. SyncLane = highest, IdleLane = lowest |
| `beginWork` kya karta hai? | Top-down: component call, hooks run, children create |
| `completeWork` kya karta hai? | Bottom-up: DOM create, props diff, flags bubble |
| `useEffect` kab chalta hai? | Browser paint ke BAAD (async) |
| `useLayoutEffect` kab chalta hai? | DOM mutation ke baad, paint se PEHLE (sync) |
| Bailout kab hota hai? | `oldProps === newProps` + no pending updates |
| `React.memo` kya add karta hai? | Shallow prop comparison for bailout |
| `alternate` kya hai? | Current ↔ WIP fiber ka link. Node recycle ke liye |
| WIP tree interrupt ho toh kya hota hai? | Discard. Current tree safe. Naya WIP shuru |
| `subtreeFlags` kya hai? | Children ke flags ka OR. Commit mein subtree skip ke liye |
| Concurrent rendering default hai? | React 18+ mein `createRoot` se haan |

---

## 24. MCQs

### MCQ 1
**React Fiber ne Stack Reconciler ko replace kiya kyunki:**

A) Stack Reconciler slow tha
B) Stack Reconciler synchronous tha — interruptible nahi tha ✅
C) Stack Reconciler mein bugs the
D) Stack Reconciler TypeScript support nahi karta tha

---

### MCQ 2
**React scheduling ke liye kaunsa browser API use karta hai?**

A) `requestIdleCallback`
B) `requestAnimationFrame`
C) `MessageChannel` ✅
D) `setTimeout(fn, 0)`

---

### MCQ 3
**Fiber mein hooks kahan store hote hain?**

A) `fiber.state`
B) `fiber.hooks`
C) `fiber.memoizedState` (linked list) ✅
D) Global variable mein

---

### MCQ 4
**Commit phase mein kaunsa sub-phase mein actual DOM mutations hote hain?**

A) `beforeMutation`
B) `mutation` ✅
C) `layout`
D) `passive`

---

### MCQ 5
**`useLayoutEffect` kab run hota hai?**

A) Render phase mein
B) DOM mutation ke baad, browser paint se pehle ✅
C) Browser paint ke baad
D) Component mount se pehle

---

### MCQ 6
**React mein Lanes kya hain?**

A) CSS layout system
B) 31-bit bitmask priority system ✅
C) Routing pattern
D) State management approach

---

### MCQ 7
**Time slicing mein React ka per-chunk budget kitna hai?**

A) 1ms
B) 5ms ✅
C) 16ms
D) 50ms

---

### MCQ 8
**Concurrent render interrupt hone pe kya hota hai?**

A) DOM mein partial changes dikhte hain
B) Application crash hoti hai
C) WIP tree discard, current tree untouched ✅
D) React error boundary trigger hota hai

---

### MCQ 9
**`React.memo` Fiber ke bailout mechanism mein kya add karta hai?**

A) Deep prop comparison
B) Shallow prop comparison ✅
C) Reference comparison (already default)
D) Memoized rendering

---

### MCQ 10
**Fiber tree mein traversal kaise hota hai?**

A) Recursive function calls
B) `child → sibling → return` linked list traversal ✅
C) BFS using queue
D) Random access array

---

**Chapter 1 Completed.**
