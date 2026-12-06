---
layout: cover
background: /img/bg/bg2.jpg
---

# Boost::Capy & Boost::Corosio
## Asynchronous C++20 Frameworks

---

## Agenda

- **Boost::Capy**: Core abstractions for event-driven programming
- **Boost::Corosio**: I/O library implementing Capy protocol
- Key concepts and architecture
- Task model and execution
- Practical examples
- When to use each framework

---
layout: cover
background: /img/bg/bg4.jpg
---

# Boost::Capy

---

## What is Capy?

Capy is a compiled C++20 library providing:
- **Abstractions** for event-driven control flows
- **Vocabulary types** and idioms for I/O programming
- **Structured concurrency** through tasks
- **Task synchronization** mechanisms (mutexes, events, strands)
- **Deterministic testing** tools

**Key Goal**: Make asynchronous programs efficient, manageable, and hard to get wrong.

---

## Capy Architecture: Three Audiences

1. **Application Developers**
   - Write tasks (coroutines) for program logic
   - Write protocol libraries (HTTP, WebSocket, etc.)

2. **Framework Authors**
   - Create task types and execution contexts
   - Manage coroutine lifecycle

3. **I/O Library Authors**
   - Implement I/O backends (epoll, io_uring, IOCP)
   - Provide concrete stream implementations

---

## Core Capy Concepts

* `Task<T>`
  - Coroutine type representing asynchronous work
  - Starts suspended, resumes when scheduled
  - Returns result of type T

*  `Stream`
   - Abstraction for I/O operations
   - Works with buffer sequences
   - Provides type-erased `any_stream` wrapper

*  `Executor`
   - Schedules and resumes tasks
   - Guarantees **same-executor invariant**
   - Dispatches or posts work safely

---

## Task Model: How A Task Runs

```
Caller → run_async(executor, task)
         ↓
     Executor resumes task
         ↓
  Task awaits I/O operation
         ↓
  I/O backend starts operation
         ↓
  Task suspends (thread is free!)
         ↓
  I/O completes on any thread
         ↓
  I/O awaitable posts task to executor
         ↓
  Executor resumes task with result
```

---

## Capy Example: Echo Server Logic

<div class="text-code-07">

```cpp
#include <boost/capy.hpp>
namespace capy = boost::capy;

capy::task<void> echo(capy::any_stream& stream)
{
    char buf[1024];
    for(;;)
    {
        // Read until error or EOF
        auto [ec, n] = co_await stream.read_some(
            capy::make_buffer(buf));
        
        if (ec == capy::cond::eof)
            co_return;
        
        // Write back to client
        auto [wec, _] = co_await capy::write(stream, 
            capy::const_buffer(buf, n));
        
        if (wec)
            throw std::system_error(wec);
    }
}
```
</div>

---

## Capy Synchronization Mechanisms

* Low-Level
  - `async_mutex`: Type-erased mutex for tasks
  - `event`: Signaling between tasks

* High-Level
  - `when_all`: Join multiple tasks
  - `when_any`: Race multiple tasks
  - `strand`: Sequential execution on same executor
  - **Same-executor guarantee**: Task always resumes on its executor

---

## Results Type: Structured Bindings

* Capy uses `results<T>` for clean error handling
  
  * `result<T>` is a type alias for a tuple of `std::error_code` and `T`

  ```cpp
  template<class... Ts>
  using results = std::tuple<std::error_code, Ts...>;
  ```

```cpp
// Error code + value
auto [ec, bytes] = co_await stream.read_some(buf);

if (ec) {
    // Handle error
}

// Or throw on error
auto [wec, _] = co_await write(stream, buf);
if (wec)
    throw std::system_error(wec);
```

---

## Starting Coroutines in Capy

Capy tasks are **lazy** - they don't execute until something drives them.

**Two mechanisms to start tasks:**
1. **Awaiting**: One coroutine awaits another using `co_await`
2. **Starting**: Non-coroutine code initiates execution using `run_async`

**Key Principle**: Non-coroutine code must explicitly start the first task in a chain.

