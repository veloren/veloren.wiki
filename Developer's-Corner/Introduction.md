# Verloren

---

Welcome to the Verloren developer wiki! We'll be documenting the design of Verloren and the structure of both the engine and other tools.

## Introduction
Veloren is a procedurally generated, simulated world role playing exploration adventure voxel game (that's quite a mouthful, isn't it?). The project was initially meant to be a simple Cube World clone, but has evolved into its own game, with a greater focus on ~~having updates~~ world simulation and depth as opposed to a focus on infinite generation.

This project is written in [Rust](https://www.rust-lang.org/en-US/), a relatively new language developed by Mozilla. The [Rust Book](https://doc.rust-lang.org/book/second-edition/index.html) is a great resource for learning the language, and all of the external crates in the project have documentation on [docs.rs](https://docs.rs).

## Setup
Like any cross-platform project, the build process is slightly different on every platform. Each step will have an entry for each platform if necessary.
#### Step 1: Install and configure Rust
The first step on any machine is to install rust. If you've already installed rust, then skip this step.

You can install rust on any platform by following the instructions on [rustup.rs](https://rustup.rs/). *Note: Some linux distributions may have rustup in their official repos. For example, you can install rustup on Arch Linux using `sudo pacman -S rustup`.*

This project uses the nightly version of Rust. Once you have rustup installed, run
```
rustup default nightly
```
to be sure that you are using the nightly build.
#### Step 2: Build the project
Currently, there are 3 crates (libraries) that you can run: `server-cli`, `headless`, and `voxygen`. To run any of them, open a terminal in their directory (`game/server-cli`, `game/headless`, or `game/voxygen`) and run
```
cargo run
```
Cargo (Rust's dependency manager) will automatically download and compile any dependencies.

#### Step 3: Contribute!
Congratulations! You've built and run the project! Now it's time to start contributing. Fire up your favorite text editor and explore the [[crates|Crates]].

## TODO: Contributing