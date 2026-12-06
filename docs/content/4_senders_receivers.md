# Senders & Receivers

Senders and receivers are the core components of `std::execution`, a standardized asynchronous programming framework introduced in the C++26 standard.

Often compared to how iterators revolutionized synchronous algorithms by separating data from operations, senders and receivers provide a generic "async equivalent" to bridge the gap between asynchronous task graphs and execution resources like thread pools or GPUs

### The Core Concepts

This model for asynchrony is based around four key abstractions: 

* **Scheduler** - handle to an execution context (such as a thread pool, GPU, or I/O loop)
* **Sender** - object that describe asynchronous computations. Senders are **lazy** - represent work that has not yet started, and they are **composable** - they can be combined together to form larger computations.
* **Receiver** - asynchronous notification handler or callback. It receives the results of a sender's work once it completes.
* **Operation State**: When a sender and a receiver are connected, they produce an operation state
. This object encapsulates the actual work to be done and its internal state. It must remain at a stable memory address (it is non-movable) for the duration of the task.

### The Lifecycle of an Async Operation

An asynchronous operation follows a strict three-step process:

1. **Connect** - a sender is joined with a receiver using the connect() function, yielding an operation state.
2. **Start** - The work only begins when start() is called on that operation state.
3. **Complete** - Once the work finishes, the operation state notifies the receiver through one of three completion channels:
   * `set_value`: Successful completion, potentially passing multiple results
   * `set_error`: Failure, passing an exception or error code
   * `set_stopped`: Cooperative cancellation, indicating the work was abandoned without error or success

This structured lifecycle ensures that asynchronous operations are predictable, composable, and can be efficiently managed across various execution contexts.

### Why Use Senders and Receivers?

* **Composability**: Senders can be chained using adapters (like then, let_value, or when_all) to build complex, non-linear task graphs. This allows different libraries (e.g., networking and GPU processing) to interoperate without custom "glue code".
* **Efficiency**: The model is designed for zero abstraction overhead. Because the structure of the computation is known at compile time, the framework can often avoid dynamic memory allocations and unnecessary synchronization.
* **Structured Concurrency**: Senders and receivers naturally enforce structured concurrency. By explicitly defining dependencies and ensuring that parent tasks wait for child tasks, the framework eliminates common bugs like data races, deadlocks, and orphaned "fire-and-forget" tasks.
* **Generic Execution**: You can write an algorithm once and change where it runs (e.g., from a single CPU thread to a massive GPU pool) simply by swapping the scheduler.

## Schedulers

### Execution resource

A **scheduler** is a lightweight handle that represents a compute resource or a strategy for scheduling work onto an execution resource. It acts as the bridge between abstract asynchronous code and concrete hardware or system resources like thread pools, GPUs, I/O loops, or system-wide execution contexts.

Schedulers provide a uniform interface for diverse execution environments, including:
* **Thread Pools**: Managing multiple OS threads for CPU-bound tasks.
* **Hardware Interrupts**: In embedded systems, schedulers can hook into timer or priority-based interrupts.
* **Accelerators**: Offloading work to heterogeneous resources like GPUs or clusters.
* **Inline/Single Thread**: Simpler contexts like the current thread or a dedicated background thread.


### Scheduler Concept

A **scheduler** is a lightweight handle that represents a strategy for scheduling work onto an execution resource.

Since execution resources don’t necessarily manifest in C++ code, it’s not possible to program directly against their API. A scheduler is a solution to that problem: the scheduler concept is defined by a single sender algorithm, `schedule()`. This function does not perform work immediately; instead, it returns a sender. When this sender is eventually started, it completes (sends an "impulse") on an execution agent belonging to the scheduler's associated resource


```cpp
stdexec::scheduler auto sch = thread_pool.scheduler();
stdexec::sender auto snd = stdexec::schedule(sch);

// snd is a sender (see below) describing the creation of a new execution resource
// on the execution resource associated with sch

```

### Managing Work Migration

Schedulers allow developers to explicitly specify where and when work happens. By using adaptors like `starts_on` and `continues_on`, a program can move a computation from one resource (e.g., an I/O thread) to another (e.g., a GPU thread pool).

```cpp
stdexec::scheduler auto io_scheduler = ...;
stdexec::scheduler auto gpu_scheduler = ...;

stdexec::sender auto snd = stdexec::schedule(io_scheduler)
                         | stdexec::then([]{ /* do some I/O work */ })
                         | stdexec::continues_on(gpu_scheduler)
                         | stdexec::then([]{ /* do some GPU work */ });
```

## Senders

### Core nature of senders

#### Asynchronous Analog of Functions

A **sender** is an object that **describes an asynchronous computation**. It is fundamentally a **lazy value**, representing work that is defined but not yet executed until a consumer explicitly demands the result.

Senders are often described as the **async equivalent of functions**. Just as a `std::function` represents a unit of work that must be invoked to run, a sender describes a task graph that must be started to perform its work.

#### Lazy excecution

Defining or piping senders together does not trigger any background work.

Execution only begins when a sender is **connected to a receiver** (producing an **operation state**) and that state is explicitly **started**.

A sender is said to send some values if a receiver connected (`execution::connect`) to that sender will eventually receive said values.

#### Composability

 Senders are designed to be **highly composable**, allowing developers to build complex, non-linear task graphs using algorithms `like then`, `let_value`, and `when_all`.
 This composition often resembles an "onion" where each sender adaptor wraps around the previous one

```{image} ./figures/Senders-Receivers-1.png
:alt: senders-receivers
:align: center
:width: 600px
```

#### Generic Basis

Much like iterators act as the glue between containers and algorithms, senders serve as the generic glue between asynchronous task graphs and execution resources like thread pools, GPUs, or I/O loops.

### Connecting senders to receivers

#### Completion and Signaling

Similar to a traditional function, the work represented by a sender has one entry point and one exit point, usually called **completion** (or completion signal).