---

## run_async: Entry Point from Non-Coroutine Code

`run_async` takes an executor and starts a task executing:

```cpp
#include <boost/capy.hpp>
namespace capy = boost::capy;

capy::task<int> compute() {
    co_return 42;
}

int main() {
    capy::thread_pool pool;
    
    // Two-call syntax: executor first, then task
    capy::run_async(pool.get_executor())(compute());
    
    pool.join();  // Wait for work to complete
}
```

---

## Two-Call Syntax: Why It Matters

* The pattern `run_async(executor)(task)` is intentional:

  1. **`run_async(executor)`** evaluated first → sets up thread-local allocator state
  2. **`task`** evaluated second → coroutine frame allocated from that allocator
  3. The callable is invoked with the task

**Important**: Always use the two-call pattern in a single expression!

```cpp
// ✓ CORRECT - single expression
capy::run_async(pool.get_executor())(compute());

// ✗ WRONG - stored wrapper loses allocator context
auto wrapper = capy::run_async(pool.get_executor());
wrapper(compute());  // Error: operator() requires rvalue
```

---

## Completion Handlers

`run_async` accepts optional completion handlers for results and exceptions:

<div class="text-code-08">

```cpp
// Result handler only
capy::run_async(ex, [](int result) {
    std::cout << "Got: " << result << "\n";
})(compute());

// Separate result and exception handlers
capy::run_async(ex,
    [](int result) { std::cout << "Result: " << result << "\n"; },
    [](std::exception_ptr ep) {
        try { 
            std::rethrow_exception(ep); 
        }
        catch (std::exception const& e) {
            std::cout << "Error: " << e.what() << "\n";
        }
    }
)(compute());
```

</div>

---

## Completion Handler Threading

Completion handlers passed to `run_async` are invoked on whatever thread the executor schedules:

```cpp
// If pool has 4 threads, the handler runs on one of those threads
capy::run_async(pool.get_executor(), [](int result) {
    // This runs on a pool thread, NOT the main thread
    update_shared_state(result);
})(compute());
```

**Important**: Don't assume completion handlers run on the original thread!

---

## run: Executor Hopping Within Coroutines

Inside a coroutine, use `run` to execute a child task on a different executor:

```cpp
capy::task<int> compute_on_pool(capy::thread_pool& pool)
{
    // This task runs on whatever executor we're already on

    // But this child task runs on the pool's executor:
    int result = co_await capy::run(pool.get_executor())(
        expensive_computation());

    // After co_await, we're back on our original executor
    co_return result;
}
```

**After co_await**: We always resume on the original executor (same-executor invariant).

---

## Executor Affinity

By default, a task inherits its **caller's executor**.

This means:
- Completions are dispatched through that executor
- Ensures thread affinity for thread-sensitive code
- Child tasks automatically inherit parent's executor

**Use Cases**:
- Running CPU-intensive work on a thread pool
- Performing I/O on an I/O-specific context
- Ensuring UI updates happen on the UI thread

---

## Stop Token Propagation

* Both `run_async` and `run` propagate **stop tokens** to tasks they start.

  * With run_async (from non-coroutine code):

  <div class="text-code-07">

  ```cpp
  std::stop_source source;
  capy::run_async(ex, source.get_token())(cancellable_task());

  // Later, to request cancellation:
  source.request_stop();
  ```
  </div>

  * With run (within coroutines):

  <div class="text-code-07">

  ```cpp
  capy::task<void> parent() {
      // Child automatically receives our stop token
      co_await capy::run(pool.get_executor())(child_task());
      
      // Or override with a different token:
      std::stop_source local;
      co_await capy::run(
          pool.get_executor(), 
          local.get_token())(child_task());
  }
  ```
  </div>

---

## Using stop tokens inside tasks

Inside a task, use co_await this_coro::stop_token to access the current stop token:

```cpp
capy::task<> cancellable_task()
{
    auto token = co_await capy::this_coro::stop_token;

    while (!token.stop_requested())
    {
        co_await do_chunk_of_work();
    }
}
```

