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

<!-- SVG source: images/02-fiber-node.svg -->
<svg viewBox="0 0 750 620" xmlns="http://www.w3.org/2000/svg" font-family="Inter, system-ui, -apple-system, sans-serif">
  <defs>
    <filter id="shadow2" x="-2%" y="-2%" width="104%" height="108%">
      <feDropShadow dx="0" dy="2" stdDeviation="5" flood-color="#000" flood-opacity="0.08"/>
    </filter>
  </defs>

  <rect width="750" height="620" fill="#ffffff" rx="12"/>

  <!-- Title -->
  <text x="375" y="36" text-anchor="middle" font-size="18" font-weight="700" fill="#1e293b">Fiber Node — Key Fields</text>

  <!-- Main Card -->
  <rect x="60" y="55" width="630" height="540" rx="16" fill="#f8fafc" stroke="#e2e8f0" stroke-width="1.5" filter="url(#shadow2)"/>

  <!-- Section 1: Identity -->
  <rect x="80" y="70" width="590" height="25" rx="6" fill="#6366f1"/>
  <text x="90" y="87" font-size="13" font-weight="700" fill="#fff">🏷️ IDENTITY</text>

  <text x="100" y="115" font-size="13" fill="#334155" font-weight="600">tag</text>
  <text x="230" y="115" font-size="13" fill="#64748b">FunctionComponent (0), HostComponent (5), etc.</text>
  <text x="100" y="138" font-size="13" fill="#334155" font-weight="600">type</text>
  <text x="230" y="138" font-size="13" fill="#64748b">'div', 'span', App, Header (function ya string)</text>
  <text x="100" y="161" font-size="13" fill="#334155" font-weight="600">key</text>
  <text x="230" y="161" font-size="13" fill="#64748b">Reconciliation key — list items ke liye</text>

  <!-- Section 2: Tree Pointers -->
  <rect x="80" y="180" width="590" height="25" rx="6" fill="#3b82f6"/>
  <text x="90" y="197" font-size="13" font-weight="700" fill="#fff">🌲 TREE POINTERS</text>

  <text x="100" y="225" font-size="13" fill="#334155" font-weight="600">child</text>
  <text x="230" y="225" font-size="13" fill="#64748b">Pehla child fiber</text>
  <text x="100" y="248" font-size="13" fill="#334155" font-weight="600">sibling</text>
  <text x="230" y="248" font-size="13" fill="#64748b">Next sibling fiber</text>
  <text x="100" y="271" font-size="13" fill="#334155" font-weight="600">return</text>
  <text x="230" y="271" font-size="13" fill="#64748b">Parent fiber</text>

  <!-- Section 3: State & Props -->
  <rect x="80" y="290" width="590" height="25" rx="6" fill="#10b981"/>
  <text x="90" y="307" font-size="13" font-weight="700" fill="#fff">📦 STATE &amp; PROPS</text>

  <text x="100" y="335" font-size="13" fill="#334155" font-weight="600">memoizedState</text>
  <text x="230" y="335" font-size="13" fill="#64748b">Hooks ki linked list (useState, useEffect, etc.)</text>
  <text x="100" y="358" font-size="13" fill="#334155" font-weight="600">memoizedProps</text>
  <text x="230" y="358" font-size="13" fill="#64748b">Last render mein use hue props</text>
  <text x="100" y="381" font-size="13" fill="#334155" font-weight="600">pendingProps</text>
  <text x="230" y="381" font-size="13" fill="#64748b">Naye aaye props</text>

  <!-- Section 4: Effects & Priority -->
  <rect x="80" y="400" width="590" height="25" rx="6" fill="#f59e0b"/>
  <text x="90" y="417" font-size="13" font-weight="700" fill="#fff">⚡ EFFECTS &amp; PRIORITY</text>

  <text x="100" y="445" font-size="13" fill="#334155" font-weight="600">flags</text>
  <text x="230" y="445" font-size="13" fill="#64748b">Placement | Update | Deletion (bitmask)</text>
  <text x="100" y="468" font-size="13" fill="#334155" font-weight="600">subtreeFlags</text>
  <text x="230" y="468" font-size="13" fill="#64748b">Children ke flags ka total — fast skip ke liye</text>
  <text x="100" y="491" font-size="13" fill="#334155" font-weight="600">lanes</text>
  <text x="230" y="491" font-size="13" fill="#64748b">Priority bitmask — SyncLane, TransitionLane, etc.</text>

  <!-- Section 5: Double Buffering -->
  <rect x="80" y="510" width="590" height="25" rx="6" fill="#ec4899"/>
  <text x="90" y="527" font-size="13" font-weight="700" fill="#fff">🔄 DOUBLE BUFFERING</text>

  <text x="100" y="555" font-size="13" fill="#334155" font-weight="600">alternate</text>
  <text x="230" y="555" font-size="13" fill="#64748b">Doosre tree ka corresponding fiber (current ↔ WIP)</text>
  <text x="100" y="578" font-size="13" fill="#334155" font-weight="600">stateNode</text>
  <text x="230" y="578" font-size="13" fill="#64748b">Actual DOM node ya class instance</text>
