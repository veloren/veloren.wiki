# Why is this necessary?

The current engine architecture is deeply flawed. It is not designed with concurrency in mind and is relatively inefficient. To improve performance, ease of development and additional features, changes must be made.

# The current state of things

Currently, the engine is a modular architecture split into parts with 3 parts in particular that have the greatest ability to cause a performance bottleneck. These are:

- Server code (`server` and its dependencies)
- Client code (`client` and its dependencies)
- Frontend code (`voxygen` and its dependencies)

Henceforth, I refer to either the 'client' or 'server' as an 'endpoint system'.

Currently, we make no use of ECS. Both `Server` and `Client` structures are mutex-locked reference-counted shared pointers hidden behind `ServerHandle` and `ClientHandle` structs respectively. This permits threaded execution of endpoint system code, but at a serious cost: since *all* data pertaining to an endpoint system is hidden behind a single mutex lock, meaning that performing any operation upon them locks the entire system until the operation completely. This is a *serious* architectural problem since it effectively forbids endpoint system updates occurring while their data is being accessed.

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
        state_data1: 1,
    });

    // Below, we have a minimal example of two concurrent threads attempting to read and write data in 'endpoint'
    // (we clone the endpoint reference so it can be used in the thread without moving the original reference)

    let tmp_endpoint = endpoint.clone();
    thread::spawn(move || {
        loop {
            // Update example_data0
            endpoint.lock().unwrap().state_data0 += 1;
        }
    });

    let tmp_endpoint = endpoint.clone();
    thread::spawn(move || {
        loop {
            // Update example_data0
            endpoint.lock().unwrap().state_data1 += 1;
        }
    });
}
```

As you can see, this model is problematic since it prevents either thread mutating - or even reading - the state of `endpoint` concurrently. Despite the use of threads, this is actually *more* expensive than the following naive example.

```rust
fn main() {
    // Create a new endpoint
    let mut endpoint = Arc::new(Mutex::new(Endpoint {
        state_data0: 0,
        state_data1: 1,
    });

    loop {
        endpoint.lock().unwrap().state_data0 += 1;
        endpoint.lock().unwrap().state_data1 += 1;
    }
}
```