---

## Concurrent Composition - Sequential vs Concurrent

* **Sequential** (default with `co_await`):

```cpp
capy::task<> sequential() {
    co_await task_a();  // Wait for A
    co_await task_b();  // Then wait for B
    co_await task_c();  // Then wait for C
}
```

* **Concurrent** (using `when_all`):
```cpp
capy::task<> concurrent() {
    // Run A, B, C concurrently
    co_await capy::when_all(task_a(), task_b(), task_c());
}
```

* Tasks run in parallel only on **multi-threaded executors** (not on strands). Otherwise they interleave at suspension points.

---

## when_all: Wait for All Tasks

* `when_all` starts multiple tasks concurrently and waits for **all** to complete:

<div class="text-code-08">

```cpp
capy::task<capy::results<int>> int_task() {
    co_return capy::results<int>{std::error_code(), 1};
}

capy::task<capy::results<>> void_task() {
    co_return capy::results<>{};
}

capy::task<capy::results<std::string>> string_task() {
    co_return capy::results<std::string>{std::error_code(), "hello"};
}

capy::task<> example() {
    auto [ec, a, b, c] = co_await capy::when_all(int_task(), void_task(), string_task());
    // ec == std::error_code{} (success)
    // a == 1 (int)
    // b == tuple<> (from task<results<>> / void)
    // c == "hello" (std::string)
}
```

</div>

---

## when_all: Result Type

`when_all` returns `results<R1, ..., Rn>` where each `Ri` is the flattened payload:
- `results<T>` contributes `T`
- `results<>` contributes `tuple<>`
- `results<A, B>` contributes `tuple<A, B>`

**When all children are `task<results<>>`** (void), result holds only error code:

```cpp
capy::task<> example()
{
    auto r = co_await capy::when_all(void_task_a(), void_task_b());
    if (std::get<0>(r))
    {
        // handle error
    }
}
```

---

## when_all: Error Handling

When any child returns a non-zero error code:

1. **Stop requested** for sibling tasks
2. **All tasks complete** (or respond to stop)
3. **First `ec` error code** (in completion order) is propagated

```cpp
capy::task<> example()
{
    auto [ec, a, b] = co_await capy::when_all(
        task_a(), task_b());
    
    if (ec)
        std::cerr << "Error: " << ec.message() << "\n";
}
```

---

## when_all: Exceptions

**Exceptions take priority** over `ec`. Captured and rethrown after all tasks complete:

```cpp
capy::task<capy::results<int>> might_throw(bool fail) {
    if (fail)
        throw std::runtime_error("failed");
    co_return capy::results<int>{std::error_code(), 42};
}

capy::task<> example() {
    try
    {
        co_await capy::when_all(might_throw(true), might_throw(false));
    }
    catch (std::runtime_error const& e)
    {
        // Catches the exception from the failing task
    }
}
```

---

## when_all: Stop Propagation

Well-behaved tasks should check their **stop token** and exit promptly:

```cpp
capy::task<capy::results<>> long_running()
{
    auto token = co_await capy::this_coro::stop_token;

    for (int i = 0; i < 1000; ++i)
    {
        if (token.stop_requested())
            co_return capy::results<>{};  // Exit early when sibling fails

        co_await do_iteration();
    }
    co_return capy::results<>{};
}
```

This allows graceful cancellation when any sibling fails.

---

## when_any: First-to-Succeed Wins

* `when_any` starts multiple tasks concurrently.

*  It selects the **first child that succeeds** (`!ec`) and requests stop on others:

```cpp
capy::task<> example()
{
    auto result = co_await capy::when_any(
        fetch_int(),     // task<results<int>>
        fetch_string()   // task<results<std::string>>
    );
    
    // result is std::variant<std::error_code, int, std::string>
    // index 0: all tasks failed (error_code)
    // index 1: fetch_int won (first to succeed)
    // index 2: fetch_string won (first to succeed)
}
```

---

## when_any: Important Semantics