</svg>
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

```svg
<svg viewBox="0 0 820 560" xmlns="http://www.w3.org/2000/svg" font-family="Inter, system-ui, -apple-system, sans-serif">
  <defs>
    <filter id="shadow3" x="-3%" y="-3%" width="106%" height="112%">
      <feDropShadow dx="0" dy="2" stdDeviation="4" flood-color="#000" flood-opacity="0.08"/>
    </filter>
    <marker id="arr3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#6366f1"/>
    </marker>
    <marker id="arr3g" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#10b981"/>
    </marker>
  </defs>

  <rect width="820" height="560" fill="#fff" rx="12"/>

  <!-- Title -->
  <text x="410" y="34" text-anchor="middle" font-size="18" font-weight="700" fill="#1e293b">Render Phase — beginWork ↓ &amp; completeWork ↑</text>

  <!-- Step boxes -->
  <!-- beginWork steps (going down - blue) -->
  <rect x="30" y="60" width="220" height="42" rx="10" fill="#6366f1" filter="url(#shadow3)"/>
  <text x="140" y="86" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">① beginWork(App)</text>

  <rect x="80" y="130" width="220" height="42" rx="10" fill="#818cf8" filter="url(#shadow3)"/>
  <text x="190" y="156" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">② beginWork(Header)</text>

  <rect x="80" y="210" width="220" height="42" rx="10" fill="#818cf8" filter="url(#shadow3)"/>
  <text x="190" y="236" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">④ beginWork(Main)</text>

  <rect x="130" y="280" width="220" height="42" rx="10" fill="#a5b4fc" filter="url(#shadow3)"/>
  <text x="240" y="306" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">⑤ beginWork(Post)</text>

  <rect x="80" y="370" width="220" height="42" rx="10" fill="#818cf8" filter="url(#shadow3)"/>
  <text x="190" y="396" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">⑧ beginWork(Footer)</text>

  <!-- completeWork steps (going up - green) -->
  <rect x="490" y="130" width="250" height="42" rx="10" fill="#10b981" filter="url(#shadow3)"/>
  <text x="615" y="156" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">③ completeWork(Header)</text>

  <rect x="520" y="280" width="250" height="42" rx="10" fill="#34d399" filter="url(#shadow3)"/>
  <text x="645" y="306" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">⑥ completeWork(Post)</text>

  <rect x="490" y="210" width="250" height="42" rx="10" fill="#10b981" filter="url(#shadow3)"/>
  <text x="615" y="236" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">⑦ completeWork(Main)</text>

  <rect x="490" y="370" width="250" height="42" rx="10" fill="#10b981" filter="url(#shadow3)"/>
  <text x="615" y="396" text-anchor="middle" font-size="13" font-weight="600" fill="#fff">⑨ completeWork(Footer)</text>

  <rect x="340" y="450" width="250" height="42" rx="10" fill="#059669" filter="url(#shadow3)"/>
  <text x="465" y="476" text-anchor="middle" font-size="13" font-weight="700" fill="#fff">⑩ completeWork(App)</text>

  <!-- Arrows -->
  <line x1="140" y1="102" x2="190" y2="126" stroke="#6366f1" stroke-width="2" marker-end="url(#arr3)"/>
  <line x1="300" y1="151" x2="486" y2="151" stroke="#10b981" stroke-width="2" marker-end="url(#arr3g)"/>
  <line x1="190" y1="172" x2="190" y2="206" stroke="#6366f1" stroke-width="2" marker-end="url(#arr3)"/>
  <line x1="190" y1="252" x2="240" y2="276" stroke="#6366f1" stroke-width="2" marker-end="url(#arr3)"/>
  <line x1="350" y1="301" x2="516" y2="301" stroke="#10b981" stroke-width="2" marker-end="url(#arr3g)"/>
  <line x1="615" y1="276" x2="615" y2="256" stroke="#10b981" stroke-width="2" marker-end="url(#arr3g)"/>
  <line x1="190" y1="252" x2="190" y2="366" stroke="#6366f1" stroke-width="2" stroke-dasharray="5,5"/>
  <line x1="300" y1="391" x2="486" y2="391" stroke="#10b981" stroke-width="2" marker-end="url(#arr3g)"/>
  <line x1="465" y1="450" x2="465" y2="416" stroke="#10b981" stroke-width="1.5" stroke-dasharray="4,4"/>

  <!-- Labels -->
  <rect x="30" y="500" width="760" height="46" rx="10" fill="#f1f5f9" stroke="#e2e8f0"/>
  <rect x="50" y="513" width="18" height="18" rx="4" fill="#6366f1"/>
  <text x="78" y="527" font-size="12" fill="#475569">beginWork — Top Down (component call, hooks run)</text>
  <rect x="400" y="513" width="18" height="18" rx="4" fill="#10b981"/>
  <text x="428" y="527" font-size="12" fill="#475569">completeWork — Bottom Up (DOM create, flags bubble)</text>
</svg>
```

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

