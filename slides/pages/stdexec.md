---
layout: cover
background: /img/bg/bg1.jpg
---

# Senders/Receivers (stdexec)

---

## Overview

- The **Senders/Receivers** model is a new asynchronous programming model introduced in C++26
- It provides a way to represent and compose asynchronous operations in a more structured and type-safe manner
- Receivers can provide an **environment** that supplies context, such as a stop token, to connected operations

---

## The Foundations of Structured Programming

- Abstractions as building blocks
  - Programs are constructed using abstractions
- Recursive decomposition
  - Problems can be broken down into smaller, similar sub-problems, which are then solved recursively
- Local reasoning
  - It should be possible to understand and verify parts of a program in isolation, without needing to know the entire program's context
- Single entry, single exit points
  - Control flow within any program segment should have only one entry point and one exit point

---

## Senders

- Senders **describe computations** - chunks of work that has **single entry point and single exit point**
- Senders are designed to be easily combined to build more complex asynchronous workflows - one can express concurrency as a graph, abstracting away explicit threads and synchronization mechanisms
- Senders are lazy descriptions; work begins when a consumer starts the connected operation state
- A sender may start on one thread and end on a different thread
- Composition can make dependencies explicit, but shared mutable state may still require synchronization
- Senders enable **structured concurrency**

---

## Senders

- A sender is said to send some values if a receiver connected to that sender will eventually receive said values
- Senders describe work and eventually produce a result
- This result can be of three types, corresponding to the three "exit points" of a sender:
  1. **A value**: The computation completes successfully with a value (or void)
  2. **An error**: The computation completes with an error
  3. **A stop signal**: The computation is stopped or cancelled

---

## Schedulers

- Senders operate with **schedulers** - abstractions that define where and how the work described by a sender is executed
- Schedulers are handles to **execution contexts**, such as threads, thread pools, or I/O services
- They dictate **where** particular work needs to be executed

--- 

## Receivers

* Receivers are the counterparts to senders; they are the entities that receive the results of asynchronous computations described by senders
* A receiver is an object that has three specific functions that can be called by the sender when the asynchronous operation completes:
  1. `set_value(auto...)` - called when the operation completes successfully, passing the resulting values (or void)
  2. `set_error(auto err)` - called when the operation encounters an error, passing an error value (like `std::exception_ptr`, `std::error_code`, or any user-defined error type)
  3. `set_stopped()` - called when the operation is stopped or cancelled before completion

---
class: white-slide
---

## Receiver

<img src="/img/Receiver.png" class="img-lg" />


---

## Connecting Senders and Receivers

* Senders and receivers are connected using the `execution::connect` algorithm, which takes a sender and a receiver and produces an *operation state*
* The operation state is an object that represents the work described by the sender
  * it is responsible for managing the execution of the sender's work and ensuring that the appropriate completion signal is sent to the receiver when the work finishes
* The operation state is neither movable nor copyable, and it must not be destroyed until the asynchronous operation it represents has completed

---
class: white-slide
---

## execution::connect(S, R)

<img src="/img/connect.png" class="img-md" style="padding-top: 3em;" />



---

## Sender Consumers

* Sender consumers start work and handle its completion; they do not produce another sender
* `sync_wait()` and `sync_wait_with_variant()` block the calling thread, while other consumers can start work without blocking

---
class: white-slide
---

## Senders/Receivers - Scheme

<img src="/img/Senders-Receivers-1.png" class="img-lg" />


---

## Hello World with Senders/Receivers

```cpp
static_thread_pool thread_pool{8};

execution::scheduler auto thd_pool = thread_pool.get_scheduler();

execution::sender auto begin = execution::schedule(thd_pool);

execution::sender auto hi = execution::then(begin, [] {
    std::cout << "Hello, World! Have an int." << std::endl;
    return 13;
});

execution::sender auto add_42 = execution::then(hi, [](int arg) {
    std::cout << "Adding 42 to " << arg << std::endl;
    return arg + 42;
});

auto [result] = execution::sync_wait(add_42).value();
```

