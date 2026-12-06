# Boost.Capy and Boost.Corosio

C++20 coroutines provide language machinery for suspending and resuming
functions, but they do not prescribe a task type, an executor, an I/O API, or
a cancellation model. An application needs a library to supply those pieces.
Boost.Capy and Boost.Corosio are a complementary pair designed for that role:
Capy provides coroutine and asynchronous-programming abstractions, while
Corosio provides I/O operations that work with those abstractions.

This chapter introduces the relationship between the two libraries, shows how
to start and compose tasks, and follows a network operation from an application
coroutine down to the I/O event loop.

## The division of responsibilities

Capy is the vocabulary and coordination layer. It provides task types,
executors, stream abstractions, synchronization primitives, and algorithms for
composing concurrent tasks. A task describes work; an executor determines
where its continuations run.

Corosio is an I/O library built to integrate with Capy. It provides concrete
networking and other I/O objects, such as TCP sockets and acceptors. Its
operations are awaitable, so application code can use `co_await` instead of
managing callbacks directly.

| Concern | Capy | Corosio |
|---|---|---|
| Coroutine task and result model | Provides `task<T>` and result conventions | Uses Capy tasks in examples |
| Scheduling and task composition | Executors, `run`, `run_async`, `when_all`, `when_any` | Uses the associated executor for I/O completions |
| Generic I/O interface | Streams, buffers, and type-erased stream wrappers | Concrete socket and I/O implementations |
| Operating-system I/O | Defines integration protocols, not a platform backend | Implements I/O using platform backends |

This separation is useful when writing reusable protocol code. A protocol can
depend on Capy's stream vocabulary rather than a particular socket class, and
an I/O library can implement Capy's awaitable protocol without needing to know
the concrete type of every task that awaits it.

## Capy tasks

### A task represents asynchronous work

Capy's `task<T>` is a coroutine return type. A task returning `T` eventually
produces a value of that type; a task with no value can be written as
`task<>` (or `task<void>`, depending on the API spelling used by the code).
Unlike an ordinary function call, creating a task does not by itself mean that
the asynchronous operation has run. The task must be awaited by another task
or explicitly started from non-coroutine code.

The task model makes the call structure visible. A parent coroutine can await
a child, handle its result, and then continue, while the implementation
suspends the parent instead of blocking its thread during asynchronous work.

```{code-block} cpp
capy::task<int> calculate_value()
{
    co_return 42;
}

capy::task<> use_value()
{
    int value = co_await calculate_value();
    consume(value);
}
```

In this example, `co_await` expresses a dependency: `use_value` cannot call
`consume` until `calculate_value` completes. It does not imply that another
operating-system thread must be created. The executor and the awaited
operation determine how and where the continuation is scheduled.

### Results and errors

Capy I/O operations commonly return a tuple-like `results<Ts...>` value. Its
first element is a `std::error_code`; the remaining elements are the
operation's successful result values. Structured bindings make the convention
explicit at the call site:

```{code-block} cpp
auto [ec, bytes_read] = co_await stream.read_some(buffer);
if (ec)
{
    report_error(ec);
    co_return;
}

consume(buffer, bytes_read);
```

An operation can also report errors through exceptions when its surrounding
task or API chooses that policy. Check the contract of each operation rather
than assuming that every failure is thrown or every failure is returned as an
error code. If an error code is returned, check it before using the associated
payload.

## Starting tasks and choosing an executor

### Starting from ordinary code with `run_async`

Coroutine code starts a child by awaiting it. At the top level, however,
ordinary code needs an entry point that associates the task with an executor
and starts it. Capy's `run_async` provides that entry point:

```{code-block} cpp
#include <boost/capy.hpp>

namespace capy = boost::capy;

capy::task<int> compute()
{
    co_return 42;
}

int main()
{
    capy::thread_pool pool;

    capy::run_async(pool.get_executor())(compute());
    pool.join();
}
```

The two-call form is intentional: `run_async(executor)` returns a temporary
starter, and that starter is then invoked with the task. Keep the calls in one
expression, as shown. In particular, do not split the expression by storing
the returned starter and invoking it later; the starter's lifetime and setup
are part of this calling convention.

`join()` waits for the pool's work to finish before `main` returns. In a real
program, also decide how the application reports task failures and how it
shuts down or requests cancellation; starting a task is not a substitute for
owning its full lifetime.

### Completion handlers

`run_async` can take a completion handler for a task's returned value. It can
also take a separate handler for an exception:

```{code-block} cpp
capy::run_async(
    pool.get_executor(),
    [](int value)
    {
        std::cout << "Computed: " << value << '\n';
    },
    [](std::exception_ptr error)
    {
        try
        {
            std::rethrow_exception(error);
        }
        catch (std::exception const& e)
        {
            std::cerr << "Task failed: " << e.what() << '\n';
        }
    })(compute());
```

Completion handlers run as part of the executor's work. For a thread pool,
that generally means a pool thread, not necessarily the thread that called
`run_async`. Protect shared state accordingly, and marshal UI or other
thread-affine work back to the required executor.

### Moving work between executors with `run`

Inside a coroutine, `run` starts a child task on a selected executor:

```{code-block} cpp
capy::task<int> calculate_on_pool(capy::thread_pool& pool)
{
    int result =
        co_await capy::run(pool.get_executor())(expensive_computation());

    // The awaiting task continues with its own executor affinity.
    co_return result;
}
```

This is useful for separating I/O work from CPU-heavy work. For example, a
network task can await a calculation on a worker pool and then return to the
executor associated with its caller. Avoid assuming that `co_await` itself
means “run this on a background thread”; use an explicit executor when the
work must move.

## Executor affinity and context propagation

An executor is the scheduling context through which a task's continuation is
dispatched. In Capy's model, tasks inherit the caller's execution context by
default, and asynchronous completions are dispatched through that context.
This executor affinity helps keep related operations on the correct event
loop or thread-affine executor.

Capy's context includes more than an executor. The await context can carry a
stop token, a frame allocator, and ownership information used when tasks are
abandoned. The caller passes this context down to awaited operations rather
than requiring each operation to inspect a particular coroutine promise type.

The central integration protocols are:

* **`ContextAwaitable`**: an awaitable that accepts the coroutine handle and
  Capy's execution context when it is suspended.
* **`ContextRunnable`**: a task-like object that can be started by framework
  code as well as awaited by another coroutine. It adds the task and lifetime
  operations required by facilities such as `run_async`.

This forward flow reduces coupling. A Corosio operation can receive the
executor and cancellation context it needs without knowing the concrete
promise type of the task that called it. It also makes it possible to write
generic stream and protocol code that works with multiple compatible task
types.

For authors implementing custom awaitables, context and lifetime are closely
related. An asynchronous operation must keep its buffers and operation state
valid until completion, and it must arrange for the continuation to be posted
to the supplied executor rather than resumed from an arbitrary I/O thread.
Follow the library's awaitable protocol and ownership rules; a raw pointer to
context or a coroutine handle must not outlive the frame or operation that
owns it.

## Cancellation with stop tokens

Capy propagates stop tokens through `run_async` and `run`. A `std::stop_source`
can request cancellation, while a task retrieves its current token with
`this_coro::stop_token`:

```{code-block} cpp
capy::task<> cancellable_work()
{
    auto token = co_await capy::this_coro::stop_token;

    while (!token.stop_requested())
    {
        co_await do_one_unit_of_work();
    }

    co_return;
}
```

From non-coroutine code, pass a token when starting the task:

```{code-block} cpp
std::stop_source source;
capy::run_async(pool.get_executor(), source.get_token())(cancellable_work());

// At an appropriate shutdown or timeout point:
source.request_stop();
```

Cancellation is cooperative. Requesting stop communicates intent; it does not
forcibly interrupt arbitrary C++ code. A task should check its token at
meaningful boundaries, and awaited I/O must support cancellation if it is
expected to stop promptly while waiting. Give cleanup code a chance to run
before the owning task or its resources are destroyed.

## Composing concurrent tasks

### Sequential and concurrent composition

Ordinary sequential `co_await` expresses one dependency after another:

```{code-block} cpp
capy::task<> sequential()
{
    co_await load_header();
    co_await load_body();
    co_await load_sidebar();
}
```

When independent operations can make progress together, `when_all` expresses
that relationship directly:

```{code-block} cpp
capy::task<> concurrent()
{
    co_await capy::when_all(
        load_header(),
        load_body(),
        load_sidebar());
}
```

Concurrency is not the same thing as parallel execution. On a
single-threaded event loop, the tasks can overlap while suspended on I/O, but
only one runs at a time on that thread. Actual simultaneous CPU execution
requires an executor capable of running work on multiple threads.

### Waiting for all tasks with `when_all`