```svg
<svg viewBox="0 0 800 340" xmlns="http://www.w3.org/2000/svg" font-family="Inter, system-ui, -apple-system, sans-serif">
  <defs>
    <filter id="shadow4" x="-2%" y="-4%" width="104%" height="116%">
      <feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#000" flood-opacity="0.07"/>
    </filter>
  </defs>

  <rect width="800" height="340" fill="#fff" rx="12"/>

  <!-- Title -->
  <text x="400" y="30" text-anchor="middle" font-size="17" font-weight="700" fill="#1e293b">Commit Phase Timeline</text>

  <!-- Timeline line -->
  <line x1="60" y1="80" x2="740" y2="80" stroke="#cbd5e1" stroke-width="3" stroke-linecap="round"/>

  <!-- Phase 1: beforeMutation -->
  <rect x="60" y="55" width="150" height="50" rx="10" fill="#f59e0b" filter="url(#shadow4)"/>
  <text x="135" y="76" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">beforeMutation</text>
  <text x="135" y="93" text-anchor="middle" font-size="10" fill="#fef3c7">DOM read (snapshot)</text>

  <!-- Phase 2: mutation -->
  <rect x="230" y="55" width="150" height="50" rx="10" fill="#ef4444" filter="url(#shadow4)"/>
  <text x="305" y="76" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">mutation</text>
  <text x="305" y="93" text-anchor="middle" font-size="10" fill="#fecaca">DOM write (changes)</text>

  <!-- Swap marker -->
  <rect x="305" y="115" width="120" height="26" rx="6" fill="#1e293b"/>
  <text x="365" y="133" text-anchor="middle" font-size="10" font-weight="600" fill="#fbbf24">current = WIP ⟳</text>

  <!-- Phase 3: layout -->
  <rect x="400" y="55" width="150" height="50" rx="10" fill="#8b5cf6" filter="url(#shadow4)"/>
  <text x="475" y="76" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">layout</text>
  <text x="475" y="93" text-anchor="middle" font-size="10" fill="#ede9fe">useLayoutEffect ▶</text>

  <!-- Browser Paint -->
  <rect x="570" y="55" width="80" height="50" rx="10" fill="#06b6d4" filter="url(#shadow4)"/>
  <text x="610" y="76" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">🎨 Paint</text>
  <text x="610" y="93" text-anchor="middle" font-size="10" fill="#cffafe">Browser</text>

  <!-- Phase 4: passive effects -->
  <rect x="670" y="55" width="70" height="50" rx="10" fill="#10b981" filter="url(#shadow4)"/>
  <text x="705" y="76" text-anchor="middle" font-size="10" font-weight="700" fill="#fff">useEffect</text>
  <text x="705" y="93" text-anchor="middle" font-size="9" fill="#d1fae5">Async ▶</text>

  <!-- Sync bracket -->
  <rect x="50" y="155" width="510" height="30" rx="6" fill="#fef2f2" stroke="#fca5a5" stroke-width="1"/>
  <text x="305" y="175" text-anchor="middle" font-size="12" font-weight="600" fill="#dc2626">🔒 SYNCHRONOUS — Cannot interrupt</text>

  <!-- Async bracket -->
  <rect x="570" y="155" width="180" height="30" rx="6" fill="#f0fdf4" stroke="#86efac" stroke-width="1"/>
  <text x="660" y="175" text-anchor="middle" font-size="12" font-weight="600" fill="#16a34a">⏰ ASYNC — After paint</text>

  <!-- Key Insight Box -->
  <rect x="60" y="210" width="680" height="110" rx="12" fill="#f8fafc" stroke="#e2e8f0"/>
  <text x="80" y="235" font-size="13" font-weight="700" fill="#1e293b">💡 Key Interview Point:</text>
  <text x="80" y="258" font-size="12" fill="#475569">• useLayoutEffect → mutation ke baad, paint se PEHLE chalta hai (DOM ready, screen pe nahi dikha)</text>
  <text x="80" y="278" font-size="12" fill="#475569">• useEffect → paint ke BAAD chalta hai (screen pe dikh chuka, async schedule)</text>
  <text x="80" y="298" font-size="12" fill="#475569">• current pointer mutation phase mein swap hota hai — ab WIP tree hi current ban gaya</text>
</svg>
```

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

