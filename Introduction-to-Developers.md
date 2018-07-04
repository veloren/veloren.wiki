# Verloren

---

Welcome to the Verloren developer wiki! We'll be documenting the design of Verloren and the structure of both the engine and other tools.

## Introduction
Veloren is a procedurally generated, simulated world role playing exploration adventure voxel game (that's quite a mouthful, isn't it?). The project was initially meant to be a simple Cube World clone, but has evolved into its own game, with a greater focus on ~~having updates~~ world simulation and depth as opposed to a focus on infinite generation.

This project is written in [Rust](https://www.rust-lang.org/en-US/), a relatively new language developed by Mozilla. The [Rust Book](https://doc.rust-lang.org/book/second-edition/index.html) is a great resource for learning the language, and all of the external crates in the project have documentation on [docs.rs](https://docs.rs).

## Crates
This project is designed to be modular, both for ease of developing and with the goal of anyone else being able to use our crates. The crates are listed in 
### 'Core' crates

#### `client`

The client crate. Used by client 'frontends' to manage all the low-level details of running a Veloren client like handling the server connection, entity physics predictions, terrain updates, etc.

#### `server`

The server crate. Like the `client` crate, it's used by server frontends to manage the low-level details of running a Veloren server like handling client connections, entity physics, terrain generation, world simulation, etc.

#### `world`

This crate provides code that relates to large-scale world generation and simulation. It contains code that manages weather systems, the virtual economy, quest generation, civilisation simulation, etc. Currently, it is only used by the `server` crate, but we're keeping it separate since we anticipate that it may be used by third-party tools.

#### `region`

This crate provides code that relates to local world simulation (i.e: that which occurs close to a player). It contains code that manages entity physics, chunk updates, NPC AI, etc. It is used by both the `client` and `server` crates.

#### `network`

This crate provides code to manage networking on both the client and server ends. It includes things like connection management, packet serialization/deserialization, etc. It is used by both the `client` and `server` crates.

### 'Frontend' crates

#### `headless`

This crate is a simple 'headless' (i.e: chat only) client frontend that connects to a server and allows the player to send and receive chat messages without having a physical character in the world. It uses the `client` crate.

#### `voxygen`

The `voxygen` crate contains the official 3D frontend for Veloren. It allows players to connect to servers, play as a character within those servers, and will eventually also support single player worlds via the network abstraction within the `network` crate (note: this isn't implemented yet). It uses the `client` crate. It uses the `server` crate.

#### `server-cli`

This crate is a simple command-line interface (CLI) server frontend. It allows the hosting of a server in a headless environment such as a dedicated server.

#### `server-gui` (not yet implemented)

This crate is a graphical user interface (GUI) server frontend. It allows the hosting of a server front an ordinary desktop PC with minimal effort and is designed for use by ordinary players wanting to host a server. It uses the `server` crate.