A typical function has two channels for completion: a **value channel** for successful results and an **error channel** for exceptions. Senders extend this model by adding a third channel for cooperative cancellation, called the **stopped channel**.

Every sender promises to eventually notify its recipient through exactly one of **three completion channels**:

1. **Value Channel - `set_value(auto... vals)`**: Indicates successful completion and can transmit zero or more result values.
2. **Error Channel - `set_error(auto err)`**: Signals a failure, transmitting a single error datum such as an exception pointer or error code.
3. **Stopped Channel - `set_stopped()`**: Represents cooperative cancellation, indicating the work was abandoned because its result was no longer needed.

More precisely, a sender can support any combination of completion channels. Some senders may complete with different set of value types, while other might complete with different types of errors.

For example, we can have a sender that has following completion signatures:
* `set_value(int)` - completes with an int value
* `set_value(std::string)` - completes with a string value
* `set_error(std::exception_ptr)` - completes with an exception pointer on error
* `set_error(std::error_code)` - completes with an error code on error
* `set_stopped()` - completes with stopped if the operation was cancelled

#### The connect() function

In the C++ `std::execution` framework, `connect()` is a core customization point object (CPO) that acts as the functional glue between the synchronous and asynchronous domains. Its primary role is to join a **sender** (the description of work) with a **receiver** (the handler for the results), producing an **operation state**.

The connect operation follows a specific protocol to prepare work for execution:

* **Creating the Operation State**: When you call `connect(sender, receiver)`, it returns an object known as the **operation state**. While a sender is a "lazy value" that only describes a task, the operation state is a concrete object that encapsulates the actual work to be done.

* **The "Onion" Model (Recursive Connection)**: In a chain of **sender adaptors** (often called a "sender onion"), calling connect on the outermost adaptor triggers a recursive process. The outer sender creates its own internal receiver and calls connect on the inner sender it wraps. This continues until the entire chain is "materialized" into a nested hierarchy of operation states that mirrors the structure of the senders.

* **Runtime vs. Compile-time**: While the structure of the task graph is often known at compile-time through template types, `connect()` itself is a runtime function. It typically copies or moves state (like function arguments or durations) from the sender into the operation state.

* **Type Compatibility**: The sender and receiver passed to `connect()` must be compatible. Specifically, the receiver must provide handlers for every completion signature (value, error, and stopped) that the sender might produce

* **Async Lifetime**:  Calling connect does not start the work. It merely prepares the "latent execution". The operation only begins when the `start()` function is explicitly called on the resulting operation state. Once `connect()` is called, the resulting operation state must be kept alive until the asynchronous operation completes. This is because the operation state encapsulates the work and its internal state, and it is non-movable to ensure stability during execution.


End-users rarely call connect directly. Instead, it is invoked "under the hood" by sender consumers. For example:
* `sync_wait(snd)`: Internally creates a receiver with a mutex and condition variable, calls connect to get the operation state, and then calls start while blocking the current thread.
* `start_detached(snd)`: Connects a sender to a receiver that manages its own lifetime and triggers execution in the background.
* Coroutines: When a coroutine `co_await`s a sender, the connect operation is used to hook the sender up to the coroutine's internal machinery so it can be resumed when the work finishes.

The way user code is expected to interact with senders is by using **sender algorithms**: 

```cpp
execution::scheduler auto sch = thread_pool.scheduler();

execution::sender auto snd = execution::schedule(sch);

execution::sender auto continuation = execution::then(snd, []{
    std::fstream file{ "result.txt" };
    file << compute_result;
});

this_thread::sync_wait(continuation); // calls connect() and start internally
// at this point, continuation has completed execution
```

### Multi-shot vs. Single-shot senders

A **single-shot sender** can only be connected to a receiver at most once. Its implementation of `execution::connect()` only has overloads for an rvalue-qualified sender. Callers must pass the sender as an rvalue to the call to `execution::connect()`, indicating that the call consumes the sender.

A **multi-shot sender** can be connected to multiple receivers and can be launched multiple times. 
Multi-shot senders customise `execution::connect()` to accept an lvalue reference to the sender. Callers can indicate that they want the sender to remain valid after the call to `execution::connect()` by passing an lvalue reference to the sender to call these overloads. Multi-shot senders should also define overloads of `execution::connect()` that accept rvalue-qualified senders to allow the sender to be also used in places where only a single-shot sender is required.

### Sender algorithms

With senders, users can describe generic execution pipelines and graphs, and then run them on and across a variety of different schedulers. 

`std::execution` framework incudes a rich set of **sender algorithms** that that can be used as primitives for buiding more complex asynchronous computations. These algorithms can be categorized into three main categories:

* **Sender Factories**: They produce senders without requiring any other senders. For example, `execution::schedule(scheduler)` creates a sender that represents the scheduling of work on a given scheduler.
  
* **Sender Adaptors**: Given one or more senders, they return senders based on the provided senders. For example, `execution::then(sender, func)` returns a sender that represents the execution of `func` after the completion of `sender`.

* **Sender Consumers**, They consume senders but don’t produce any senders. For example, `this_thread::sync_wait(sender)` starts the work represented by `sender` and blocks the current thread until it completes, returning the result.

### Execution resource transitions

During asynchronous computations, it is often necessary to transition work from one execution resource to another. For example, you might want to perform some I/O work on an I/O thread pool and then transition to a GPU thread pool for compute-intensive work.

In `std::execution` all execution resource transitions must be explicit. Running user code anywhere but where they defined it to run must be considered a bug.

The `execution::continues_on(snd, sch)` sender adaptor performs a transition from one execution resource to another:

```cpp
execution::scheduler auto sch1 = ...;
execution::scheduler auto sch2 = ...;

execution::sender auto snd1 = execution::schedule(sch1);
execution::sender auto then1 = execution::then(snd1, []{
    std::cout << "I am running on sch1!\n";
});

// explicit transition from sch1 to sch2
execution::sender auto snd2 = execution::continues_on(then1, sch2);
execution::sender auto then2 = execution::then(snd2, []{
    std::cout << "I am running on sch2!\n";
});

this_thread::sync_wait(then2);
```

