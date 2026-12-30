# RFC 0017: Tasks and Channels

| | |
|---|---|
| **Status** | Accepted |
| **Authors** | Paco Core Team |
| **Created** | 2026-09-26 |

## Summary

Paco has no `async`/`await` and no function coloring. `spawn` starts a lightweight task, scheduled M:N over a pool of OS threads, with its own fixed-size stack. A blocking operation suspends the task transparently. Tasks communicate over channels, which move ownership of the values sent, so tasks cannot race on shared mutable state. A panic inside a task ends only that task: `join()` on its handle returns `Result<T, TaskPanic>`. For purely local sequences, `iter fn` with `yield` provides a synchronous generator that never touches the scheduler.

## Motivation

A program that handles many concurrent connections or requests needs many concurrent units of work. OS threads do not scale to that number: each commits a large fixed stack, and switching between them goes through the kernel.

Explicit `async`/`await` scales, but it splits functions into two kinds. An async function can only be awaited from another async function, so the marker spreads up every call stack that reaches an I/O operation, and libraries end up offering a sync and an async version of the same API.

Paco needs concurrency that scales like the async model while keeping one kind of function. It also needs concurrent tasks that cannot race on memory, and a failure in one task that does not take down the process.

## Guide-level explanation

Any function can run as a task. `spawn` is a prefix keyword that takes a call or a block and returns a handle:

```paco
spawn compute(data)            // fire and forget

let h = spawn risky();         // keep the handle
match h.join() {               // wait for the task and get its result
    Ok(value)  => use_it(value),
    Err(panic) => log("task died: " + panic.message()),
}
```

Nothing marks `compute` or `risky` as asynchronous. When a task makes a blocking call (I/O, a channel operation, a sleep), the runtime suspends it and runs another task on the same OS thread. The function's signature and its call sites look the same whether or not it ever blocks.

Tasks communicate over channels:

```paco
let (tx, rx) = channel<i64>(capacity: 8);

fn produce(tx: Sender<i64>) -> Result<i64, Error> {
    for i in 0..10 { tx.send(i)? }
    tx.close();
    Ok(10)
}

let producer = spawn produce(tx);

for value in rx {              // iterates until the channel closes
    print(value)
}
```

Sending a value moves it. After `tx.send(v)` the sender cannot use `v`, so two tasks never hold mutable access to the same data. Data that must be shared across tasks is wrapped in `Arc` with explicit synchronization, or borrowed by the tasks of a scope.

A `scope` bounds tasks in time and number. It returns only after its tasks have ended, so they can borrow what was declared before it:

```paco
scope(|s| {
    s.limit(8);                          // at most 8 at once
    for part in &parts { s.spawn(move || handle(part)); }
});
```

`select` waits on several channel operations at once and runs the arm of one that is ready. A `timeout` arm bounds the wait, and a `default` arm makes the `select` non-blocking:

```paco
// `Duration` lives in stdlib::time; the file imports it with `use stdlib::time`.
select {
    v = rx1.recv() => handle(v),
    r = tx2.send(item) => log(r),
    timeout(time::Duration::seconds(1)) => print("took too long"),
}

select {
    v = rx1.recv() => handle(v),
    default        => print("no data available"),
}
```

A panic inside a task is caught at the task boundary. The spawner sees it as the `Err` arm of `join()`, a `TaskPanic`, and handles it like any other failed operation ([RFC 0005](0005-error-handling.md)).

For a sequence produced and consumed locally, a task and a channel are unnecessary overhead. An `iter fn` is a synchronous generator that the caller pulls:

```paco
iter fn fibonacci() -> i64 {
    let mut a = 0;
    let mut b = 1;
    loop {
        yield a;
        let next = a + b;
        a = b;
        b = next
    }
}

for n in fibonacci().take(10) {
    print(n)
}
```

An `iter fn` runs no concurrency and does not involve the scheduler. It makes one small allocation, for what its body keeps between two pulls. `iter` is a synchronous sequence you pull; `spawn` and a channel are concurrent work the runtime schedules.

## Reference-level explanation

### Tasks

`spawn` is an expression: `spawn <call>` or `spawn { ... }`. It schedules the task and evaluates to a handle. `handle.join()` suspends the caller until the task finishes and returns `Result<T, TaskPanic>`, where `T` is the task's result type. It takes the handle, so a task is joined once.

