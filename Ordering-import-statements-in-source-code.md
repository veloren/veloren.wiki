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