```svg
<svg viewBox="0 0 780 420" xmlns="http://www.w3.org/2000/svg" font-family="Inter, system-ui, -apple-system, sans-serif">
  <defs>
    <filter id="shadow5" x="-2%" y="-3%" width="104%" height="112%">
      <feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#000" flood-opacity="0.07"/>
    </filter>
  </defs>

  <rect width="780" height="420" fill="#fff" rx="12"/>

  <text x="390" y="32" text-anchor="middle" font-size="17" font-weight="700" fill="#1e293b">React Scheduler — Priority Queue</text>

  <!-- Priority lanes -->
  <!-- Immediate / Sync -->
  <rect x="40" y="60" width="700" height="60" rx="12" fill="#fef2f2" stroke="#fca5a5" filter="url(#shadow5)"/>
  <rect x="50" y="68" width="90" height="22" rx="6" fill="#ef4444"/>
  <text x="95" y="83" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">🔴 SYNC</text>
  <text x="50" y="108" font-size="12" fill="#475569" font-weight="600">Click | Keypress | Input | flushSync()</text>
  <text x="560" y="95" font-size="12" fill="#dc2626" font-weight="700">Process immediately</text>

  <!-- Default -->
  <rect x="40" y="135" width="700" height="60" rx="12" fill="#fffbeb" stroke="#fcd34d" filter="url(#shadow5)"/>
  <rect x="50" y="143" width="110" height="22" rx="6" fill="#f59e0b"/>
  <text x="105" y="158" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">🟡 DEFAULT</text>
  <text x="50" y="183" font-size="12" fill="#475569" font-weight="600">Normal setState() calls</text>
  <text x="560" y="170" font-size="12" fill="#d97706" font-weight="700">Process soon</text>

  <!-- Transition -->
  <rect x="40" y="210" width="700" height="60" rx="12" fill="#f0fdf4" stroke="#86efac" filter="url(#shadow5)"/>
  <rect x="50" y="218" width="130" height="22" rx="6" fill="#10b981"/>
  <text x="115" y="233" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">🟢 TRANSITION</text>
  <text x="50" y="258" font-size="12" fill="#475569" font-weight="600">startTransition() | useDeferredValue()</text>
  <text x="560" y="245" font-size="12" fill="#059669" font-weight="700">Can be interrupted</text>

  <!-- Idle -->
  <rect x="40" y="285" width="700" height="60" rx="12" fill="#eff6ff" stroke="#93c5fd" filter="url(#shadow5)"/>
  <rect x="50" y="293" width="90" height="22" rx="6" fill="#3b82f6"/>
  <text x="95" y="308" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">🔵 IDLE</text>
  <text x="50" y="333" font-size="12" fill="#475569" font-weight="600">Offscreen rendering | Speculative work</text>
  <text x="560" y="320" font-size="12" fill="#2563eb" font-weight="700">When free only</text>

  <!-- Arrow showing priority -->
  <text x="390" y="385" text-anchor="middle" font-size="14" font-weight="700" fill="#94a3b8">⬆ HIGH PRIORITY ─────────────── LOW PRIORITY ⬇</text>

  <!-- Note -->
  <rect x="40" y="395" width="700" height="20" rx="6" fill="#f8fafc"/>
  <text x="390" y="410" text-anchor="middle" font-size="11" fill="#94a3b8">Higher priority updates can interrupt lower priority renders</text>
</svg>
```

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