### Forking a sender

Any non-trivial program will eventually want to fork a chain of senders into independent streams of work, regardless of whether they are single-shot or multi-shot. For instance, an incoming event to a middleware system may be required to trigger events on more than one downstream system. This requires that we provide well defined mechanisms for making sure that connecting a sender multiple times is possible and correct.

The `split` sender adaptor facilitates connecting to a sender multiple times, regardless of whether it is single-shot or multi-shot:

```cpp
auto some_algorithm(execution::sender auto&& input) 
{
    execution::sender auto multi_shot = execution::split(input);
    // "multi_shot" is guaranteed to be multi-shot,
    // regardless of whether "input" was multi-shot or not

    return when_all(
      then(multi_shot, [] { std::cout << "First continuation\n"; }),
      then(multi_shot, [] { std::cout << "Second continuation\n"; })
    );
}
```

### Joining senders

During asynchronous computations, it is often necessary to join multiple independent senders together. For example, you might want to wait for the results of multiple independent network requests before proceeding with a computation.

`when_all(input_sndrs...)` is a sender adaptor that returns a sender that completes when the last of the input senders completes. It sends a pack of values, where the elements of said pack are the values sent by the input senders, in order. `when_all` returns a sender that also does not have an associated scheduler.

```cpp
static_thread_pool thread_pool{8};

auto to_upper = [](const std::string& text) -> std::string {
    //...
};

auto to_lower = [](const std::string& text) -> std::string {
    //...
};

scheduler auto sch = thread_pool.get_scheduler();

sender auto common = just("Hello World!"s) | split();

sender auto pipe_1 = starts_on(sch, common) | then(to_upper);
sender auto pipe_2 = starts_on(sch, common) | then(to_lower);

sender auto results = when_all(pipe_1, pipe_2);

auto [upper, lower] = sync_wait(std::move(results)).value();
```

### Support for cancellation

Senders are often used in scenarios where the application may be concurrently executing multiple strategies for achieving some program goal. When one of these strategies succeeds (or fails) it may not make sense to continue pursuing the other strategies as their results are no longer useful.

For example, we may want to try to simultaneously connect to multiple network servers and use whichever server responds first. Once the first server responds we no longer need to continue trying to connect to the other servers.

Ideally, in these scenarios, we would somehow be able to request that those other strategies stop executing promptly so that their resources (e.g. cpu, memory, I/O bandwidth) can be released and used for other work.

The ability to be able to cancel in-flight operations is fundamental to supporting some kinds of generic concurrency algorithms.

For example:

* a `when_all(ops...)` algorithm should cancel other operations as soon as one operation fails

* a `first_successful(ops...)` algorithm should cancel the other operations as soon as one operation completes successfully

* a generic `timeout(src, duration)` algorithm needs to be able to cancel the src operation after the timeout duration has elapsed.

* a `stop_when(src, trigger)` algorithm should cancel src if trigger completes first and cancel trigger if src completes first


For example, we can compose the algorithms mentioned above so that child operations are cancelled when any one of the multiple cancellation conditions occurs:

```cpp
sender auto composed_cancellation_example(auto query) 
{
  return stop_when(
    timeout(
      when_all(
        first_successful(
          query_server_a(query),
          query_server_b(query)),
        load_file("some_file.jpg")),
      5s),
    cancelButton.on_click());
}
```

In this example, if we take the operation returned by `query_server_b(query)`, this operation will receive a stop-request when any of the following happens:

* `first_successful` algorithm will send a stop-request if `query_server_a(query)` completes successfully

* `when_all` algorithm will send a stop-request if the `load_file("some_file.jpg")` operation completes with an error or stopped result.

* `timeout` algorithm will send a stop-request if the operation does not complete within 5 seconds.

* `stop_when` algorithm will send a stop-request if the user clicks on the "Cancel" button in the user-interface.

* the parent operation consuming the `composed_cancellation_example()` sends a stop-request

Note that within this code there is no explicit mention of cancellation, stop-tokens, callbacks, etc. yet the example fully supports and responds to the various cancellation sources.

### Pipes

To facilitate an intuitive syntax for composition, most sender adaptors are *pipeable*; they can be composed (*piped*) together with `operator|`. This mechanism is similar to the `operator|` composition that C++ range adaptors support and draws inspiration from piping in *nix shells. Pipeable sender adaptors take a sender as their first parameter and have no other sender parameters.

`a | b` will pass the sender `a` as the first argument to the pipeable sender adaptor `b`. Pipeable sender adaptors support partial application of the parameters after the first. For example, all of the following are equivalent:

```cpp
execution::bulk(snd, N, [] (std::size_t i, auto d) {});
execution::bulk(N, [] (std::size_t i, auto d) {})(snd);
snd | execution::bulk(N, [] (std::size_t i, auto d) {});
```

Exmaple

`````{tab-set}
````{tab-item} Function call (nested)

```cpp
auto snd = execution::then(
             execution::continues_on(
               execution::then(
                 execution::continues_on(
                   execution::then(
                     execution::schedule(thread_pool.scheduler())
                     []{ return 123; }),
                   cuda::new_stream_scheduler()),
                 [](int i){ return 123 * 5; }),
               thread_pool.scheduler()),
             [](int i){ return i - 5; });
auto [result] = this_thread::sync_wait(snd).value();
// result == 610