**Errors do NOT win** - A child that returns non-zero `ec` does not win and does **not** cancel siblings.

`when_any` keeps waiting until:
- Some child **succeeds**, OR
- **All children fail**

Only when all fail does it report index 0 with `error_code` or rethrow exception.

---

## when_any: Treat Benign Errors as Wins

**Treat benign errors as wins** by wrapping the child:

```cpp
capy::task<capy::results<>> wrapped()
{
    auto [ec] = co_await inner();
    if (ec == capy::cond::canceled)
        co_return capy::results<>{};   // success
    co_return capy::results<>{ec};     // propagate other errors
}
```

---

## when_any: Lifting the ec into payload

* If we want to stop execution of other workers when one fails, we can lift the `error_code` into the payload and treat it as part of the result.
* This allows `when_any` to recognize it as a success while still propagating the error information.

```cpp
// Always succeeds; the winner's payload carries the original ec.
capy::task<capy::results<std::error_code>> wrapped()
{
    auto [ec] = co_await inner();
    co_return capy::results<std::error_code>{std::error_code(), ec};
}

// when_any(wrapped(), ...) -> variant<error_code, std::error_code, ...>
//   index 0: every child failed
//   index i: child i won; std::get<i>(result) is its original ec
```

---

## Practical Pattern: Parallel Fetch

Fetch multiple resources concurrently and combine results:

<div class="text-code-07">

```cpp
capy::task<capy::results<page_data>> fetch_page_data(std::string url)
{
    auto [ec, header, body, sidebar] = co_await capy::when_all(
        fetch_header(url),
        fetch_body(url),
        fetch_sidebar(url)
    );
    
    if (ec)
        co_return capy::results<page_data>{ec, {}};

    co_return capy::results<page_data>{std::error_code(), {
        std::move(header),
        std::move(body),
        std::move(sidebar)
    }};
}
```
</div>

All three resources fetch in parallel, then combine into one result.

---

## Practical Pattern: Fan-Out/Fan-In

Process items concurrently, then combine results:

<div class="text-code-07">

```cpp
capy::task<capy::results<int>> process_item(item i);

capy::task<int> process_all(std::vector<item> items)
{
    std::vector<capy::task<capy::results<int>>> tasks;
    for (auto const& item : items)
        tasks.push_back(process_item(item));

    auto [ec, results] = co_await capy::when_all(
        std::move(tasks));
    
    if (ec)
        co_return 0;

    int total = std::accumulate(results.begin(), results.end(), 0);

    co_return total;
}
```

</div>

Range overload: pass vector of tasks, get vector of results.

---

## when_all vs when_any: Comparison

| Feature | when_all | when_any |
|---------|----------|----------|
| **Completion** | All tasks finish | First success (or all fail) |
| **Result Type** | `results<R1, ..., Rn>` | `variant<error_code, R1, ..., Rn>` |
| **Error Code** | First error (completion order) | Only if all fail |
| **Stop Propagation** | On first error | On first success |
| **Use Case** | Collect results from independent work | Race/choose winner |

---

## ContextAwaitable Protocol

* Standard C++20 coroutines define awaiters with limited information:

  ```cpp
  void await_suspend(std::coroutine_handle<> h);
  // or
  bool await_suspend(std::coroutine_handle<> h);
  // or
  std::coroutine_handle<> await_suspend(std::coroutine_handle<> h);
  ```

* The awaiter receives **only** a coroutine handle. But real async applications need:

  - **Executor** — Where should completions be dispatched?
  - **Stop Token** — Should this operation support cancellation?
  - **Allocator** — Where should memory be allocated?

* **Solution**: Forward propagation through extended `await_suspend` signature.

---

## Two-Argument await_suspend

Capy's solution: awaitables receive an **extended `await_suspend` signature**:

```cpp
auto await_suspend(std::coroutine_handle<> h, capy::await_context const* env);
```

Parameters:
- **`h`**: The coroutine handle (standard)
- **`env`**: The execution environment containing:
  - `executor` — For dispatching completions
  - `stop_token` — For cooperative cancellation
  - `frame_allocator` — Optional memory allocator
  - `owner` — Teardown chain owner for abandonment