```svg
<svg viewBox="0 0 780 300" xmlns="http://www.w3.org/2000/svg" font-family="'SF Mono', 'Fira Code', monospace">
  <rect width="780" height="300" fill="#fff" rx="12"/>

  <text x="390" y="30" text-anchor="middle" font-size="17" font-weight="700" fill="#1e293b" font-family="Inter, sans-serif">Lane Priorities — 31-bit Bitmask</text>

  <!-- Bit visualization -->
  <!-- Sync Lane -->
  <text x="30" y="68" font-size="12" fill="#ef4444" font-weight="700" font-family="Inter, sans-serif">SyncLane</text>
  <text x="160" y="68" font-size="13" fill="#64748b">0000000000000000000000000000</text>
  <text x="524" y="68" font-size="13" fill="#ef4444" font-weight="700">0</text>
  <text x="537" y="68" font-size="13" fill="#ef4444" font-weight="700">1</text>
  <text x="550" y="68" font-size="13" fill="#64748b">0</text>
  <rect x="533" y="54" width="16" height="20" rx="3" fill="none" stroke="#ef4444" stroke-width="1.5"/>

  <!-- Default Lane -->
  <text x="30" y="98" font-size="12" fill="#f59e0b" font-weight="700" font-family="Inter, sans-serif">DefaultLane</text>
  <text x="160" y="98" font-size="13" fill="#64748b">00000000000000000000000001</text>
  <text x="498" y="98" font-size="13" fill="#f59e0b" font-weight="700">0</text>
  <text x="511" y="98" font-size="13" fill="#f59e0b" font-weight="700">0</text>
  <text x="524" y="98" font-size="13" fill="#64748b">000</text>
  <rect x="498" y="84" width="16" height="20" rx="3" fill="none" stroke="#f59e0b" stroke-width="1.5"/>

  <!-- Transition Lane -->
  <text x="30" y="128" font-size="12" fill="#10b981" font-weight="700" font-family="Inter, sans-serif">TransitionLane</text>
  <text x="160" y="128" font-size="13" fill="#64748b">000000000000000000001</text>
  <text x="433" y="128" font-size="13" fill="#10b981" font-weight="700">0</text>
  <text x="446" y="128" font-size="13" fill="#64748b">00000000</text>
  <rect x="433" y="114" width="16" height="20" rx="3" fill="none" stroke="#10b981" stroke-width="1.5"/>

  <!-- Idle Lane -->
  <text x="30" y="158" font-size="12" fill="#3b82f6" font-weight="700" font-family="Inter, sans-serif">IdleLane</text>
  <text x="160" y="158" font-size="13" fill="#64748b">0</text>
  <text x="173" y="158" font-size="13" fill="#3b82f6" font-weight="700">1</text>
  <text x="186" y="158" font-size="13" fill="#64748b">00000000000000000000000000000</text>
  <rect x="169" y="144" width="16" height="20" rx="3" fill="none" stroke="#3b82f6" stroke-width="1.5"/>

  <!-- Operations box -->
  <rect x="30" y="185" width="720" height="100" rx="12" fill="#f8fafc" stroke="#e2e8f0"/>
  <text x="50" y="210" font-size="13" font-weight="700" fill="#1e293b" font-family="Inter, sans-serif">Bitmask Operations — O(1) speed:</text>

  <text x="50" y="235" font-size="12" fill="#475569" font-family="Inter, sans-serif">Check priority:</text>
  <text x="200" y="235" font-size="12" fill="#6366f1">(lanes &amp; SyncLane) !== 0</text>
  <text x="480" y="235" font-size="12" fill="#94a3b8" font-family="Inter, sans-serif">// kya sync kaam hai?</text>

  <text x="50" y="258" font-size="12" fill="#475569" font-family="Inter, sans-serif">Combine:</text>
  <text x="200" y="258" font-size="12" fill="#6366f1">lanes = SyncLane | DefaultLane</text>
  <text x="480" y="258" font-size="12" fill="#94a3b8" font-family="Inter, sans-serif">// dono lanes merge</text>

  <text x="50" y="273" font-size="12" fill="#475569" font-family="Inter, sans-serif">Remove:</text>
  <text x="200" y="273" font-size="12" fill="#6366f1">remaining = lanes &amp; ~SyncLane</text>
  <text x="480" y="273" font-size="12" fill="#94a3b8" font-family="Inter, sans-serif">// sync lane hata do</text>
</svg>
```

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