```

````

````{tab-item} Function call (named temporaries)

```cpp
auto snd0 = execution::schedule(thread_pool.scheduler());
auto snd1 = execution::then(snd0, []{ return 123; });
auto snd2 = execution::continues_on(snd1, cuda::new_stream_scheduler());
auto snd3 = execution::then(snd2, [](int i){ return 123 * 5; })
auto snd4 = execution::continues_on(snd3, thread_pool.scheduler())
auto snd5 = execution::then(snd4, [](int i){ return i - 5; });
auto [result] = *this_thread::sync_wait(snd4);
// result == 610
```

````

````{tab-item} Pipe


```cpp
auto snd = execution::schedule(thread_pool.scheduler())
         | execution::then([]{ return 123; })
         | execution::continues_on(cuda::new_stream_scheduler())
         | execution::then([](int i){ return 123 * 5; })
         | execution::continues_on(thread_pool.scheduler())
         | execution::then([](int i){ return i - 5; });
auto [result] = this_thread::sync_wait(snd).value();
// result == 610
```

````

`````

Certain sender adaptors are not pipeable, because using the pipeline syntax can result in confusion of the semantics of the adaptors involved. Specifically, the following sender adaptors are not pipeable.

* `execution::when_all` and `execution::when_all_with_variant`: Since this sender adaptor takes a variadic pack of senders, a partially applied form would be ambiguous with a non partially applied form with an arity of one less.

* `execution::on`: This sender adaptor changes how the sender passed to it is executed, not what happens to its result, but allowing it in a pipeline makes it read as if it performed a function more similar to transfer.

<!-- ### Range of senders - async sequence of data

Senders represent a single unit of asynchronous work. In many cases though, what is being modelled is a sequence of data arriving asynchronously, and you want computation to happen on demand, when each element arrives. A range of senders would allow you to model such input as keystrokes, mouse movements, sensor readings, or network requests.

Given some expression `R` that is a range of senders, consider the following in a coroutine that returns an async generator type:

```cpp
for (auto snd : R) {
  if (auto opt = co_await execution::stopped_as_optional(std::move(snd)))
    co_yield fn(*std::move(opt));
  else
    break;
}
``` 
-->

### All awaitable are senders

All generally awaitable types automatically model the sender concept. The adaptation is transparent and happens in the sender customization points, which are aware of awaitables. (By "generally awaitable" we mean types that don’t require custom `await_transform` trickery from a promise type to make them awaitable.)

For an example, imagine a coroutine type called `Task<T>` that knows nothing about senders. It doesn’t implement any of the sender customization points. Despite that fact, and despite the fact that the `this_thread::sync_wait` algorithm is constrained with the sender concept, the following would compile and do what the user wants:

```cpp
Task<int> do_some_async_work();

int main() 
{
    // OK, awaitable types satisfy the requirements for senders:
    auto o = this_thread::sync_wait(do_some_async_work());
}
```

Since awaitables are senders, writing a sender-based asynchronous algorithm is trivial if you have a coroutine task type: implement the algorithm as a coroutine. If you are not bothered by the possibility of allocations and indirections as a result of using coroutines, then there is no need to ever write a sender, a receiver, or an operation state.

### Senders can be awaitable

If you choose to implement your sender-based algorithms as coroutines, you’ll run into the issue of how to retrieve results from a passed-in sender. This is not a problem. If the coroutine type opts in to sender support -- trivial with the `execution::with_awaitable_senders` utility -- then a large class of senders are transparently awaitable from within the coroutine.

```cpp
template<class S>
    requires single-sender<S&> // see [exec.as.awaitable]
task<single-sender-value-type<S>> retry(S s) {
    for (;;) {
        try {
            co_return co_await s;
        } 
        catch(...) {
        }
    }
}
```

## Receivers

A receiver is a callback that supports more than one channel. In fact, it supports three of them:

* `set_value`, which is the moral equivalent of an operator() or a function call, which signals successful completion of the operation its execution depends on;

* `set_error`, which signals that an error has happened during scheduling of the current work, executing the current work, or at some earlier point in the sender chain; and

* `set_stopped`, which signals that the operation completed without succeeding (`set_value`) and without failing (`set_error`). This result is often used to indicate that the operation stopped early, typically because it was asked to do so because the result is no longer needed.

```{image} ./figures/Receiver.png
:alt: receiver
:align: center
:width: 90%
```

Once an async operation has been started exactly one of these functions must be invoked on a receiver before it is destroyed.

```{note}
While the receiver interface may look novel, it is in fact very similar to the interface of `std::promise`, which provides the first two signals as `set_value()` and `set_exception()`, and it’s possible to emulate the third channel with lifetime management of the promise.
```

Receivers are what is passed as the second argument to `execution::connect`.

### Requirements for receivers

C++26 defines a concept for a receiver. A type `R` models the receiver concept if:

* it is movable and copyable;
* have an inner type alias named `receiver_concept` that is equal to `receiver_t` (or a derived type)
* provides information about environment - `std::execution::get_env(R)` must be callable to retrieve the environment associated with the receiver

### Connecting senders to receivers

A sender can be connected to a receiver using the `execution::connect` function. This function takes a sender and a receiver as arguments and returns an operation state. The operation state represents the work that will be performed when the sender is started, and it ensures that one of the completion operations will be called on the receiver when the work is done.

Formally, we can connect a sender `S` to a receiver `R` if the following conditions are met:
* `R` models the receiver concept
* `std::execution::connect(S, R)` is well-formed and returns an object that models the `operation_state` concept.

## Environments

An environment supplies contextual information to an asynchronous operation.
It is a **queryable object**: code asks it for a property such as a stop token,
an allocator, or a scheduler. The property is not a completion signal or a value
produced by the sender.

The examples use the checked-out NVIDIA stdexec implementation, with
`namespace ex = stdexec;`.

In C++26, sender/receiver facilities are in `std::execution`, while standard
stop-token types are in `std`. The examples deliberately use this checkout's
`stdexec` API and its names, not an assumption that replacing `ex` with
`std::execution` is sufficient. Each example is either a complete program or
explicitly marked as a sequence of fragments to combine into one program.

### Direction of information flow

After a sender is connected to a receiver, the sender can inspect the
receiver's environment:

1. `ex::get_env(receiver)` obtains an environment.
2. A query object such as `ex::get_stop_token` asks the environment for a
   property.