Returns: `void`, `bool`, or `std::coroutine_handle<>` (for symmetric transfer)

---

## ContextAwaitable Concept

A type models `ContextAwaitable` if it provides:

```cpp
struct MyAwaitable
{
    bool await_ready() const noexcept; // Standard awaiter members
    
    // Extended await_suspend with environment
    std::coroutine_handle<> await_suspend(std::coroutine_handle<> h, 
        capy::await_context const* env);
    
    result_type await_resume(); // Resume result
};
```

---

## ContextAwaitable Concept

* Any `ContextAwaitable` works with any task type that models `ContextRunnable`.

* **Benefits**:
  - **Decoupling**: Awaitables don't need to know caller's promise type
  - **Composability**: One I/O library works with any task type
  - **Type erasure**: Enables `any_stream` and other wrappers

---

## How Context Flows

* When you write `co_await child_task()` inside a task:

  ```cpp
  // Inside parent task
  co_await child_task();
  ```

* Internally:
 
  1. Promise's `await_transform` transforms awaitable into awaiter
  2. The awaiter's `await_suspend` automatically passes context:

  ```cpp
  template<class Promise>
  auto await_suspend(std::coroutine_handle<Promise> h) {
      // Forward parent's context to child
      return awaitable_.await_suspend(h, promise_.environment());
  }
  ```

**Result**: Child receives parent's executor and stop token **automatically**.

---

## Forward vs Backward Propagation

**Backward Query** (not used by Capy):
- Awaitable queries caller's promise type for context
- Creates tight coupling
- Requires knowledge of all possible task types