`when_all` starts its child tasks and completes when they have all finished.
The results are combined so that each child's payload is available to the
caller:

```{code-block} cpp
capy::task<capy::results<int>> fetch_count()
{
    co_return capy::results<int>{std::error_code{}, 3};
}

capy::task<capy::results<std::string>> fetch_name()
{
    co_return capy::results<std::string>{std::error_code{}, "Ada"};
}

capy::task<> show_account()
{
    auto [ec, count, name] =
        co_await capy::when_all(fetch_count(), fetch_name());

    if (ec)
    {
        report_error(ec);
        co_return;
    }

    display_account(name, count);
}
```

The tuple's first element is the combined error code. If a child reports an
error, `when_all` requests stop for its siblings, but it still waits for all
children to finish or respond to cancellation. The first reported error is
propagated; exceptions take precedence and are rethrown after the children
have completed. Consequently, child tasks should cooperate with stop requests
and should not assume that a sibling's failure immediately destroys them.

For tasks that return no payload, the combined result still carries the error
status. For a range of tasks, the range overload can collect a range of
results, which is useful for fan-out/fan-in work over a collection. In either
form, inspect the combined error before treating payloads as successful
results.

### Racing tasks with `when_any`

`when_any` is useful when several alternatives can provide an answer and the
first successful one is sufficient. It requests stop for the remaining tasks
after a child succeeds:

```{code-block} cpp
capy::task<> use_first_available()
{
    auto winner = co_await capy::when_any(
        fetch_from_primary(),
        fetch_from_replica());

    // Inspect the result alternative to determine which task succeeded.
    use_winning_value(winner);
}
```

An error is not considered a win. If one child fails, the other children keep
running; the operation completes successfully when a child succeeds, or
reports failure after all children fail. This differs from a race where the
first completion wins, regardless of whether it succeeded.

If a particular error should count as a successful outcome for racing
purposes, wrap the child and translate that condition into a success. One
approach is to return the error code as part of the successful payload:

```{code-block} cpp
capy::task<capy::results<std::error_code>> fetch_with_status()
{
    auto [ec] = co_await fetch_optional_resource();

    // This task succeeds from when_any's point of view. Its payload
    // preserves the operation's original status for the caller.
    co_return capy::results<std::error_code>{std::error_code{}, ec};
}
```

Use this deliberately: the wrapper changes which outcomes are eligible to
cancel their siblings. Keep the original error in the payload if the caller
still needs to distinguish “resource unavailable” from a successful value.

## Synchronization primitives

Capy includes both low-level and composition-oriented synchronization:

* `async_mutex` coordinates access among tasks without requiring a task to
  block an operating-system thread while it waits.
* `event` allows one task to signal another.
* `strand` serializes execution through an executor, which is useful when
  shared state must only be accessed by one task at a time.
* `when_all` and `when_any` coordinate groups of tasks.

Choose the smallest primitive that describes the dependency. For example,
use a strand when operations must be serialized, and use `when_all` when
independent tasks should make progress together. A synchronization primitive
does not make unsafe shared state safe by itself; its use must cover all
accesses that need coordination.

## Streams and buffers

Capy's stream abstraction gives protocol code a common way to read from and
write to an asynchronous byte stream. Buffer objects describe memory; they
do not own it. The storage passed to an asynchronous operation must remain
alive and unmodified as required by that operation until the operation
completes.

For example, the following coroutine reads bytes and writes them back:

```{code-block} cpp
#include <boost/capy.hpp>
#include <system_error>

namespace capy = boost::capy;

capy::task<> echo(capy::any_stream& stream)
{
    char buffer[1024];

    for (;;)
    {
        auto [read_ec, size] =
            co_await stream.read_some(capy::make_buffer(buffer));

        if (read_ec == capy::cond::eof)
            co_return;
        if (read_ec)
            throw std::system_error(read_ec);

        auto [write_ec, written] =
            co_await capy::write(
                stream,
                capy::const_buffer(buffer, size));

        if (write_ec)
            throw std::system_error(write_ec);
    }
}
```

The function keeps its buffer in the coroutine frame, so it remains alive
across each suspension. It treats end-of-stream separately from other read
errors and uses the composed `write` operation to write the data. In
production code, decide how exceptions are caught at the task boundary and
how the connection is closed during both normal completion and failure.

## Corosio: asynchronous I/O

Corosio provides concrete I/O operations that integrate with Capy's task and
context model. A socket operation returns an awaitable; when it completes,
the continuation is dispatched through the associated executor. This keeps
networking code sequential in appearance without blocking a thread for the
duration of a connect, read, or write.

