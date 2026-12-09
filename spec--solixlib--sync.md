> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/solixlib/sync.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Standard Library Synchronization (`solix.sync`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/sync/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/sync) |
| **Last Verified** | `2026-12-08` |

## Summary

The `solix.sync` namespace provides high-level, thread-safe concurrency utilities implemented in pure Solix atop `solix.core` primitives (`Thread`, `Atomic<T>`, `Mutex<T>` with `ReadLock<T>`/`WriteLock<T>`, and `ConditionVariable`). Every type is safe against spurious wakeups, integrates with cooperative Stage 1 thread interruption (`ThreadInterruptedException`), and maintains ARC memory safety across worker threads.

## Concurrency Primitives (`libraries/solixlib/src/sync/`)

| Class | File | Key API | Semantics |
| :--- | :--- | :--- | :--- |
| `Channel<T>` | [`Channel.slx`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/sync/Channel.slx) | `Channel()`, `Channel(int32 capacity)`, `send`, `try_send`, `recv`, `try_recv`, `close`, `is_closed`, `size` | Bounded (`capacity > 0`) or unbounded (`capacity == 0`) MPMC queue; `close()` wakes all blocked producers/consumers |
| `ThreadPool` | [`ThreadPool.slx`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/sync/ThreadPool.slx) | `ThreadPool()`, `ThreadPool(int32 num_workers)`, `submit(void(*)() task)`, `shutdown`, `shutdown_now`, `await_termination`, `is_shutdown`, `is_terminated` | Fixed worker pool dispatching queued tasks and isolating task-level `RuntimeException`s |
| `Semaphore` | [`Semaphore.slx`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/sync/Semaphore.slx) | `Semaphore(int32 initial_permits)`, `acquire`, `try_acquire`, `try_acquire_for`, `release`, `release(int32 count)`, `available_permits` | Counting semaphore with timed acquisition |
| `Barrier` | [`Barrier.slx`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/sync/Barrier.slx) | `Barrier(int32 party_count)`, `wait` | Reusable generation-based barrier returning arrival index (`0` for the tripping leader) |
| `Once` | [`Once.slx`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/sync/Once.slx) | `Once()`, `call_once(void(*)() init_fn)`, `is_completed` | Thread-safe single-execution initialization guard |
| `OnceLock<T>` | [`OnceLock.slx`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/sync/OnceLock.slx) | `OnceLock()`, `get_or_init(T(*)() init_fn)`, `get`, `set`, `is_initialized` | Thread-safe lazy singleton cell returning `Optional<T>` |

---

## References

### Uses / Redirects To
- [Core Index](spec--solixlib--core--README) — Documents `Optional<T>` and standard exceptions (`InvalidOperationException`, `IllegalArgumentException`, `ArgumentNullException`).
- [Collections Index](spec--solixlib--collections--README) — Documents `Queue<T>` backing `Channel<T>` and `ThreadPool`.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Documents `R0032` (`ThreadDeadlock`), `R0033` (`LockPoisonedException`), and `R0034` (`LockStateException`).

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent standard-library specification index.
- [Multithreading & Concurrency Guide](guide--13_multithreading) — Hands-on tutorial covering `Atomic<T>`, `Mutex<T>`, `ConditionVariable`, and `solix.sync`.
