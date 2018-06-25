I propose that we move to a thread-driven architecture in which each unit of work is a single function and that each function performing work lives the entire duration of that work.

```rust
impl Client {
    fn new() -> Arc<Client> {
        // Create a new client here
    }

    fn do<F: FnOnce()>(&self, f: F) -> WorkHandle {
        // Spawns a new thread for the task 'f'
    }

    fn run(&self) {
        let net_work = self.do(|c| {
            for net_cmd in self.postbox.recv_cmds() {
                // Process command messages here
            }
        });

        let tick_work = self.do(|c| {
            loop {
                // Perform a game tick here
                self.timer.tick(60.0);
            }
        });

        // Wait for both network and tick work to complete
        self.await_many([net_work, tick_work]);
    }
}

fn main() {
    let client = Client::new();
    client.do(|c| c.run()).await();
}
```

In addition, I propose that we design the networking protocol around a command/response architecture in which all messages are one of the following classes of message.

- **Command**: Messages that request some action to be performed (either a state change of a receiver, or an information query)

- **Response**: Messages that provide information as a result of either a **command* message or a **query** message