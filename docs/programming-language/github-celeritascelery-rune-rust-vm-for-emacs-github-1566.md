---
id: 1566
url: https://github.com/CeleritasCelery/rune
title: 'GitHub - CeleritasCelery/rune: Rust VM for Emacs · GitHub'
domain: github.com
source_date: '2026-11-24'
tags:
- rust
- github-repo
- lisp
- emulator
summary: Rune is an experimental Emacs core written in Rust, aiming to bring multi-threaded
  Elisp, bug-compatibility with existing Emacs Lisp packages, and performance gains
  such as faster GC, regex, and JSON by leveraging the Rust ecosystem. The project
  is at an early stage, currently focused on building a minimal editor MVP with basic
  elisp runtime, editing functions, and a simple GUI. It is developed by loading new
  Elisp files and implementing the primitive functions they need using a `defun` macro.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# GitHub - CeleritasCelery/rune: Rust VM for Emacs · GitHub

Rune
====

**R** ust **UN** der **E** macs
[video introduction](https://emacsconf.org/2024/talks/rust/)

[Docs](https://rune-rs.netlify.app/rune/)

This project is an experimental Emacs core written in Rust. The project is still at a very early phase but has the following goals:

* Bring multi-threaded elisp to Emacs
* Be “bug-compatible” with existing Emacs Lisp packages (everything should still work)
* Enable performance improvements (including faster GC, regex, and JSON) by leveraging the Rust Ecosystem.

See the [design doc](/CeleritasCelery/rune/blob/master/design.org) for more details.

Status
------

The current goal of this project is to create an editor MVP. We have a basic elisp runtime, and we are working on adding basic editing functionality in a minimal GUI. This will include:

* buffer
* text insertion/deletion
* cursor
* line wrapping
* scrolling
* file IO
* display tables

If you want to contribute or have ideas for things to add, please open an [issue](https://github.com/CeleritasCelery/rune/issues/new).

lisp
----

Lisp files are currently pulled from

<https://github.com/emacs-mirror/emacs/tree/emacs-29.1/lisp>

Any modification for bootstrapping contain the tag `RUNE-BOOTSTRAP`.

Running
-------

`cargo run --release -- --repl`
:   Load the bootstrapped elisp and open the REPL

`cargo run --release -- --no-bootstrap --repl`
:   Open the REPL with only the builtin functions loaded

`cargo run --release`
:   Load the bootstrapped elisp and exit

### MIRI

Run the test suite with MIRI

```
MIRIFLAGS='-Zmiri-strict-provenance' cargo +nightly miri test
```

Exploring this repo
-------------------

The project is defined by a main package `rune`, which depends on the crates included in the `crates` directory. One of those is the `rune-macros` crate, which defines the `defun` proc macro for defining builtin functions. The rest of the code is contained in `src/`. The modules are described below.

[objects](/CeleritasCelery/rune/blob/master/src/core/object)
:   The basic objects used in the interpreter. These are modeled after Emacs objects using tagged pointers with inline fixnums. Conversion between different primitives and object types is also found here.

[reader](/CeleritasCelery/rune/blob/master/src/reader.rs)
:   The Emacs lisp reader that translates a string to a cons cell. Due to the simple nature of lisp syntax, the reader is hand rolled and does not rely on any parsing libraries.

[env](/CeleritasCelery/rune/blob/master/src/core/env.rs)
:   The global obarray. Currently, function bindings are global and immutable and value bindings are thread-local and mutable. When the ability is added to share data between threads, this will enable new threads to safely run functions without the need to copy them.

[gc](/CeleritasCelery/rune/blob/master/src/core/gc.rs)
:   Contains the allocator and garbage collector. All code for rooting and managing objects lives here as well.

[bytecode](/CeleritasCelery/rune/blob/master/src/bytecode.rs)
:   The bytecode VM. This uses the same opcodes as Emacs and uses the bytecomp.el to compile.

[interpreter](/CeleritasCelery/rune/blob/master/src/interpreter.rs)
:   The basic elisp interpreter. This is used only to bootstrap the elisp byte-compiler.

[fns](/CeleritasCelery/rune/blob/master/src/fns.rs), [data](/CeleritasCelery/rune/blob/master/src/data.rs), [alloc](/CeleritasCelery/rune/blob/master/src/alloc.rs)
:   These modules contain definitions of builtin in functions. Some of these are just stubbed out until the functionality is actually needed.

Contributing
------------

See the [architecture](/CeleritasCelery/rune/blob/master/architecture.org) doc for more info on the structure of Rust Emacs internals.

This project is moved forward by trying to load new elisp files and seeing what breaks. The best way to do that is with `cargo run`, which will load the currently bootstrapped files. The bootstrapped files are located in [main.rs](/CeleritasCelery/rune/blob/master/src/main.rs) as part of the `load` function.

Usually what is needed is to implement more primitive functions. This is done with the [defun](/CeleritasCelery/rune/blob/master/rune-macros/lib.rs) macro. For example, if we wanted to implement the `substring` function, we would first look at the lisp signature.

```
(substring STRING &optional FROM TO)
```

Then we would translate the types to their Rust equivalent. If the correct type is not known we can use `Object`. In this example we would write our Rust signature as follows:

```
#[defun]
fn substring(string: &str, from: Option<i64>, to: Option<i64>) -> String {...}
```

To load a new elisp file, run `cargo run --release -- --load <file>`. Files that are not bootstrapped are not yet included in this repo, but are part of [Emacs](https://github.com/emacs-mirror/emacs). Once the file is bootstrapped it can be added to the [lisp directory](/CeleritasCelery/rune/blob/master/lisp).

### Property testing

Rune includes the `assert\_elprop!` macro, which enables property testing against GNU Emacs. This macro works by sending the same Lisp form to both Rune and Emacs and then comparing their results. It can also be used in conjunction with the `proptest` crate.

#### Examples:

```
#[test]
fn test_addition() {
    // Verify that (+ 40 2) evaluates to 42 for both Rune and Emacs
    assert_elprop!["(+ 40 2)"];
}

// Verify that make-vector works for any arbitrary byte
proptest! {
    #[test]
    fn test_make_vector_consistency(size in arb_byte()) {
        assert_elprop!["(make-vector {} ?A)", size];
    }
}
```

How to run Windows tests on Linux with Wine
-------------------------------------------

1. Define WINEPREFIX: `export WINEPREFIX=$PWD/.wine`
2. Add `x86_64-pc-windows-gnu` to rust toolchain: `rustup target add x86_64-pc-windows-gnu`
3. Setup the wineprefix: `./scripts/setup-wineprefix`. This script will install Emacs inside the prefix as well

Now you can run the tests on Windows like that: `cargo test --target x86_64-pc-windows-gnu`. In case you use Nix enviroment you should skip 1 and 2 points.

Also, you can tell `eglot` to check the code marked with `#[cfg(windows)]`. Just add the following to .dir-locals.el and restart `eglot`:

```
((nil
       . ((eglot-workspace-configuration
           . (:rust-analyzer (:cargo (:target "x86_64-pc-windows-gnu")))))))
```

Blog posts
----------

[tagged pointers in Rust](https://coredumped.dev/2021/10/21/building-an-emacs-lisp-vm-in-rust/)
:   My initial approach to creating tagged pointers in Rust. It serves as in intro to this project.

[implementing a safe garbage collector](https://coredumped.dev/2022/04/11/implementing-a-safe-garbage-collector-in-rust/)
:   An overview of the garbage collector used in this project and how Rust enables safe GC abstractions.

* [A vision of a multi-threaded Emacs](https://coredumped.dev/2022/05/19/a-vision-of-a-multi-threaded-emacs/) :: Some ideas about how to add multi-threading to the existing language.

[Design of Emacs in Rust](https://coredumped.dev/2023/01/17/design-of-emacs-in-rust/)
:   Some of the unique benefits that Rust could bring to Emacs.

Further exploration
-------------------

[Remacs](https://github.com/remacs/remacs)
:   The original Rust and Emacs project. Remacs took the approach of enabling interop between Emacs C core and Rust, enabling them to replace parts of Emacs piecemeal. The project is currently unmaintained but is a big inspiration for Rune.

[emacs-ng](https://github.com/emacs-ng/emacs-ng)
:   The spiritual successor to remacs. This project integrates the Deno runtime into emacs, allowing you to write extensions in elisp or javascript. Which sounds cool if you happen to be a web developer. It really shows the power of integrating Emacs with a more modern ecosystem (which is part of the promise of Rust).

[helix](https://github.com/helix-editor/helix)
:   A fast modern text editor written in Rust.

[crafting interpreters](http://craftinginterpreters.com/)
:   This was a big inspiration for this project, and it’s probably one of the best introductions to programming language implementations.
