## Import statements
`use`, `mod` and `extern crate` statements should be ordered within a source file in the following order.

1) `extern crate` statements (standard, third party, and then other veloren crates) (crates)

2) Reexports (reexport)

3) Imports from the standard library (standard)

4) Imports from 3rd party crates (library)

5) Imports from other Veloren crates (project)

6) Imports from the root of this crate (local)

7) Imports from this crate using `super::` (parent)

As an example, the following is correct:

```rust
#![feature(nll)]

// Crates
#[macro_use]
extern crate log;
extern crate coord;
extern crate common;
extern crate region;

// Modules
mod player;
mod callbacks;
mod session;

// Reexport
pub use common::net::ClientMode as ClientMode;
pub use region::Volume as Volume;

// Standard
use std::thread;
use std::time;
use std::sync::{Arc, Mutex, RwLock, RwLockReadGuard, RwLockWriteGuard, Barrier};
use std::collections::HashMap;
use std::net::{ToSocketAddrs, TcpStream};

// Library
use coord::prelude::*;

// Project
use region::Entity;
use common::{get_version, Uid};
use common::net;
use common::net::{Conn, Packet, ServerPacket, ClientPacket};

// Local
use player::Player;
use callbacks::Callbacks;
```
## Getting and setting data
There are a lot of options when it comes to passing member data in and out of structs. Data can be copied, "borrowed" as a reference, or moved. The methods for doing so have standardized names throughout the project.

In most cases, you should use borrows:

`.member()` for immutable borrows

`.member_mut()` for mutable borrows

---

If you cannot avoid copying or moving, you can use `get` and `set` methods:

`.get_member()` for copying out of the struct

`.set_member(x)` for moving into the struct

---

You should almost never need to move member data out of a struct. In the extremely unlikely event where your design requires you to consume member data, you can make a `take` method:

`.take_member()` for methods that consume the struct and return the member by value (edited)

---

For more information on the differences between copying, moving, and borrowing, see the [Rust Book Chapter 4: Understanding Ownership](https://doc.rust-lang.org/book/second-edition/ch04-00-understanding-ownership.html).