3. If the operation supports cancellation, it checks the returned token or
   registers a callback and decides how to respond.

The receiver's environment describes the context in which the operation
runs. A sender can also expose an environment of its own attributes through
`get_env(sender)`; it is not the same as the receiver environment used for
the stop-token query in these examples.

In a chain, adaptors typically forward or modify the environment they expose
to their upstream sender. Thus, environment queries travel **toward the
beginning** of the chain; completion signals travel **toward the final
receiver**. These are separate mechanisms:

```{image} ./figures/Senders-Receivers-Env.svg
:alt: receiver
:align: center
:width: 90%
```

Requesting stop is cooperative: it does not automatically interrupt work or
send `set_stopped`. A sender can finish with a value, error, or stopped,
depending on its behavior and timing.

### Querying an environment

An environment may answer many different queries. The following are examples
available in this stdexec checkout, including related queries on sender
attributes and schedulers:

| Query | What it asks for |
| --- | --- |
| `ex::get_stop_token` | A token the operation can use to observe a stop request. |
| `ex::get_allocator` | An allocator associated with the environment, for operations that use it. |
| `ex::get_scheduler` | A scheduler associated with the environment. |
| `ex::get_delegation_scheduler` | A scheduler for work delegated by an operation. |
| `ex::get_domain` | An execution domain used to select sender customization or transformation. |
| `ex::get_completion_scheduler<ex::set_value_t>` | The completion scheduler associated with a sender's value completion; the completion tag selects the channel. This is typically queried on sender attributes, rather than a receiver environment. |
| `ex::get_forward_progress_guarantee` | The forward-progress guarantee of a scheduler's execution resource. This is queried on the scheduler itself. |

These are not properties every environment must provide. Each query has its
own rules: in particular, `get_stop_token` has a fallback, whereas queries
such as `get_allocator` or `get_scheduler` need a suitable provider. An
environment may also support application-defined queries.

#### How the stop-token query works

In this stdexec implementation, `ex::get_stop_token(env)` calls a matching
`env.query(ex::get_stop_token_t{})` if the environment provides one. The tag
type selects the requested property; an environment can overload `query` for
different tags. `ex::get_stop_token` requires a non-throwing query that returns
a valid stoppable token.

If the stop-token query is not supplied, `ex::get_stop_token` returns an
`ex::never_stop_token`. It always reports that stopping is impossible. A member
named `get_stop_token()` alone is not the query customization used here.

#### Example: custom receiver and `write_env`

The following fragments form **one complete program**. Put them in the same
source file, in order. The sender checks for a stop request once, at `start()`.
Begin with the headers and namespace alias:

```cpp
#include <stdexec/execution.hpp>
#include <cassert>
#include <exception>
#include <stop_token>
#include <utility>

namespace ex = stdexec;
```

First define the sender. `connect` stores the receiver in an operation state;
`start` queries that receiver's environment and sends exactly one completion.
If stop has been requested, it sends `set_stopped`; otherwise it sends `42`.

```cpp
struct AnswerSender {
    using sender_concept = ex::sender_t;
    using completion_signatures = ex::completion_signatures<
        ex::set_value_t(int), ex::set_stopped_t()>;

    template <class Receiver>
    struct Operation {
        Receiver receiver;

        void start() noexcept {
            auto token = ex::get_stop_token(ex::get_env(receiver));
            if (token.stop_requested()) {
                ex::set_stopped(std::move(receiver));
            } else {
                ex::set_value(std::move(receiver), 42);
            }
        }
    };

    template <class Receiver>
    auto connect(Receiver receiver) const {
        return Operation<Receiver>{std::move(receiver)};
    }
};
```

Next define a receiver and the result it writes. Here the receiver is also its
own environment: `get_env()` returns a copy, and `query` supplies its token.
The result pointer lets the caller inspect which completion arrived.

```cpp
struct Result {
    int value = -1;
    bool stopped = false;
};

struct Receiver {
    using receiver_concept = ex::receiver_t;

    std::stop_token token;
    Result* result;

    auto get_env() const noexcept { return *this; }
    auto query(ex::get_stop_token_t) const noexcept { return token; }

    void set_value(int value) noexcept { result->value = value; }
    void set_stopped() noexcept { result->stopped = true; }
    void set_error(std::exception_ptr) noexcept { std::terminate(); }
};
```

Connect and start two direct operations. The first source has no stop request,
so the receiver gets `42`; the second has already requested stop, so the
receiver gets `set_stopped`. Each operation state stays alive until after its
synchronous completion.

```cpp
void test_direct_receiver() {
    std::stop_source live_source;
    Result success;
    auto successful_operation =
        ex::connect(AnswerSender{}, Receiver{live_source.get_token(), &success});
    ex::start(successful_operation);
    assert(success.value == 42);
    assert(!success.stopped);

    std::stop_source source;
    source.request_stop();

    Result result;
    auto operation = ex::connect(AnswerSender{}, Receiver{source.get_token(), &result});
    ex::start(operation);
    assert(result.stopped);
    assert(result.value == -1);
}
```

Finally, inject the token with `write_env` instead of writing a receiver for
this operation. `ex::prop` constructs an environment with one query/value
pair. `sync_wait` supplies the terminal receiver:

```cpp
void test_write_env() {
    std::stop_source source;
    source.request_stop();
    bool then_called = false;
    auto sender = AnswerSender{}
        | ex::then([&](int value) {
              then_called = true;
              return value;
          })
        | ex::upon_stopped([] { return 0; })
        | ex::write_env(ex::prop{ex::get_stop_token, source.get_token()});

    auto [value] = ex::sync_wait(std::move(sender)).value();
    assert(value == 0);
    assert(!then_called);
}

int main() {
    test_direct_receiver();
    test_write_env();
}
```