<!-- Creating a thread pool with 8 threads -->
<!-- Getting a scheduler from the thread pool - handle to the execution context where work will be executed -->
<!-- Creating a sender that schedules work on the thread pool -->
<!-- Creating a sender that prints "Hello, World!" and returns an integer -->
<!-- Creating a sender that takes the integer from the previous sender, adds 42 to it, and returns the result -->
<!-- Executing the composed senders and waiting for the result synchronously - `sync_wait` blocks until the entire chain of senders completes -->

---

## Hello World using pipes

- Senders allow to chain asynchronous operations using pipes (`|` operator)

```cpp
static_thread_pool thread_pool{8};

execution::scheduler auto thd_pool = thread_pool.get_scheduler();

execution::sender auto work = execution::schedule(thd_pool)
    | execution::then([] {
        std::cout << "Hello, World! Have an int." << std::endl;
        return 13;
    })
    | execution::then([](int value) {
        std::cout << "Received: " << value << std::endl;
        return value + 42;
    });

auto [result] = execution::sync_wait(work).value();
```

---

## Managing execution contexts

- Senders can be used to manage and switch between different execution contexts seamlessly
  - `schedule(sch)` starts work in a given execution context
  - `starts_on(sch, sender)` ensures that the work described by `sender` starts executing in the context defined by `sch`
  - `continues_on(sch)` switches the execution to a different context - it can move the executions between threads or thread pools
  - `on(sch, sender)` is a combination of `starts_on` and `continues_on` - `starts_on(sch, sender) | continues_on(back_to_previous_context)`

---

## Managing execution contexts

<div class="text-code-07">

```cpp
exec::single_thread_context thread_context_1;
exec::single_thread_context thread_context_2;

execution::scheduler auto scheduler_1 = thread_context_1.get_scheduler();
execution::scheduler auto scheduler_2 = thread_context_2.get_scheduler();

auto step_1 = [](int i) {
    std::cout << "Work#1 on thread " << std::this_thread::get_id() << std::endl;
    return i * 2;
};

auto step_2 = [](int i) {
    std::cout << "Work#2 on thread " << std::this_thread::get_id() << std::endl;
    return i + 1;
};

execution::sender auto work =
    execution::starts_on(scheduler_1, execution::just(42))
        | execution::then(step_1)
        | execution::continues_on(scheduler_2)
        | execution::then(step_2);


auto [result] = execution::sync_wait(std::move(work)).value();
```

</div>

<!-- Defining workflow that starts on `scheduler_1`, performs `step_1`, switches to `scheduler_2`, and then performs `step_2` -->

---

## Waiting for multiple senders

<div class="text-code-08">

- Senders can be combined to wait for multiple asynchronous operations to complete
- `when_all(sender1, sender2, ...)` creates a new sender that completes when all the input senders have completed

```cpp
static_thread_pool thread_pool{3};

auto scheduler = thread_pool.get_scheduler();

auto func = [](int i) -> int {
    return i * i;
};

auto work = when_all(
    starts_on(scheduler, just(1) | then(func)),
    starts_on(scheduler, just(2) | then(func)),
    starts_on(scheduler, just(3) | then(func))
);

auto [i, j, k] = sync_wait(std::move(work)).value();
```

</div>

<!-- Creating a sender that waits for three computations to complete -->

---

## Splitting workflow

- Senders can be **multi-shot** or **single-shot**
  - Single-shot senders can be connected to a receiver only once (implementation of `connect()` accepts rvalue only)
  - Multi-shot senders can be connected to multiple receivers
- `split(sender)` creates a new sender that can be connected to multiple receivers, effectively allowing the workflow to be forked

---

## Splitting workflow

<div class="text-code-08">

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
</div>

<!-- Splitting a sender to create two independent workflows -->
<!-- Creating two separate pipelines that process the same input concurrently -->
<!-- Gathering results from both pipelines -->
<!-- Starting the execution and waiting for completion -->

---

## Executing in bulk

- When we want to perform the same operation on multiple items concurrently, we can use `bulk(sender, n, invocable)`
- It creates a new sender that, when started, will invoke the provided invocable `n` times, each time passing a different `index` (from `0` to `n-1`) to the `invocable(index, ...)`

---

## Executing in bulk

