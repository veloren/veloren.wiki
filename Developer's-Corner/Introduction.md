## Overview
Welcome to the Verloren developer wiki! We'll be documenting the design of Verloren and the structure of both the engine and other tools.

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
#### Step 2: Get the source
get the source from gitlab and update submodules
```
git clone https://gitlab.com/veloren/game.git
cd game
git submodule update --init --recursive
```

#### Step 3: Build the project
Currently, there are 3 crates (libraries) that you can run: `server-cli`, `headless`, and `voxygen`. To run any of them, open a terminal in their directory (`game/server-cli`, `game/headless`, or `game/voxygen`) and run
```
cargo run
```
Cargo (Rust's dependency manager) will automatically download and compile any dependencies.

#### Step 4: Contribute!
Congratulations! You've built and run the project! Now it's time to start contributing. Fire up your favorite text editor and explore the [[crates|Crates]].

## TODO: Contributing

### Provide a gitlab runner
If you have a spare computer or vhost you can help the veloren team by providing a gitlab runner to increase test speed for developers.
Follow the following steps on your machine. Keep in mind that this basically allows remote execution of any code on your machine.
1. Install gitlab runner on your host: https://docs.gitlab.com/runner/install/linux-repository.html
2. Follow all steps for comiling the project like descriped above. make sure you can compile the code as gitlab-runner user
3. install gcc crosscompiler for windows, zip and code coverage and install alsa
```bash
# on ubuntu these packages are requiered
sudo apt-get install gcc-mingw-w64-x86-64 zip libssl-dev pkg-config cmake zlib1g-dev libncurses5-dev -y
rustup target add x86_64-pc-windows-gnu alsa libasound2-dev
```
(https://stackoverflow.com/a/39184296/4311928)

4. To be able to run the test_shader_validity unit test, 
download glslangValidator from https://github.com/KhronosGroup/glslang/releases and add it to your PATH environment variable.  e.g.: `export PATH=/<glslan>/<directory>/bin:$PATH` (https://packages.ubuntu.com/cosmic/glslang-dev)

5. put in `~/.cargo/config` of gitlab-runner user:
```bash
[target.x86_64-pc-windows-gnu]
linker = "x86_64-w64-mingw32-gcc"
ar = "x86_64-w64-mingw32-gcc-ar"
```
6. get a Iphlpapi.dll from windows and put it here: `~/.multirust/toolchains/nightly-x86_64-unknown-linux-gnu/lib/rustlib/x86_64-pc-windows-gnu/lib`
	make sure only the I is capital. if you have no windows to get this file, ask in the discord chat
7. set your git user and email. runners should never push but they need to merge locally
```bash
git config --global user.email "runner@invalid.com"
git config --global user.name "veloren < your-user-name > runner"
```
8. register your runner https://docs.gitlab.com/runner/register/
	- https://gitlab.com
	- take the token from: https://gitlab.com/veloren/game/settings/ci_cd
	- description: veloren < your-user-name >
	- tags: <none, just press enter>
	- executor: shell
9. check of your runner appears here: https://gitlab.com/veloren/game/settings/ci_cd