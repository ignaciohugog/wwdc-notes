# WWDC 21 Swift concurrency: Behind the scenes  
  
URL: [https://developer.apple.com/videos/play/wwdc2021/10254/](https://developer.apple.com/videos/play/wwdc2021/10254/)  
  
  
****Threading Model****  
  

| ⚠️Grand Central Dispatch | ✅ Swift Concurrency |
| -------------------------------------------------------------------- | ----------------------------------------------------------------- |
| ❌ Spawns new threads when blocked, leading to thread explosion
 | ✅ Cooperative thread pool — at most one thread per CPU core
 |
| ❌100 feed updates → 100+ threads on a 6-core device (16× overcommit) | ✅Threads switch between continuations, not full context switches
 |
| ❌Full thread context switches (expensive) | ✅Suspended tasks tracked as lightweight heap objects
 |
| ❌Blocked threads hold stack + kernel structures while idle
 | ✅Runtime contract: threads always make forward progress
 |
| ❌Excessive scheduling overhead under high load
 | ✅Switching continuations costs only a function call
 |
  
The cooperative thread pool creates only as many threads as CPU cores. Unlike GCD's concurrent queues, it will *not* spawn more threads when work items block — because Swift's language guarantees threads can always make forward progress.  
  
****Async Internals****  

| Stack frames (thread stack) | Async frames (heap) |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Store local variables that do not need to survive a suspension point. Replaced (not stacked) across async calls — the topmost frame is swapped rather than accumulating. | Store values that must survive across an await suspension point (e.g. newArticles defined before an await but used after). Together, these form the runtime representation of a continuation. |
  
  
****Actors****  

| Serial queue(sync) | Serial queue(async) | Swift Actor |
| ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Calling thread blocks under contention → triggers thread explosion. No context switch when uncontended. | Non-blocking, but always wakes a new thread even when uncontended → excess thread wakeups and context switches. | Best of both worlds: reuses calling thread when uncontended; suspends (not blocks) under contention. Uses cooperative pool. |
  
  
  
**Reentrancy**  
New work items can start on an actor while older items are *suspended* (waiting on await). The actor still guarantees mutual exclusion — at most one item runs at a time. This enables non-FIFO ordering.  
  
**Priority inversion fix**  
Unlike serial dispatch queues (strict FIFO + priority boost), actors can reorder their pending items so high-priority work runs first — directly solving the priority inversion problem.  
  
An actor's pending work is not a strict FIFO queue. It is more like a priority-sorted list. When the actor finishes one item and looks for the next, it doesn't blindly take the front of the line — it asks "what is the highest-priority item I have pending?" and takes that one. Arrival order is irrelevant. A UI refresh that arrives fifth can execute first.  
  
  
****Insights: ****  
****Cooperative Pool****  
  
When a task hits await and suspends, its state is saved as a tiny object on the heap (the continuation). The thread is now free. That same thread immediately looks at the work queue, grabs the next ready-to-run continuation, and executes it. New work is always executed by whichever thread is currently free — it doesn't need a new thread, it just needs a free one.  
So the three things to keep separate in your mind:  
* **Threads** — there are only 2 (on a 2-core device). They never block, they never sleep idle while there is work to do.  
* **Suspended continuations** — tasks that are await-ing something (network, DB, timer). They live on the heap. They consume zero thread time while waiting.  
* **The work queue** — ready-to-run continuations. Any free thread grabs from here.  
The moment a thread finishes a piece of work or hits an await, it pulls the next item from the queue. That is the whole system. No new threads, no OS context switches — just a thread continuously pulling the next continuation off a queue.  
  
  
****Sync vs Async****  
  

| Queues.sync {} | Queues.async {} |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Caller thread freezes until the block finishes. Returns a value directly. One thread occupied the whole time. | Caller thread continues immediately. Work is enqueued and runs later on a different thread. No return value without a callback.
 |
| 
get a return value directly, like a normal function call. But your thread is frozen and held hostage the whole time. If done heavily, this is exactly what causes thread explosion. | never blocks the caller. But it gives you no return value — you need a completion closure or callback to get a result back. That's why completion handlers became so common in iOS code before Swift concurrency. |
| With sync, the caller thread freezes. It just sits there, blocked, holding a full OS thread doing nothing. If 10 tasks all call sync on a busy queue simultaneously, GCD sees 10 blocked threads and spawns 10 new ones to keep the CPU busy — that's thread explosion. | With async, the caller thread never blocks — it keeps moving. GCD has no reason to spawn new threads. |
  
Sync  
![CALLER THREAD](Attachments/1EBA961C-A966-4D6A-B1F3-666EAF8F0D04.png)  
  
Aync   
![CALLER THREAD](Attachments/24C939D1-FD31-4D22-BA21-E92116BCC145.png)  
  
  
  
****Examples****  
  
![class Feedie-Controller: UViewcontroller 1](Attachments/92A349E5-A6FA-4682-B9F0-5202DBEA1BB6.png)  
![let sertalqueue • Dispatchueueftabel: "serial l](Attachments/75B89A06-2E6E-4ADD-89EE-0592D20600A9.png)  
![fune sett value: String far keys String](Attachments/402766C3-8CE0-40C1-B177-75E0519F4CE7.png)  
![The thread explosion factory](Attachments/E1A7F9E0-1E5F-45BB-9E48-D577DF1E9858.png)  
![The Invisible vodate](Attachments/E6C544EB-A5F6-42B1-9947-35E77732E42E.png)  
  
  
****Be aware of this in the new swift concurrent model:****  
1. Tiny tasks cost more than GCD  
Every Task and every await has overhead: heap allocation for async frames, runtime bookkeeping, scheduler decisions. For a task that does *trivial* work, this overhead can exceed the work itself.  
  
2. MainActor hops are not free  
The main thread is *outside* the cooperative pool. Every hop to/from @MainActor is a real OS context switch — not the cheap continuation switch between pool threads. Do it in a tight loop and it adds up fast.  
  
  
3. Blocking the cooperative pool is catastrophic  
GCD could recover from a blocked thread by spawning a new one. The cooperative pool cannot — it has a fixed size (one thread per core). One blocked thread starves all other tasks on that core.  
  
4. Reentrancy can surprise you  
Actors are reentrant. State can change between two awaits inside the same function — another task can run on the actor while you're suspended. Assumptions about state before an await may be invalid after it.  
  
  
5. Bridging legacy code is painful  
Most Apple SDKs and third-party libraries still use completion handlers, delegates, and GCD. Calling them from async code requires wrapping in withCheckedContinuation or withCheckedThrowingContinuation. Forgetting to call resume exactly once is a silent hang.  
  
  
6. Async is contagious  
async propagates upward through your call stack. Once a function is async, every caller must also be async (or use Task {} to bridge). Adopting Swift concurrency in a large existing codebase means touching many layers — it's not a local change.  
  
  
  
  
  
****Executor****  
**an executor is the object that receives a job and decides which thread runs it and when.**  
The three-layer mental model to keep in your head:  
* A Task knows *what* to do — its code and priority.  
* An Executor knows *where and when* — it holds the queue and dispatches to threads.  
* A Thread just executes whatever the executor hands it.  
Every actor in Swift has exactly one executor. By default it's the cooperative thread pool executor — that's what gives you the serial guarantee (only one job at a time) and the non-blocking suspension (thread is freed at every await). @MainActor is just a global actor whose executor happens to be backed by the main thread instead of the pool.  
The reason this matters in practice: when you write a custom executor (tab 4), you're not changing what the actor *does* — you're only swapping the scheduling backend. The actor isolation, await semantics, and serial guarantee all stay exactly the same. It's a clean separation of concerns: Swift owns the safety model, you own the scheduling policy.  
  
  
Default executor — the cooperative thread   
Every plain Task {} and every actor without a custom executor uses this. It's the built-in pool with one thread per CPU core. Jobs are enqueued here and stolen by whichever thread is free.  
  
  
MainActor executor — the main thread  
@MainActor is a global actor whose executor is backed by the main thread. When you hop to MainActor, the executor enqueues the job onto the main run loop — not the cooperative pool.  
  
Custom executor — your own scheduling  
You can give any actor a custom executor — backed by a serial DispatchQueue, a specific thread, or any scheduling logic you want. Useful when bridging legacy code or needing a specific thread affinity.  
  
WHEN AND WHY TO USE A CUSTOM EXECUTOR  
  
Audio / real-time thread  
Audio callbacks must run on a specific real-time thread with tight latency. The cooperative pool has no timing guarantees. A custom executor pins the actor to that thread.  
  
Legacy GCD bridge  
You have an existing serial DispatchQueue protecting some state. Wrap it as a custom executor so actors use it — no migration needed, safety guaranteed.  
  
Specific core affinity  
Some GPU/Metal work must run on a specific thread. Custom executor gives you that control while keeping actor isolation safety.  
  
Testing  
Inject a deterministic executor in tests to control exactly when tasks run — no timing flakiness.  
  
  