Tasks are scheduled M:N over a pool of worker OS threads. Each task has its own stack of a fixed size: 1 MiB of address space by default, followed by a guard page. The system commits its pages as the task touches them, so an idle task takes a few kilobytes and thousands of tasks are normal. The stack never grows or moves, because a growable stack has to be moved and borrows point into it. `PACO_TASK_STACK=<bytes>` sets the size for the process.

Overflowing a task's stack ends the process with a message that names the size and the variable. It is not a panic: no drop runs and `join()` does not return. `main` runs on the process's main thread and has the stack the system gives it.

Blocking operations (I/O, channel send and receive, sleep) are suspension points. The runtime parks the task and wakes it through the platform's event poller (epoll, kqueue or IOCP) when the operation can proceed. No syntax marks a suspension point, and the type of a function does not depend on whether it suspends.

A foreign call is opaque native code and cannot be suspended this way. [RFC 0019](0019-blocking-calls.md) covers how such calls run without stalling the worker pool.

### Panic isolation

A panic that reaches a task's entry point stops there. The runtime stores it and returns it as the `Err` of that task's `join()`. `TaskPanic::message()` gives the panic message.

If the handle is dropped without being joined, the panic is logged and the task ends; the process keeps running. A panic in `main` has no spawner to receive it and ends the process with exit status 101.

### Scopes and cancellation

`scope<R>(f: fn(&Scope) -> R) -> R` calls `f`, waits for the tasks of the scope and returns `f`'s result.

- `Scope::spawn` takes a closure written in the call, which may borrow task-safe values declared outside the `scope` call, or a `move fn` value, which borrows nothing. The borrows last until `scope` returns. The handle it returns cannot leave the scope.
- `limit(n)` bounds the tasks started by the code of `f`. A spawn there suspends while all places are taken. Tasks started by those tasks are not counted, so none waits for a place while holding one.
- `cancel()` and `deadline(d)` cancel the scope's tasks, and the scopes those tasks opened. Cancellation is cooperative: the task unwinds, running its drops, at its next suspension point, and its `join()` returns a `TaskPanic` whose `is_cancelled()` is true. A task that never suspends asks `task::cancelled()`.
- A panic of a `Scope::spawn` task that nobody joined becomes a panic of `scope`, after every task has ended. A panic in `f` cancels the tasks and waits for them.

Every task belongs to a scope. A bare `spawn` belongs to the innermost one running, and outside any `scope` to the program's. It cannot borrow, and its panic stays isolated. When `main` returns, the program waits for its scope's tasks; a panic in `main` cancels them first.

### Channels

`channel<T>(capacity: n)` holds at least one value: a smaller capacity is a compile error when it is constant and a panic otherwise. It returns a `(Sender<T>, Receiver<T>)` pair. `send` moves its argument into the channel. A `Receiver<T>` is iterable and the loop ends when the channel is closed.

A non-`Arc` value sent over a channel is moved, so the borrow checker's ordinary rules ([RFC 0001](0001-ownership-and-borrowing.md)) rule out data races between tasks at compile time.

### `select`

`select { arms }` is an expression, and the types of its arms must agree. An arm is one of:

- `name = rx.recv() => handler`: `name` is the `Result<T, RecvError>` that `recv` gives.
- `name = tx.send(value) => handler`: `name` is the `Result<(), SendError>` that `send` gives.
- `timeout(duration) => handler`: runs when no channel was ready for that long.
- `default => handler`: runs at once when no channel is ready.

`name = ` may be left out. A `select` has at least one arm and at most one `timeout`, which does not go together with `default`.

The channel operations are not executed one after another. `select` registers all of them with the scheduler, suspends the task until one is ready, and runs that arm. With a `default` arm it does not suspend.

A `recv` arm is ready when its channel holds a value, or is closed and empty; a `send` arm when its channel has room, or is closed. The handler gets the `Result` because a closed channel makes the arm ready too. When several arms are ready, one is picked at random with equal probability: always taking the first would let a busy channel starve the others. An arm that is ready when the `select` notices that its time is over wins over `timeout`, so a zero duration tries the channels once.