For the second operation, the requested token reaches `AnswerSender` and its
`set_stopped` passes through `then` without invoking the value function.
`upon_stopped` handles the signal and turns it into `set_value(0)`, so
`sync_wait` returns a value. Without `upon_stopped`, a stopped completion makes
`sync_wait` return an empty optional; an error is rethrown.

#### Combining and reading environments

`write_env` combines its supplied environment with the downstream receiver's
environment. For a property supplied by both, its supplied property takes
precedence. Placement matters: it affects the environment seen **upstream** of
the adaptor, not arbitrary senders elsewhere. The following program also
demonstrates `read_env`, which produces a sender that reads a query when it
starts. Reading a stop token does not itself produce a stopped completion.

```cpp
#include <stdexec/execution.hpp>
#include <cassert>
#include <stop_token>
#include <utility>

namespace ex = stdexec;

template <class Token>
bool read_requested(Token token) {
    auto sender = ex::read_env(ex::get_stop_token)
        | ex::then([](auto t) { return t.stop_requested(); })
        | ex::write_env(ex::prop{ex::get_stop_token, token});
    auto [requested] = ex::sync_wait(std::move(sender)).value();
    return requested;
}

int main() {
    std::stop_source shared;
    assert(!read_requested(shared.get_token()));
    shared.request_stop();
    assert(read_requested(shared.get_token()));

    ex::inplace_stop_source inplace;
    inplace.request_stop();
    assert(read_requested(inplace.get_token()));
    assert(!read_requested(ex::never_stop_token{}));

    auto default_query = ex::read_env(ex::get_stop_token)
        | ex::then([](auto token) { return token.stop_requested(); });
    auto [default_requested] = ex::sync_wait(std::move(default_query)).value();
    assert(!default_requested);

    // The write_env nearest to read_env wins for the same property.
    auto overridden = ex::read_env(ex::get_stop_token)
        | ex::then([](auto token) { return token.stop_requested(); })
        | ex::write_env(ex::prop{ex::get_stop_token, ex::never_stop_token{}})
        | ex::write_env(ex::prop{ex::get_stop_token, shared.get_token()});
    auto [requested] = ex::sync_wait(std::move(overridden)).value();
    assert(!requested);
}
```

Here the `inplace` source outlives the sender, its operation, and its token.
An operation must not retain an in-place token beyond its source's lifetime.
More generally, any environment holding references or pointers must not
outlive the objects they refer to.

### Controlling and handling stopped operations

These adaptors act at different points: `unstoppable` changes the stop token
seen upstream, while `upon_stopped` and `let_stopped` handle a stopped
completion arriving from upstream. The spelling is `upon_stopped`, with one
`p` after `u`.

#### `unstoppable`: mask a stop request upstream

In this stdexec checkout, `ex::unstoppable` is a pipeable adaptor **object**:
use `sender | ex::unstoppable` or `ex::unstoppable(sender)`, not
`ex::unstoppable()`. It is equivalent to supplying
`ex::prop{ex::get_stop_token, ex::never_stop_token{}}` with `write_env`.

The following complete program shows the difference between masking a request
and handling a stopped completion:

```cpp
#include <stdexec/execution.hpp>
#include <cassert>
#include <stop_token>
#include <utility>

namespace ex = stdexec;

int main() {
    std::stop_source source;
    source.request_stop();

    auto query_token = ex::read_env(ex::get_stop_token)
        | ex::then([](auto token) { return token.stop_requested(); });

    auto exposed = query_token
        | ex::write_env(ex::prop{ex::get_stop_token, source.get_token()});
    auto [requested] = ex::sync_wait(std::move(exposed)).value();
    assert(requested);

    auto masked = query_token
        | ex::unstoppable
        | ex::write_env(ex::prop{ex::get_stop_token, source.get_token()});
    auto [masked_requested] = ex::sync_wait(std::move(masked)).value();
    assert(!masked_requested);

    auto still_stopped = ex::just_stopped() | ex::unstoppable;
    auto recovered = std::move(still_stopped) | ex::upon_stopped([] { return 7; });
    auto [value] = ex::sync_wait(std::move(recovered)).value();
    assert(value == 7);
}
```

In `masked`, the request is still present in `source`, but the query upstream
of `unstoppable` sees `never_stop_token`. Placement matters: a closer upstream
environment override can supply another token. This does **not** make every
operation incapable of stopping: `just_stopped()` explicitly sends
`set_stopped`, and `unstoppable` forwards that completion unchanged.

#### `upon_stopped`: produce a replacement value

`ex::upon_stopped` calls a no-argument function when its input completes with
`set_stopped`. A non-void result becomes `set_value(result)`; a `void` result
becomes `set_value()`. Value and error completions pass through without calling
the function. If the function throws, the adaptor completes with an error.

```cpp
#include <stdexec/execution.hpp>
#include <cassert>
#include <utility>

namespace ex = stdexec;

int main() {
    bool called = false;
    auto recovered = ex::just_stopped()
        | ex::upon_stopped([&] {
              called = true;
              return 7;
          });
    auto [value] = ex::sync_wait(std::move(recovered)).value();
    assert(called);
    assert(value == 7);

    called = false;
    auto success = ex::just(42)
        | ex::upon_stopped([&] {
              called = true;
              return 7;
          });
    auto [unchanged] = ex::sync_wait(std::move(success)).value();
    assert(!called);
    assert(unchanged == 42);
}
```

#### `let_stopped`: start a replacement sender

`ex::let_stopped` also invokes a no-argument function on `set_stopped`, but
the function must **return a sender**. The adaptor connects and starts that
sender, and its completion becomes the result. The replacement can itself
complete with a value, an error, or stopped; it is not automatically
unstoppable. Value and error completions from the original sender pass through.