```svg
<svg viewBox="0 0 800 380" xmlns="http://www.w3.org/2000/svg" font-family="Inter, system-ui, -apple-system, sans-serif">
  <rect width="800" height="380" fill="#fff" rx="12"/>

  <text x="400" y="30" text-anchor="middle" font-size="17" font-weight="700" fill="#1e293b">Synchronous vs Concurrent Rendering</text>

  <!-- Sync Rendering -->
  <text x="50" y="65" font-size="14" font-weight="700" fill="#ef4444">❌ Synchronous (React 15)</text>

  <!-- Timeline -->
  <line x1="50" y1="90" x2="750" y2="90" stroke="#e2e8f0" stroke-width="2"/>

  <!-- Big block -->
  <rect x="50" y="75" width="500" height="30" rx="6" fill="#ef4444" opacity="0.9"/>
  <text x="300" y="95" text-anchor="middle" font-size="11" font-weight="600" fill="#fff">Render entire tree (300ms) 🔒 BLOCKED</text>

  <rect x="550" y="75" width="80" height="30" rx="6" fill="#06b6d4"/>
  <text x="590" y="95" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">Commit</text>

  <rect x="630" y="75" width="60" height="30" rx="6" fill="#8b5cf6"/>
  <text x="660" y="95" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">Paint</text>

  <!-- User input indicator -->
  <line x1="200" y1="110" x2="200" y2="135" stroke="#f59e0b" stroke-width="2"/>
  <text x="200" y="148" text-anchor="middle" font-size="10" fill="#f59e0b" font-weight="600">⌨️ User types</text>
  <text x="200" y="162" text-anchor="middle" font-size="10" fill="#dc2626">Response: 300ms+ 😤</text>

  <!-- Concurrent Rendering -->
  <text x="50" y="205" font-size="14" font-weight="700" fill="#10b981">✅ Concurrent (React 18+)</text>

  <line x1="50" y1="230" x2="750" y2="230" stroke="#e2e8f0" stroke-width="2"/>

  <!-- Chunked blocks -->
  <rect x="50" y="215" width="80" height="30" rx="6" fill="#10b981"/>
  <text x="90" y="235" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">5ms</text>

  <rect x="140" y="215" width="30" height="30" rx="6" fill="#e2e8f0"/>
  <text x="155" y="235" text-anchor="middle" font-size="9" fill="#64748b">🎨</text>

  <rect x="180" y="215" width="80" height="30" rx="6" fill="#10b981"/>
  <text x="220" y="235" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">5ms</text>

  <!-- User input - handled immediately -->
  <rect x="270" y="215" width="90" height="30" rx="6" fill="#f59e0b"/>
  <text x="315" y="235" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">⌨️ User Input</text>

  <rect x="370" y="215" width="80" height="30" rx="6" fill="#10b981"/>
  <text x="410" y="235" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">5ms</text>

  <rect x="460" y="215" width="30" height="30" rx="6" fill="#e2e8f0"/>
  <text x="475" y="235" text-anchor="middle" font-size="9" fill="#64748b">🎨</text>

  <rect x="500" y="215" width="80" height="30" rx="6" fill="#10b981"/>
  <text x="540" y="235" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">5ms</text>

  <rect x="590" y="215" width="60" height="30" rx="6" fill="#06b6d4"/>
  <text x="620" y="235" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">Commit</text>

  <rect x="660" y="215" width="50" height="30" rx="6" fill="#8b5cf6"/>
  <text x="685" y="235" text-anchor="middle" font-size="10" font-weight="600" fill="#fff">Paint</text>

  <line x1="315" y1="250" x2="315" y2="275" stroke="#f59e0b" stroke-width="2"/>
  <text x="315" y="288" text-anchor="middle" font-size="10" fill="#16a34a" font-weight="600">Response: &lt;16ms 🎉</text>

  <!-- Bottom comparison -->
  <rect x="50" y="310" width="700" height="55" rx="10" fill="#f8fafc" stroke="#e2e8f0"/>
  <text x="80" y="332" font-size="12" fill="#475569">🔴 Sync: 300ms block → user frustrated</text>
  <text x="80" y="352" font-size="12" fill="#475569">🟢 Concurrent: 5ms chunks → user ko immediate response, total time same hai</text>
</svg>
```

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