The channels and values of all arms are evaluated once, from top to bottom, before the wait. A variable offered by a `send` arm moves only if that arm runs: the other arms still have it, and a `select` in a loop can offer it again. For the borrow checker the arms are branches, and until one is chosen the offered variable and the channels are borrowed. Any other value expression is computed before the wait, and its value is dropped if the arm does not run.

### Generators

`iter fn` declares a generator. `yield expr` is valid only inside an `iter fn` body. Calling an `iter fn` returns an iterator; each pull resumes the body until the next `yield`, whose value it returns, and the iterator ends when the body returns.

An `iter fn` compiles to a synchronous state machine driven by the caller, with no scheduler, channel or stack of its own. The generator is one heap block that holds the arguments and the locals its body needs after a `yield`. The allocation gives the generator a type that can be named, stored in a field and returned, and lets the body borrow its own locals across a `yield`, because the block does not move when the generator does.

The compiler picks the type from the body. `Generator<T>` yields values, or borrows of things outside the generator, and is an iterator. `LendingGenerator<T>` yields borrows of its own locals, or of something it was given by `&mut`; it is driven only by `for` and `next`, because each item must be gone before the next pull.

`iter` does not combine with `unsafe`, `extern` or `comptime`. Restricting `yield` to `iter fn` keeps a locally pulled sequence and concurrently scheduled work syntactically distinct.

## Drawbacks

The language owns a large runtime: an M:N scheduler, task stacks and a platform-specific event poller. It is the most complex component of the runtime, and every concurrent program depends on its correctness.

Transparent suspension also hides where a task may yield. A reader cannot tell from a call site whether the call suspends.

## Rationale and alternatives

**OS threads only.** Concurrency maps directly onto what the operating system provides and needs almost no runtime. It does not scale to large numbers of concurrent tasks because of fixed stack sizes and kernel context switches.

**Explicit `async`/`await`.** The compiler turns async functions into state machines, which needs a much smaller runtime and no stack per task. It splits functions into two kinds, forces the marker up every caller, and duplicates APIs across the boundary.

**Implicit M:N tasks (chosen).** Tasks scale like the async model with a single kind of function. Ownership provides race safety, the task boundary contains panics, and `iter fn` covers the local case without the scheduler. The cost sits in the runtime rather than in the language surface.

**`spawn` as a function taking a closure** (`spawn(|| ...)`) was considered. A prefix keyword needs no closure for the common case of spawning a call (`spawn f(x)`), and `spawn { ... }` covers the rest.

**Forced scopes** (no `spawn` outside a scope) would make every task's owner visible, and would add a closure to the simplest programs. The program's own scope gives a bare `spawn` an owner without it.

**Cancelling through a handle** was left out. A task is cancelled through the scope that owns it, so who may cancel is who waits.

## Prior art

Go's goroutines and channels use M:N scheduling with transparent suspension and a `select` statement over channels. Erlang isolates failures at the process boundary. Rust, JavaScript and C# use explicit `async`/`await`, and the function-coloring problem is well documented in those communities. Python and C# generators are the model for `yield` in a synchronous iterator. Rust's `std::thread::scope` lends locals to threads the same way, and Kotlin and Swift cancel cooperatively through the scope that owns a task.

## Unresolved questions

None.

## Future possibilities

Scheduler tuning such as work stealing and worker-pool sizing is not observable from Paco source and can change without affecting the language.

## Changes

- 2026-12-30, [pacolang/paco#298](https://github.com/pacolang/paco/issues/298): `select` picks at random among the arms that are ready instead of the first, an arm binds the `Result` of its operation, and `send` arms and their ownership are described.
- 2026-12-30, [pacolang/paco#276](https://github.com/pacolang/paco/issues/276): a task's stack has a fixed size that `PACO_TASK_STACK` sets, where it was said to grow on demand, and overflowing it ends the process.
- 2026-12-30, [pacolang/paco#309](https://github.com/pacolang/paco/issues/309): a generator makes one allocation, sized to what it keeps, and one that lends its own state is a `LendingGenerator<T>`.
- 2026-12-30, [pacolang/paco#277](https://github.com/pacolang/paco/issues/277): `scope`, limits, deadlines and cancellation; the program waits for its tasks; `join` takes the handle; a channel holds at least one value.