**Forward Propagation** (Capy's approach):
- Caller passes context down through `await_suspend`
- Loose coupling between awaitable and task type
- Explicit, top-down flow through the call chain

```
Parent Task
    ↓ (passes context down)
Child Task
    ↓ (passes context down)
I/O Awaitable
```

---

## ContextRunnable Concept

For tasks that can be **started from non-coroutine code**, the `ContextRunnable` concept refines `ContextAwaitable`:

<div class="text-code-07">

```cpp
struct MyTask
{
    // ContextAwaitable requirements (above)
    
    // Task-specific requirements:
    using promise_type = MyPromise;
    
    // Lifetime management
    std::coroutine_handle<promise_type> handle() const;
    bool release();  // Release ownership of frame
    
    // Promise must support:
    // - set_continuation(continuation const&)
    // - set_environment(await_context const*)
    // - get result / captured exception
};
```

</div>

This common API allows `run_async` and other functions to manage task lifetime generically, without knowing concrete task type.

---

## Why Forward Propagation?

**Advantages**:

1. **Decoupling** — Awaitables independent of task implementation
2. **Composability** — Any I/O library works with any task type
3. **Explicit flow** — Context flows downward, not queried upward
4. **Type erasure** — Enables `any_stream` without knowing executor type
5. **Interoperability** — Shared vocabulary for coroutine libraries

**Example**: Corosio's `tcp_socket` awaitable works with Capy's `task<T>`, custom task types, or any `ContextRunnable` implementation.

---

## Implementing a Custom I/O Awaitable

Here's the pattern for creating custom awaitables:

<div class="text-code-07">

```cpp {all}{maxHeight:'350px'}
struct my_awaitable {
    capy::await_context const* env_ = nullptr;
    capy::continuation cont_;
    result_type result_;

    bool await_ready() const noexcept {
        return false;  // Check if result immediately available
    }

    std::coroutine_handle<> await_suspend(std::coroutine_handle<> h, capy::await_context const* env) {
        env_ = env;  // Store pointer, never copy
        cont_.h = h;
        cont_.owner = env->owner;  // For teardown chain
        
        start_operation();  // Start async work
        
        return std::noop_coroutine();  // Suspend
    }

    result_type await_resume() {
        return result_;
    }

private:
    void on_completion() {
        env_->executor.post(cont_); // Resume on caller's executor, never inline
    }
};
```

</div>

---
layout: cover
background: /img/bg/bg4.jpg
---
# Boost::Corosio

---

## What is Corosio?

Corosio is a coroutine-first I/O library that:
- Implements the **ContextAwaitable protocol** from Capy
- Provides asynchronous networking primitives
- Automatically propagates executor affinity
- Works seamlessly with Capy for task management

**Key Design**: Every operation returns an awaitable, never callbacks.

---

## Platform Support

* **Operating Systems**
  - **Linux**: epoll (default), io_uring, select
  - **Windows**: IOCP
  - **macOS**: kqueue (ARM64)
  - **FreeBSD**: kqueue
  - **Linux/macOS/BSD**: select backend

* **Compilers (C++20 required)**
   - GCC 12+
   - Clang 17+
   - MSVC 14.34+ (Visual Studio 2022 17.4+)
   - Apple Clang (Xcode)
   - MinGW


---

## Corosio Features

*  Networking Primitives
   - `tcp_socket` - Asynchronous TCP client/server
   - `tcp_acceptor` - Accept incoming connections
   - `tcp_server` - Full server framework with worker pools
   - `udp_socket` - UDP datagrams (with multicast support)
   - `resolver` - Asynchronous DNS resolution

*  Local IPC
   - `local_stream_socket` / `local_stream_acceptor` - Unix domain streams
   - `local_datagram_socket` - Unix domain datagrams

---

## Corosio Features

*  Utilities
   - `stream_file` / `random_access_file` - Asynchronous file I/O
   - `delay` / `timeout` - Deadline racing and timeouts
   - `signal_set` - Asynchronous signal handling
   - `openssl_stream` / `wolfssl_stream` - TLS encryption

---

## Corosio Architecture

* Corosio sits on top of platform-specific I/O backends and provides awaitable abstractions for Capy tasks.

```
Application Layer
      ↓
Capy Tasks (coroutines)
      ↓
Corosio Awaitables (ContextAwaitable protocol)
      ↓
Platform I/O Backends
├─ Linux: epoll, io_uring, select
├─ Windows: IOCP
├─ macOS/BSD: kqueue
```

---

## Corosio Example: TCP Connect & Read

<div class="text-code-08">

```cpp {all}{maxHeight:'400px'}
#include <boost/corosio.hpp>
#include <boost/capy/task.hpp>

namespace corosio = boost::corosio;
namespace capy = boost::capy;

capy::task<void>
connect_example(corosio::io_context& ioc)
{
    corosio::tcp_socket s(ioc);
    
    // Connect with structured binding
    auto [ec] = co_await s.connect(
        corosio::endpoint(
            corosio::ipv4_address::loopback(), 8080));
    
    if (ec) {
        std::cerr << "Connect failed: " << ec.message() << "\n";
        co_return;
    }
    
    // Read data
    char buf[1024];
    auto [read_ec, n] = co_await s.read_some(
        capy::mutable_buffer(buf, sizeof(buf)));
    
    if (!read_ec)
        std::cout << "Received " << n << " bytes\n";
}
```
</div>

---

## Corosio io_context

The event loop for processing asynchronous operations:

```cpp
corosio::io_context ioc;

// Start a task on the event loop
capy::run_async(ioc.get_executor())(my_task(ioc));

// Run the event loop (blocks until all tasks complete)
ioc.run();
```

**Key Properties**
- Processes events from all sockets and timers
- Automatically propagates executor affinity
- Safe for multi-threaded use with strands
- Integrates with Capy's task synchronization

---

## Corosio Server

<div class="text-code-08">

```cpp
namespace corosio = boost::corosio;
namespace capy = boost::capy;

capy::task<void> handle_client(corosio::tcp_socket& socket)
{
    char buf[1024];
    auto [ec, n] = co_await socket.read_some(
        capy::make_buffer(buf));
    // Process and respond...
}

int main() 
{
    corosio::io_context ioc;
    
    corosio::tcp_server server(ioc);
    server.listen(corosio::ipv4_address::any(), 8080);
    server.spawn(handle_client);
    
    ioc.run();
}
```

</div>

---

## Executor Affinity Propagation

The key benefit: **Automatic executor tracking**

```cpp
capy::task<void> parent(corosio::io_context& ioc)
{
    corosio::tcp_socket s(ioc);  // Socket attached to ioc
    
    capy::task<void> child = async_read(s);  // Child gets same executor
    
    auto [ec, n] = co_await child;  // Always resumes on ioc's executor
}
```

No manual dispatch needed! The ContextAwaitable protocol ensures your coroutine resumes on the correct executor.


---

## Capy vs Corosio: What's the Difference?

| Aspect | Capy | Corosio |
|--------|------|---------|
| **Purpose** | Core abstractions & task model | Concrete I/O implementations |
| **Provides** | Tasks, executors, streams | TCP, UDP, files, signals, TLS |
| **Backend** | Protocol only (requires Corosio or custom) | Implements Capy protocol |
| **Use For** | Framework/library development | Building async applications |
| **Dependency** | Standalone | Requires Capy |

---
layout: cover
background: /img/bg/bg4.jpg
---

# Corosio Examples

---

## Echo Server

<div class="text-code-08">

```cpp
class echo_worker : public corosio::tcp_server::worker_base
{
    corosio::io_context& ctx_;
    corosio::tcp_socket sock_;
    char buf_[4096];

public:
    explicit echo_worker(corosio::io_context& ctx) : ctx_(ctx), sock_(ctx) {}

    corosio::tcp_socket& socket() override
    {
        return sock_;
    }

    void run(corosio::tcp_server::launcher launch) override
    {
        launch(ctx_.get_executor(), do_session());
    }

    capy::task<> do_session();
};
```

</div>

---

## Echo Server - Session Coroutine

```cpp
capy::task<> echo_worker::do_session()
{
    for (;;)
    {
        auto [ec, n] =
            co_await sock_.read_some(capy::mutable_buffer(buf_, sizeof buf_));

        auto [wec, wn] =
            co_await capy::write(sock_, capy::const_buffer(buf_, n));

        if (wec || ec)
            break;
    }

    sock_.close();
}
```

---

## Echo Server - Server Construction

```cpp
auto make_echo_workers(corosio::io_context& ctx, int n)
{
    std::vector<std::unique_ptr<corosio::tcp_server::worker_base>> v;
    v.reserve(n);
    for (int i = 0; i < n; ++i)
        v.push_back(std::make_unique<echo_worker>(ctx));
    return v;
}

class echo_server : public corosio::tcp_server
{
public:
    echo_server(corosio::io_context& ctx, int max_workers)
        : tcp_server(ctx, ctx.get_executor())
    {
        set_workers(make_echo_workers(ctx, max_workers));
    }
};
```

---

## Echo Server - Main Function

<div class="text-code-08">

```cpp
int main(int argc, char* argv[]) {
    int max_workers = 4; std::uint16_t port = 8888;

    corosio::io_context ioc;  // Create I/O context
    
    echo_server server(ioc, max_workers); // Create server with worker pool

    // Bind to port
    if (auto ec = server.bind(corosio::endpoint(port)); ec) {
        std::cerr << "Bind failed: " << ec.message() << "\n";
        return EXIT_FAILURE;
    }

    std::cout << "Echo server listening on port " << port << " with "
              << max_workers << " workers\n";

    server.start(); // Start accepting connections
    ioc.run();      // Run the event loop

    return EXIT_SUCCESS;
}
```

</div>

---

## Capy & Corosio Summary

* Boost::Capy Provides
  * Structured task model for concurrent programming
  * Type-erased I/O abstractions
  * Task synchronization (mutexes, events, strands)
  * Deterministic testing framework
  * Pluggable I/O backend protocol

* Boost::Corosio Provides
  * Production-grade I/O backend implementations
  * TCP/UDP networking
  * File and signal I/O
  * TLS encryption
  * Automatic executor affinity