```cpp
static_thread_pool thread_pool{8};

std::vector<int> data_1 = {1, 2, 3, 4, 5};
std::vector<int> data_2 = {10, 20, 30, 40, 50};
std::vector<int> results(data_1.size());

scheduler auto sch = thread_pool.get_scheduler();

sender auto work =
    schedule(sch)
    | bulk(data_1.size(), [&](size_t i) {
        results[i] = data_1[i] + data_2[i];
    });

sync_wait(std::move(work));
```

---

## Shape of Sender

- The work represented by a sender has one entry point and one exit point, usually called **completion** (or **completion signal**)
- A sender can complete in one of three ways:
  1. by calling `set_value(auto...)` on the receiver - successfully produces output values (or void)
  2. by calling `set_error(auto err)` on the receiver - produces an error value (`std::exception_ptr`, `std::error_code`, or any user-defined error type
  3. by calling `set_stopped()` on the receiver - the operation was stopped or cancelled before completion
- Sender is a generalization of a function

---

## Examples of Senders

- A sender can encapsulate a concurrent sort algorithm (which may run on the GPU or on the CPU) - an example of using senders to speed up programs
- A sender can encapsulate the processing of an image; the processing can be done on a single thread, on multiple threads, or on GPUs - an example showing that concurrency concerns are hidden
- A sender can encapsulate a sleep operation; the sender completes when the sleep period ends but doesn't keep any thread busy - an example of asynchrony
- A sender can encapsulate the wait for the results of a remote procedure call over the network, while not keeping the local threads busy - another example of asynchrony

---

## Sender algorithms

- The C++26 standard defines several sender algorithms to be used as primitives for building more complex senders
- These algorithms can be grouped into three categories:
  - **Sender factories**
  - **Sender adaptors**
  - **Sender consumers**

---

## Sender factories

- They produce senders without requiring any other senders
- Algorithms in the standard:
  - `schedule()`
  - `just()`
  - `just_error()`
  - `just_stopped()`
  - `read_env()`

---

## Sender adaptors

* They take one or more senders as input and produce a new sender based on the provided senders
* They allow for the composition of senders, enabling the construction of complex asynchronous workflows from simpler building blocks
* A sender adaptor can modify the behavior of the input senders, such as changing the execution context, handling errors, or transforming the output values



---

## Sender adaptors

<div class="text-code-09">

- List of sender adaptors defined in the C++26 standard:
  - `starts_on(scheduler auto sch, sender auto snd)`
  - `continues_on(sender auto input, scheduler auto sch)`
  - `on(scheduler auto sch, sender auto snd)`
  - `then(sender auto input, invocable<values-sent-by-input> auto func)`
  - `upon_error(sender auto input, invocable<errors-sent-by-input> auto func)`, `upon_stopped(sender auto input, invocable auto func)`
  - `let_value()`, `let_error()`, `let_stopped()`
  - `bulk(sender auto input, integral auto n, invocable<size_t, values-sent-by-input> auto func)`
  - `split(sender auto snd)`
  - `when_all(sender auto... snds)`
  - `into_variant(sender auto snd)`
  - `stopped_as_optional(sender auto snd)`, `stopped_as_error(sender auto snd, error_type err)`

</div>

---
layout: two-cols-header
---

## Sender Sub-Language

* Sender and adaptor pipelines offer composable ways to express control flow, value binding, error handling, and iteration.
* This is an analogy, not a replacement for every language construct:

::left::

```cpp
auto work = just(42)
    | then([](int v) { return v + 1; })
    | then([](int v) { return v * 2; }
);

auto [result] = sync_wait(std::move(work)).value();
```

::right::

```cpp
int value = 42;
value = value + 1;
value = value * 2;
``` 

---
layout: two-cols-header
---

## Sender Sub-Language

* Another example:

::left::

<div class="text-code-08">
```cpp
auto work = just(std::move(socket)) // pure/return
  | let_value([](tcp_socket& s) {   // monadic bind
      return async_read(s, buf)     // Kleisli arrow
          | then([](auto data) {    // fmap/functor lift
              return parse(data);   // value continuation
            });
    })
  | upon_error([](auto e) {         // error continuation
      log(e);                       // error channel handler
    })
  | upon_stopped([] {               // stopped continuation
      log("cancelled");             // cancellation handler
   });
```
</div>

::right::

<div class="text-code-08">
```cpp
try 
{
    auto socket = std::move(socket); 
    auto data = co_await async_read(socket, buf); 
    auto result = parse(data);
}
catch (const std::exception& e) 
{
    log(e);
} 
catch (const operation_cancelled& e) 
{
    log("cancelled");
}
```
</div>

---

## A Receiver's Environment

* `get_env(receiver)` obtains the queryable context associated with a receiver.
* Connected operations can query this environment for contextual properties.
* This is separate from the sender's completion values and completion channels.

```text
Sender / adaptors  <--- environment queries ---  Receiver
Sender / adaptors  --- value / error / stopped ---> Receiver
```

* A sender may also expose its own attributes through `get_env(sender)`; these are not the receiver's environment.

---

## Environment Queries

* Queries ask for specific properties; an environment does not have to provide every property.
  * `get_stop_token` — observes a cooperative stop request.
  * `get_scheduler` or `get_allocator` — available only when an environment supplies them.
  * `get_completion_scheduler<set_value_t>` — sender completion attribute, not a general receiver-environment query.
  * `get_forward_progress_guarantee` — queried on a scheduler.
* In stdexec, a missing `get_stop_token` query yields `never_stop_token`; other queries may have no fallback.

---

## Providing an Environment Query

* An environment can customize a query with a matching `query` member.
* The query tag selects the property; a method named `get_stop_token()` alone is not this customization.

```cpp
#include <stdexec/execution.hpp>
#include <stop_token>
namespace ex = stdexec;

struct StopEnv {
    std::stop_token token;

    auto query(ex::get_stop_token_t) const noexcept {
        return token;
    }
};
```

* A receiver can return this object from its `get_env()` member.

---

## read_env — Query Context

* `read_env(query)` creates a sender that queries the receiver's environment when the operation starts.
* The query result is sent on the value channel; reading a stop token does not itself stop the operation.

```cpp
namespace ex = stdexec;

auto observe_stop =
    ex::read_env(ex::get_stop_token)
    | ex::then([](auto token) {
          return token.stop_requested();
      });
```

* Use `read_env` when a pipeline should adapt to context supplied by its consumer.

---

## write_env — Supply Context

* `write_env` wraps a sender with an environment overlay for the wrapped sender and its upstream operations.
* It can provide or override a property without threading it through every function argument.
* An override is scoped to the wrapped sender; the nearest override to a query determines the value it sees.

```cpp
std::stop_source source;
source.request_stop();

auto observe_stop =
    ex::read_env(ex::get_stop_token)
    | ex::then([](auto token) {
          return token.stop_requested();
      })
    | ex::write_env(
          ex::prop{ex::get_stop_token, source.get_token()});
```

---

## Stop Requests Are Cooperative

* Requesting stop does not forcibly interrupt work or guarantee `set_stopped`; each operation decides how to respond.
* `unstoppable` masks the ambient stop-token query seen upstream. It does not suppress an explicit `set_stopped` completion.
* Use `upon_stopped` for a replacement value, or `let_stopped` when recovery starts another sender.

```cpp
#include <stdexec/execution.hpp>
namespace ex = stdexec;

auto recovered = ex::just_stopped()
    | ex::unstoppable
    | ex::upon_stopped([] { return 7; });
```

* Here `just_stopped()` still completes as stopped; `upon_stopped` handles that completion.

---

## Custom Sender: What to Provide

* Declare `sender_concept` and the sender's possible `completion_signatures`.
* Provide `get_env()` for sender attributes; use `ex::env<>` when there are none.
* Implement `connect(receiver)` to create an operation state that owns the receiver and required work state.
* The declared signatures must match the completions the operation can actually send.

The examples use the checked-out stdexec API (`namespace ex = stdexec;`).

---

## Sender Type: Describe the Completion

* `completion_signatures` is compile-time metadata describing every way this sender may complete.
* Each entry is a completion tag with its payload types:
  * `set_value_t(int)` — `set_value(receiver, int)`.
  * `set_error_t(std::exception_ptr)` — `set_error(receiver, error)`.
  * `set_stopped_t()` — `set_stopped(receiver)`.
* Add an error or stopped signature only if the operation can complete that way; connected receivers must support the declared signatures.

---

## JustIntSender Example

<div class="text-code-08">

```cpp
struct JustIntSender {
    using sender_concept = ex::sender_t;
    using completion_signatures =
        ex::completion_signatures<ex::set_value_t(int)>; // Only set_value(int) channel is possible

    int value;

    ex::env<> get_env() const noexcept { return {}; }

    template <ex::receiver Receiver>
    auto connect(Receiver receiver) const {
        return JustIntOpState<Receiver>{value, std::move(receiver)};
    }

    template <ex::receiver Receiver>
    struct JustIntOpState { /* explained in the Operation State section */ };
};

JustIntSender just_int(int value) {
    return JustIntSender{value};
}
```
</div>

<!-- This sender declares only `set_value(int)` because its operation has no error or cancellation path. The signatures list possibilities; it does not mean every channel will occur. -->


---

## Operation State: Own and Complete

* An operation state is non-copyable and non-movable; keep it alive until completion.

* `start()` is `noexcept` and sends exactly one completion to the receiver.

* This simple operation completes inline. An asynchronous operation would start work and later dispatch one completion.

---

## JustIntOpState Implementation

```cpp
struct Immovable { /* Non-copyable and non-movable base class */ };

template <ex::receiver Receiver>
struct JustIntOpState : Immovable {
    using operation_state_concept = ex::operation_state_t;

    int value;
    Receiver receiver;

    JustIntOpState(int v, Receiver r)
        : value(v), receiver(std::move(r)) {}

    void start() noexcept {
        ex::set_value(std::move(receiver), value);
    }
};
```

---

## Receiver: Handle Every Declared Completion

* A receiver is movable and identifies itself with `receiver_concept`.

* `get_env()` must be `noexcept`; return `ex::env<>` when the receiver provides no properties.

* The receiver must handle every completion signature the connected sender may produce.

* Completion handlers must be `noexcept`; each started operation sends one terminal signal.

---

## StoreReceiver Implementation

```cpp
struct Result {
    int value = -1;
    bool failed = false;
    bool stopped = false;
};

struct StoreReceiver {
    using receiver_concept = ex::receiver_t;
    Result* result;

    ex::env<> get_env() const noexcept { return {}; }
    void set_value(int value) noexcept { result->value = value; }
    void set_error(std::exception_ptr) noexcept { result->failed = true; }
    void set_stopped() noexcept { result->stopped = true; }
};
```

---

## Connect, Start, and Check the Concepts

```cpp
static_assert(ex::sender<JustIntSender>);
static_assert(ex::receiver<StoreReceiver>);

int main() {
    Result result;
    auto operation = ex::connect(just_int(42), StoreReceiver{&result});
    ex::start(operation);

    assert(result.value == 42);
}
```

* `connect` prepares the operation; `start` begins it.
* The operation state remains alive until its completion has been delivered.

---

## sync_wait()

- `sync_wait()` takes a sender and performs the following steps:
  - submits the work described by the given sender
  - blocks the current thread until the sender's work is finished
  - returns the result of the sender's work in the appropriate form to the caller:
    - returns an optional tuple of values - those that the given sender completes with - if the sender completes with set_value()
    - throws the received error if the sender completes with set_error()
    - returns an empty optional if the given sender completes with a stopped signal

<!-- ---

## let_* adaptors

<div class="text-code-09">

- The `let_value()` algorithm is similar to the `then()` algorithm, but the given functor is expected to return a sender
- This is the *monadic bind* operation for senders, i.e., a fundamental building block for senders
  - it is similar to the `optional<T>::and_then()` function

```cpp
Image load();
void save(const Image& img);

sender auto process_image_sender(const Image& img) {
    // returns a sender that processes the image asynchronously
}

sender auto workflow =
    just()
    | then(load)
    | let_value([](Image img) { return process_image_sender(img); })
    | then(save);
```
</div> -->