```cpp
#include <stdexec/execution.hpp>
#include <cassert>
#include <utility>

namespace ex = stdexec;

int main() {
    bool fallback_started = false;
    auto recovered = ex::just_stopped()
        | ex::let_stopped([&] {
              return ex::just(40)
                  | ex::then([&](int value) {
                        fallback_started = true;
                        return value + 2;
                    });
          });
    auto [value] = ex::sync_wait(std::move(recovered)).value();
    assert(fallback_started);
    assert(value == 42);

    bool fallback_created = false;
    auto success = ex::just(9)
        | ex::let_stopped([&] {
              fallback_created = true;
              return ex::just(42);
          });
    auto [unchanged] = ex::sync_wait(std::move(success)).value();
    assert(!fallback_created);
    assert(unchanged == 9);
}
```

Use `upon_stopped` for a synchronous replacement value and `let_stopped` when
recovery itself is expressed as a sender, possibly asynchronous. If recovery
must ignore a downstream stop request, apply `ex::unstoppable` deliberately to
that replacement sender; do not assume `let_stopped` masks the request.

### Stop-token implementations

| Token | Source and callback | Ownership and use |
| --- | --- | --- |
| `std::stop_token` | `std::stop_source`, `std::stop_callback` | Shared stop state. Copies of source and token share ownership; useful when lifetimes are not strictly nested. Available since C++20. |
| `ex::inplace_stop_token` | `ex::inplace_stop_source`, `ex::inplace_stop_callback` | The state lives inside the source; tokens and callbacks do not own it. The source must outlive all uses of its tokens and callbacks. |
| `ex::never_stop_token` | No source; an associated callback type exists for generic code | Always reports that stopping is impossible. This is the default when `get_stop_token` has no customization. |

C++26 specifies `std::inplace_stop_source`, `std::inplace_stop_token`,
`std::inplace_stop_callback`, and `std::never_stop_token`. The `ex::` names
above are provided by this stdexec checkout and may be usable before the
standard library supplies the C++26 types. `ex::stoppable_token` describes the
interface, not one particular token implementation. This checkout also adapts
`std::stop_token` for generic stop-callback use.

#### Polling versus callbacks

Polling is appropriate when work has natural checkpoints. The example sender
checks only once; a stop request made after that check does not retroactively
cancel it. Longer operations may check at multiple safe points.

For an operation that needs notification while waiting, register a callback
and keep the callback object alive for the registration period. This standalone
example exercises both shared and in-place callback types:

```cpp
#include <stdexec/execution.hpp>
#include <cassert>
#include <stop_token>

namespace ex = stdexec;

int main() {
    std::stop_source shared;
    bool shared_called = false;
    {
        std::stop_callback callback{shared.get_token(), [&]() noexcept {
            shared_called = true;
        }};
        shared.request_stop();
        assert(shared_called);
    }

    ex::inplace_stop_source inplace;
    bool inplace_called = false;
    {
        auto on_stop = [&]() noexcept { inplace_called = true; };
        ex::inplace_stop_callback<decltype(on_stop)> callback{inplace.get_token(), on_stop};
        inplace.request_stop();
        assert(inplace_called);
    }
}
```

Registration can invoke the callback immediately if stop was already
requested; otherwise the first `request_stop()` invokes registered callbacks.
Callbacks may run on another thread, so shared data needs appropriate
synchronization. The flags above are safe because each request and its callback
run synchronously on the same thread. Callback destruction deregisters it and
may wait for a callback running concurrently. A real asynchronous operation
must coordinate callback lifetime, work completion, and exactly one terminal
completion.

## Operation states

An operation state is an object that represents work. Unlike senders, it is not a chaining mechanism; instead, it is a concrete object that packages the work described by a full sender chain, ready to be executed. An operation state is neither movable nor copyable, and its interface consists of a single algorithm: `start`, which serves as the submission point of the work represented by a given operation state.

```{note}
If senders describes an asychronous task, an operation state encapsulates the actual work, including the receiver's role in the entire process. The operation state is the "thing" that gets started, and it is responsible for ensuring that the appropriate completion signal is sent to the receiver when the work finishes.
```
There are a few key properties of operation state that are important to understand:
* Operation state cannot be moved or copied. This is because they often contain internal state that must remain at a stable memory address for the duration of the asynchronous operation. This design choice ensures that the operation state can safely manage resources and maintain its integrity throughout its lifecycle.
* The object must not be destroyed until the asynchronous operation it represents has completed. This is because the operation state is responsible for ensuring that the appropriate completion signal is sent to the receiver when the work finishes. If the operation state were destroyed prematurely, it could lead to undefined behavior, such as dangling pointers or missed completion signals.

## execution::connect

`execution::connect` is a customization point which **connects senders with receivers**, resulting in an operation state that will ensure that if start is called that one of the completion operations will be called on the receiver passed to connect.

```{image} ./figures/connect.png
:alt: connect
:align: center
:width: 500px
```

```cpp
execution::sender auto snd = some input sender;
execution::receiver auto rcv = some receiver;
execution::operation_state auto state = execution::connect(snd, rcv);

execution::start(state);
// at this point, it is guaranteed that the work represented by state has been submitted
// to an execution resource, and that execution resource will eventually call one of the
// completion operations on rcv

// operation states are not movable, and therefore this operation state object must be
// kept alive until the operation finishes
```

## Asynchronous scopes

Asynchronous scopes provide a mechanism for structured concurrency: they define a region of code where multiple asynchronous operations can be spawned, and ensure that all spawned work completes before the scope exits. This prevents common concurrency bugs like orphaned tasks or premature cleanup of resources.

An asynchronous scope is typically implemented through a `counting_scope` or similar primitive that tracks the number of active operations and ensures orderly shutdown.

### The counting_scope pattern

A `counting_scope` maintains a count of active operations:

```cpp
#include <stdexec/execution.hpp>

namespace ex = stdexec;

int main() {
    // Create an asynchronous scope
    ex::counting_scope scope;

    // Spawn a task into the scope
    ex::spawn(ex::just(42)
        | ex::then([](int value) {
              std::cout << "Task 1: " << value << "\n";
              return value * 2;
          }),
        scope);

    // Spawn another task
    ex::spawn(ex::just(10)
        | ex::then([](int value) {
              std::cout << "Task 2: " << value << "\n";
              return value + 5;
          }),
        scope);

    // Wait for all spawned tasks to complete
    ex::sync_wait(scope.on_empty());

    std::cout << "All tasks completed\n";
}
```