```svg
<svg viewBox="0 0 800 520" xmlns="http://www.w3.org/2000/svg" font-family="Inter, system-ui, -apple-system, sans-serif">
  <defs>
    <filter id="shadow8" x="-2%" y="-2%" width="104%" height="108%">
      <feDropShadow dx="0" dy="2" stdDeviation="4" flood-color="#000" flood-opacity="0.08"/>
    </filter>
  </defs>

  <rect width="800" height="520" fill="#fff" rx="12"/>

  <!-- Title -->
  <text x="400" y="32" text-anchor="middle" font-size="17" font-weight="700" fill="#1e293b">Instagram Feed — Fiber Priority Architecture</text>

  <!-- Phone mockup -->
  <rect x="30" y="55" width="220" height="430" rx="24" fill="#1e293b" filter="url(#shadow8)"/>
  <rect x="38" y="75" width="204" height="390" rx="8" fill="#fafafa"/>

  <!-- Stories bar -->
  <rect x="44" y="80" width="192" height="50" rx="6" fill="#fff" stroke="#e2e8f0"/>
  <circle cx="70" cy="105" r="16" fill="#e11d48" opacity="0.2" stroke="#e11d48" stroke-width="2"/>
  <circle cx="110" cy="105" r="16" fill="#8b5cf6" opacity="0.2" stroke="#8b5cf6" stroke-width="2"/>
  <circle cx="150" cy="105" r="16" fill="#0ea5e9" opacity="0.2" stroke="#0ea5e9" stroke-width="2"/>
  <circle cx="190" cy="105" r="16" fill="#10b981" opacity="0.2" stroke="#10b981" stroke-width="2"/>
  <text x="140" y="77" text-anchor="middle" font-size="8" fill="#94a3b8">Stories</text>

  <!-- Post 1 -->
  <rect x="44" y="136" width="192" height="120" rx="6" fill="#fff" stroke="#e2e8f0"/>
  <rect x="50" y="142" width="180" height="80" rx="4" fill="#dbeafe"/>
  <text x="140" y="186" text-anchor="middle" font-size="10" fill="#64748b">📷 Photo Post</text>
  <text x="56" y="250" font-size="9" fill="#475569">❤️ 💬 📤</text>

  <!-- Post 2 -->
  <rect x="44" y="262" width="192" height="120" rx="6" fill="#fff" stroke="#e2e8f0"/>
  <rect x="50" y="268" width="180" height="80" rx="4" fill="#fce7f3"/>
  <text x="140" y="312" text-anchor="middle" font-size="10" fill="#64748b">🎬 Reel</text>
  <text x="56" y="376" font-size="9" fill="#475569">❤️ 💬 📤</text>

  <!-- Post 3 placeholder -->
  <rect x="44" y="388" width="192" height="70" rx="6" fill="#f1f5f9" stroke="#e2e8f0" stroke-dasharray="4"/>
  <text x="140" y="428" text-anchor="middle" font-size="10" fill="#94a3b8">Loading...</text>

  <!-- Priority connections -->
  <!-- Sync Lane -->
  <rect x="290" y="70" width="230" height="65" rx="12" fill="#fef2f2" stroke="#fca5a5" filter="url(#shadow8)"/>
  <text x="300" y="92" font-size="12" font-weight="700" fill="#dc2626">🔴 SyncLane</text>
  <text x="300" y="110" font-size="11" fill="#475569">Like button tap</text>
  <text x="300" y="125" font-size="11" fill="#475569">Comment input typing</text>

  <!-- Default Lane -->
  <rect x="290" y="150" width="230" height="65" rx="12" fill="#fffbeb" stroke="#fcd34d" filter="url(#shadow8)"/>
  <text x="300" y="172" font-size="12" font-weight="700" fill="#d97706">🟡 DefaultLane</text>
  <text x="300" y="190" font-size="11" fill="#475569">Story tray update</text>
  <text x="300" y="205" font-size="11" fill="#475569">New post notification</text>

  <!-- Transition Lane -->
  <rect x="290" y="230" width="230" height="65" rx="12" fill="#f0fdf4" stroke="#86efac" filter="url(#shadow8)"/>
  <text x="300" y="252" font-size="12" font-weight="700" fill="#059669">🟢 TransitionLane</text>
  <text x="300" y="270" font-size="11" fill="#475569">Feed infinite scroll</text>
  <text x="300" y="285" font-size="11" fill="#475569">Search results rendering</text>

  <!-- Idle Lane -->
  <rect x="290" y="310" width="230" height="65" rx="12" fill="#eff6ff" stroke="#93c5fd" filter="url(#shadow8)"/>
  <text x="300" y="332" font-size="12" font-weight="700" fill="#2563eb">🔵 IdleLane</text>
  <text x="300" y="350" font-size="11" fill="#475569">Offscreen post pre-rendering</text>
  <text x="300" y="365" font-size="11" fill="#475569">Analytics tracking</text>

  <!-- Results Box -->
  <rect x="560" y="70" width="210" height="305" rx="12" fill="#f8fafc" stroke="#e2e8f0" filter="url(#shadow8)"/>
  <text x="665" y="95" text-anchor="middle" font-size="13" font-weight="700" fill="#1e293b">Results</text>

  <text x="575" y="125" font-size="11" fill="#475569">Like: &lt;16ms ✅</text>
  <text x="575" y="150" font-size="11" fill="#475569">Input: &lt;16ms ✅</text>
  <text x="575" y="180" font-size="11" fill="#475569">Story: ~50ms ✅</text>
  <text x="575" y="205" font-size="11" fill="#475569">Notification: ~80ms ✅</text>
  <text x="575" y="240" font-size="11" fill="#475569">Feed scroll: ~200ms</text>
  <text x="575" y="260" font-size="11" fill="#475569">(interruptible) ✅</text>
  <text x="575" y="295" font-size="11" fill="#475569">Pre-render: idle time</text>
  <text x="575" y="315" font-size="11" fill="#475569">Analytics: idle time</text>
  <text x="575" y="340" font-size="11" fill="#475569">(no user impact) ✅</text>

  <!-- Bottom note -->
  <rect x="30" y="475" width="740" height="35" rx="8" fill="#f0fdf4" stroke="#86efac"/>
  <text x="400" y="497" text-anchor="middle" font-size="12" fill="#059669" font-weight="600">Fiber ensures: Like button ALWAYS responds instantly, even during heavy feed rendering</text>
</svg>
```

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
