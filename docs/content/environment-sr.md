# Sender/receiver environments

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

## Direction of information flow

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

```mermaid
flowchart LR
    S[Sender] -->|Completion signal| A[Adaptors]
    A -->|Completion signal| R[Final receiver]
    R -->|Environment and stop token| A
    A -->|Environment and stop token| S
```

Requesting stop is cooperative: it does not automatically interrupt work or
send `set_stopped`. A sender can finish with a value, error, or stopped,
depending on its behavior and timing.

## Querying an environment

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

### How the stop-token query works

In this stdexec implementation, `ex::get_stop_token(env)` calls a matching
`env.query(ex::get_stop_token_t{})` if the environment provides one. The tag
type selects the requested property; an environment can overload `query` for
different tags. `ex::get_stop_token` requires a non-throwing query that returns
a valid stoppable token.

If the stop-token query is not supplied, `ex::get_stop_token` returns an
`ex::never_stop_token`. It always reports that stopping is impossible. A member
named `get_stop_token()` alone is not the query customization used here.

### Example: custom receiver and `write_env`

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

### Combining and reading environments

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

## Controlling and handling stopped operations

These adaptors act at different points: `unstoppable` changes the stop token
seen upstream, while `upon_stopped` and `let_stopped` handle a stopped
completion arriving from upstream. The spelling is `upon_stopped`, with one
`p` after `u`.

### `unstoppable`: mask a stop request upstream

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

### `upon_stopped`: produce a replacement value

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

### `let_stopped`: start a replacement sender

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

## Stop-token implementations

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

### Polling versus callbacks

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

## References

- [C++ draft: execution environments](https://eel.is/c++draft/exec.envs)
- [C++ draft: `write_env`](https://eel.is/c++draft/exec.write.env)
- [C++ draft: `unstoppable`](https://eel.is/c++draft/exec.unstoppable)
- [C++ draft: `upon_stopped`](https://eel.is/c++draft/exec.then)
- [C++ draft: `let_stopped`](https://eel.is/c++draft/exec.let)
- [C++ draft: stop tokens](https://eel.is/c++draft/thread.stoptoken)