### Key properties of asynchronous scopes

**Structured concurrency**: All child tasks must complete before the scope exits. This is enforced automatically; the scope tracks active operations and blocks (or signals completion) only when all are done.

**Non-blocking spawn**: Calling `spawn()` does not block. It enqueues the work and returns immediately, allowing you to spawn multiple tasks in rapid succession.

**on_empty() signal**: The `on_empty()` member function returns a sender that completes when the scope becomes empty—that is, when all spawned tasks have finished.

**Exception safety**: If a spawned task completes with an error, the scope captures that error. When you await `on_empty()`, the error is propagated, ensuring error conditions are not silently ignored.

### Coordinating with the scope

A typical pattern is to spawn tasks and then await the scope's empty signal:

```cpp
#include <stdexec/execution.hpp>

namespace ex = stdexec;

void spawn_work(ex::counting_scope& scope, int id) {
    ex::spawn(ex::schedule(some_scheduler)
        | ex::then([id] {
              std::cout << "Starting work " << id << "\n";
              return perform_async_task(id);
          })
        | ex::upon_error([id](std::exception_ptr ep) {
              std::cout << "Error in task " << id << "\n";
              return 0; // recovery
          }),
        scope);
}

int main() {
    ex::counting_scope scope;

    // Spawn multiple independent tasks
    for (int i = 0; i < 10; ++i) {
        spawn_work(scope, i);
    }

    // Wait for all tasks to finish
    auto results = ex::sync_wait(scope.on_empty());
    // scope is now empty and all work is complete
}
```

### Nested scopes

Scopes can be nested: a task spawned into an outer scope can itself create and use an inner scope. When the inner scope exits, its work is complete, and the task continues. This allows for hierarchical work decomposition:

```cpp
ex::counting_scope outer_scope;

auto work = ex::just()
    | ex::then([&outer_scope] {
          ex::counting_scope inner_scope;
          // Spawn work into inner_scope
          for (int i = 0; i < 5; ++i) {
              ex::spawn(ex::just(i)
                  | ex::then([](int x) { return x * 2; }),
                  inner_scope);
          }
          // Wait for inner work to complete
          ex::sync_wait(inner_scope.on_empty());
          // Return result to outer work
          return 42;
      });

ex::spawn(work, outer_scope);
ex::sync_wait(outer_scope.on_empty());
```

## Writing sender

Let's try to implement a simplest sender that just sends a single value through the value channel:

```cpp 
#include <stdexec/execution.hpp>

namespace ex = stdexec;

struct JustIntSender
{
    // this is a sender type - required by the sender concept
    using sender_concept = ex::sender_t;

    // how this sender completes - required by the sender concept
    using completion_signatures = ex::completion_signatures<ex::set_value_t(int)>;

    // no environment to provide - required by the sender concept
    ex::env<> get_env() const noexcept { return {}; }

    int value_to_send_;

    JustIntSender(int value)
        : value_to_send_(value)
    { }

    template <ex::receiver Receiver>
    auto connect(Receiver receiver)
    {
        return Details::JustIntOpState{.value_to_send_ = value_to_send_, .receiver_ = std::move(receiver)};
    }

    auto just_int(int value)
    {
        return JustIntSender(value);
    }
};
```

Writing a sender involves defining a type that models the sender concept, which defines a few requirements:

First, we define a inner type `sender_concept` that alliases `ex::sender_t` to indicate that this type models the sender concept. 

Second, we define a inner type `completion_signatures` that specifies the completion signatures of this sender, which in this case is just a single value channel that sends an `int`. Doing this, we indicate that this sender will complete by calling `set_value(int)` on the receiver.

A sender must also provide a `get_env()` function that returns the environment associated with the sender. In this case, we return an empty environment - `ex::env<>{}`.

Finally, we implement the `connect()` function, which takes a receiver and returns an operation state. The operation state is responsible for managing the work that will be performed when the sender is started, and it ensures that one of the completion operations will be called on the receiver when the work is done. In this case, we create a simple operation state that holds the value to send and the receiver, and when started, it will call `set_value(value_to_send_)` on the receiver.

Let's also implement the operation state for this sender:

```cpp
namespace Details
{
    struct Immovable
    {
        Immovable() = default;
        Immovable(const Immovable&) = delete;
        Immovable& operator=(const Immovable&) = delete;
    };

    template <ex::receiver Receiver>
    struct JustIntOpState : Immovable
    {
        int value_to_send_;
        Receiver receiver_;

        // this is an operation state type - required by the operation state concept
        using operation_state_concept = ex::operation_state_t;

        // the actual work - just send the value to the receiver - required by the operation state concept
        void start() noexcept
        {
            ex::set_value(std::move(receiver_), value_to_send_);
        }
    };
} // namespace Details
```

The operation state is a simple struct that holds the value to send and the receiver. It models the operation state concept by defining an inner type `operation_state_concept` that alliases `ex::operation_state_t`, and by implementing a `start()` function that performs the actual work of sending the value to the receiver.

The `start()` function is marked `noexcept` because it is not allowed to throw exceptions. If an exception is thrown from `start()`, the behavior is undefined. In this case, since we are just calling `set_value()` on the receiver, which is also not allowed to throw, we can safely mark `start()` as `noexcept`.

The operation state is also made immovable by deleting the copy and move constructors and assignment operators. This is because operation states often contain internal state that must remain at a stable memory address for the duration of the asynchronous operation, and making them immovable ensures that they can safely manage resources and maintain their integrity throughout their lifecycle.

Now we can use our `just_int` to send a value:

```cpp
auto snd = just_int(42);
auto result = this_thread::sync_wait(std::move(snd)).value();
// result == 42
```

