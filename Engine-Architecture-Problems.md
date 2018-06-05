# Why is this necessary?

The current engine architecture is deeply flawed. It is not designed with concurrency in mind and is relatively inefficient. To improve performance, ease of development and additional features, changes must be made.

# The current state of things

Currently, the engine is a modular architecture split into parts with 3 parts in particular that have the greatest ability to cause a performance bottleneck. These are:

- Server code (`server` and its dependencies)
- Client code (`client` and its dependencies)
- Frontend code (`voxygen` and its dependencies)

Henceforth, I refer to either the 'client' or 'server' as an 'endpoint system'.

Currently, we make no use of ECS. Both `Server` and `Client` structures are mutex-locked reference-counted shared pointers hidden behind `ServerHandle` and `ClientHandle` structs respectively. This permits threaded execution of endpoint system code, but at a serious cost: *all* data pertaining to an endpoint system is hidden behind a single mutex lock, meaning that performing any operation upon them locks the entire system until the operation completely. This is a *serious* architectural problem since it effectively forbids endpoint system updates occurring while their data is being accessed.

Below is a minimal example of the current endpoint system architecture.

```rust
struct Endpoint {
    state_data0: u32,
    state_data1: u32,
}

fn main() {
    // Create a new endpoint
    let mut endpoint = Arc::new(Mutex::new(Endpoint {
        state_data0: 0,
        state_data1: 0,
    }));

    // Below, we have a minimal example of two concurrent threads attempting to read and write data in 'endpoint'
    // (we clone the endpoint reference so it can be used in the thread without moving the original reference)

    let tmp_endpoint = endpoint.clone();
    thread::spawn(move || {
        loop {
            // Update example_data0
            tmp_endpoint.lock().unwrap().state_data0 += 1;
        }
    });

    let tmp_endpoint = endpoint.clone();
    thread::spawn(move || {
        loop {
            // Update example_data0
            tmp_endpoint.lock().unwrap().state_data1 += 1;
        }
    });
}
```

As you can see, this model is problematic since it prevents either thread mutating - or even reading - the state of `endpoint` concurrently. Despite the use of threads, the example above is actually *more* performance-intensive than the following naive example due to the overhead associated with locking a mutex.

```rust
fn main() {
    // Create a new endpoint
    let mut endpoint = Arc::new(Mutex::new(Endpoint {
        state_data0: 0,
        state_data1: 0,
    }));

    loop {
        endpoint.lock().unwrap().state_data0 += 1;
        endpoint.lock().unwrap().state_data1 += 1;
    }
}
```

# How we go about fixing these issues

A possible short-term fix lies in wrapping the mutable state of the `Endpoint` in multiple mutexes. An example is shown below.

```rust
struct Endpoint {
    state_data0: Mutex<u32>,
    state_data1: Mutex<u32>,
}

fn main() {
    // Create a new endpoint
    let mut endpoint = Arc::new(Endpoint {
        state_data0: Mutex::new(0),
        state_data1: Mutex::new(0),
    });

    let tmp_endpoint = endpoint.clone();
    thread::spawn(move || {
        loop {
            // Update example_data0
            tmp_endpoint.state_data0.lock().unwrap() += 1;
        }
    });

    let tmp_endpoint = endpoint.clone();
    thread::spawn(move || {
        loop {
            // Update example_data0
            tmp_endpoint.state_data1.lock().unwrap() += 1;
        }
    });
}
```

In the above example, both threads can mutate the state that is relevant to them independently without concurrency problems. This is an adequate solution for most cases but has several annoying problems.

1. Mutable data must be separated using a large number of mutexes at almost every level of abstraction to properly take advantage of concurrency

2. Data structures that must be accessed by several threads frequently become a serious bottleneck, triggering a context switch upon access if another thread is currently holding its lock.

To fix these problems, we can attempt the following solutions.

1. Intelligently decide where to place mutexes to avoid unnecessary locks without overloading the codebase with mutexes (and hence potential deadlocks - something the Rust compiler *cannot* catch during compilation)

2. Make 'shared' data structures (like entity lookup tables) as fast as possible to avoid holding a lock for very long. Careful use of `HashMap` vs `BTreeMap` may help solve this problem. Protecting them using a `RwLock` instead of a simple mutex allows multiple threads to read the state at once.

3. Use a spinlock for accessing shared data structures to avoid triggering a thread context switch. This may have a significant performance improvement since the time required to use a shared data structure would be very small after implementing point (2).

# Relevant links with more information

[A flexible thread pool providing scoped and static threads](https://github.com/reem/rust-scoped-pool)

[Support for parallelism and low-level concurrency in Rust](https://github.com/crossbeam-rs/crossbeam)

[SPECS, an Entity Component System (ECS) for Rust](https://slide-rs.github.io/specs/)

[Spin, a spinlock crate for Rust](https://github.com/mvdnes/spin-rs)