The platform backend depends on the target operating system and build
configuration. The slides cover backends including epoll, io_uring, select,
IOCP, and kqueue. Check the Corosio build and platform documentation for the
backend actually available in a particular build rather than assuming every
backend is supported on every target.

The described API surface includes TCP and UDP sockets, acceptors and
servers, name resolution, local sockets, asynchronous file operations,
timers, signals, and TLS streams. These facilities make Corosio useful for
applications, while Capy's generic abstractions remain useful for reusable
protocol and framework code.

### Connecting and reading from a TCP socket

The following example connects to the loopback address, then reads from the
socket. Each operation reports its status in the result tuple:

```{code-block} cpp
#include <boost/corosio.hpp>
#include <boost/capy/task.hpp>
#include <iostream>

namespace corosio = boost::corosio;
namespace capy = boost::capy;

capy::task<> connect_and_read(corosio::io_context& ioc)
{
    corosio::tcp_socket socket(ioc);

    auto [connect_ec] = co_await socket.connect(
        corosio::endpoint(
            corosio::ipv4_address::loopback(), 8080));

    if (connect_ec)
    {
        std::cerr << "Connect failed: " << connect_ec.message() << '\n';
        co_return;
    }

    char buffer[1024];
    auto [read_ec, size] = co_await socket.read_some(
        capy::mutable_buffer(buffer, sizeof(buffer)));

    if (read_ec)
    {
        std::cerr << "Read failed: " << read_ec.message() << '\n';
        co_return;
    }

    std::cout << "Received " << size << " bytes\n";
}
```

The socket is associated with the `io_context` at construction. The
`io_context` supplies the executor and drives the outstanding I/O operations;
the coroutine must be started and the event loop run:

```{code-block} cpp
int main()
{
    corosio::io_context ioc;

    capy::run_async(ioc.get_executor())(connect_and_read(ioc));
    ioc.run();
}
```

`run()` processes scheduled work and I/O events. It is not a replacement for
task ownership: the application must still arrange orderly shutdown and make
sure started tasks complete or respond to cancellation before their
dependencies are destroyed.

### Building an echo session

A server session usually loops over reads and writes for one client. The
session owns or references its socket and keeps its working buffer alive
through each operation:

```{code-block} cpp
capy::task<> echo_session(corosio::tcp_socket& socket)
{
    char buffer[4096];

    for (;;)
    {
        auto [read_ec, size] = co_await socket.read_some(
            capy::mutable_buffer(buffer, sizeof(buffer)));

        if (read_ec == capy::cond::eof)
            co_return;
        if (read_ec)
        {
            report_error(read_ec);
            co_return;
        }

        auto [write_ec, written] = co_await capy::write(
            socket, capy::const_buffer(buffer, size));

        if (write_ec)
        {
            report_error(write_ec);
            co_return;
        }
    }
}
```

The composed `capy::write` operation is preferable to assuming that one
low-level write transfers the entire buffer. A server also needs an accept
loop, connection limits, and a policy for errors and shutdown. Corosio's
server and worker abstractions can provide that scaffolding; the exact server
construction depends on the API version and application architecture.

## Putting it together

A typical Capy/Corosio application follows this sequence:

1. Construct an I/O context and the sockets or server objects attached to it.
2. Start a top-level task on the context's executor with `run_async`.
3. Use `co_await` to express dependencies between I/O operations.
4. Use `when_all` or `when_any` when multiple tasks are independent or are
   alternatives.
5. Propagate cancellation and handle errors at clear task boundaries.
6. Run the event loop until outstanding work has completed or shutdown has
   been coordinated.

The key is that each layer has a distinct job: the coroutine describes the
control flow, Capy coordinates tasks and execution context, and Corosio
performs platform I/O. Keeping those roles separate helps make asynchronous
programs easier to compose, test, and maintain.

## When to use each library

Use Capy when you need task types, executor-aware composition, generic stream
interfaces, or synchronization primitives. Use Corosio when you need concrete
networking and I/O operations that integrate with Capy. Together they provide
a coroutine-oriented application stack; Capy can also be paired with another
I/O implementation that follows its protocols.

As with any asynchronous framework, correctness still depends on explicit
ownership, buffer lifetime, error handling, cancellation, and executor
selection. Coroutines make control flow easier to read, but they do not remove
those responsibilities.
