# Work threads

I propose that we move to a thread-driven architecture in which each unit of work is a single function and that each function performing work lives the entire duration of that work.

```rust
impl Client {
    fn new() -> Arc<Client> {
        // Create a new client here
    }

    fn do<F: FnOnce()>(&self, f: F) -> WorkHandle {
        // Spawns a new thread for the task 'f'
    }

    // This 'run' function is a work function
    fn run(&self) {
        // This work closure handles network command packets (see networking proposal below)
        let net_work = self.do(|c| {
            // See networking proposal below
            for cmd in self.postbox.recv_cmds() {
                // Process command messages here
            }
        });

        // This work closure regularly ticks the client
        let tick_work = self.do(|c| {
            loop {
                // Perform a game tick here
                self.timer.tick(60.0);
            }
        });

        // Wait for both network and tick work to complete
        // Since the net_work and tick_work are both sub-works
        // within the 'run' work, we need to wait for them to
        // complete before the 'run' work can be considered finished
        self.await_many([net_work, tick_work]);
    }
}

fn main() {
    let client = Client::new();
    // Here, we give the client its first piece of work to do: running itself
    // We then wait for that work to finish
    client.do(|c| c.run()).await();
}
```

## Advantages

- More ergonomic code that can be understood by anybody (because it's not some insane state machine)
- Highly parallel
- Easy to synchronise
- Extensible, easy to build a mod system on top

## Disadvantages

- Possible overhead for threads (likely not much, and no more than the current architecture)
- Requires quite a bit of refactoring

# Network Messaging

In addition, I propose that we design the networking protocol around a command/reply architecture in which all messages are one of the following classes of message.

- **Command**: Messages that request some action to be performed (either a state change of a receiver, or an information query)

- **Reply**: Messages that provide information as a result of either a **command** message or a **query** message

Each client/server link is composed of two 'postboxes', one on the server side and the other on the client side. Postboxes are abstractions above a low-level networking protocol that allow command and response messages to be managed transparently. Some example code is shown below.

The following code may appear in a work thread...

```rust
// Request chunk 
let query = self.postbox.send_cmd(GetChunkDataCmd { pos: vec2!(2, 3) });
let response = self.postbox.await_reply(query);

do_something_with(response.msg);
```

The equivalent code on the server side may be...

```rust
for cmd in self.postbox.recv_cmds() {
    match cmd.msg {
        GetChunkDataCmd { pos } => {
            self.postbox.reply_to(cmd, ChunkDataReply { /* Insert chunk data here */ });
        },
        _ => {},
    };
}
```

## Advantages

- Simpler to keep track of communication between client and server
- No need for a massive state machine complicating the code (it's all hidden away)
- Mixes well with @xMAC94x's message changes

## Disadvantages

- Some overhead (minimal)
- Requires the work thread proposal above to be really powerful

# Examples

Handling server-side messages asynchronously and ergonomically

```rust
impl Server {
    // If we don't have the chunk at a particular position cached, generate it from scratch.
    // Send the chunk's data back to the sender
    fn relay_chunk(&self, stamp: MsgStamp, pos: Vec2i) {
        let chunk = match self.chunk_mgr().at(pos) {
            Some(chunk) => chunk,
            None => {
                let chunk = Chunk::gen_at(pos);
                self.chunk_mgr().set(pos, chunk);
                chunk
            },
        };

        self.mailbox.reply_to(stamp, ClientMail::ChunkData { data: chunk.compress() });
    }

    // Handle one new piece of incoming mail
    fn handle_mail(&self) -> bool {
        // Receive
        let (stamp, payload) = self.mailbox.recv();
        // Handle messages asynchronously
        match payload {
            ServerMail::GetChunkData { pos } => self.do_once(move |s| relay_chunk(stamp, pos)),
            // ...etc.
            _ => {},
        }
        self.running()
    }

    // Perform a single server tick
    fn tick(&self) -> bool {

        // Place tick update code here

        self.timer.next_tick(1.0 / 60.0);
        self.running()
    }

    fn start(&self) {
        await_many([
            self.do_repeat(|s| s.handle_mail()),
            self.do_repeat(|s| s.tick()),
        ]);
    }
}
```