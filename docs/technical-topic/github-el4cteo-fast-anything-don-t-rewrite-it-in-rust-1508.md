---
id: 1508
url: https://github.com/EL4CTEO/fast-anything
title: 'GitHub - EL4CTEO/fast-anything: Don''t rewrite it in Rust. Rewrite the 5%
  that''s slow: profile Python, Node or Ruby apps, port the hot functions with your
  coding agent, prove they behave the same. · GitHub'
domain: github.com
source_date: '2026-11-22'
tags:
- github-repo
- python
- rust
- cli-tool
summary: fast-anything is a tool that profiles Python, JavaScript/TypeScript, Ruby,
  Java, Go, PHP, C/C++, C#, R, and other apps to find the few slow functions (typically
  about 5% of the code) and ports only those to Rust, using a coding agent. Each port
  is verified by replaying up to 500 recorded real calls plus generated edge cases
  against the original, and is enabled only if results match and it is actually faster,
  with one-command enable, disable, and benchmarking. In its published benchmarks,
  the approach yielded speedups ranging from about 2.7× to 116×, while avoiding the
  months of work and long compile times of a full Rust rewrite.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# GitHub - EL4CTEO/fast-anything: Don't rewrite it in Rust. Rewrite the 5% that's slow: profile Python, Node or Ruby apps, port the hot functions with your coding agent, prove they behave the same. · GitHub

[![fast-anything](https://raw.githubusercontent.com/EL4CTEO/fast-anything/main/docs/assets/wordmark.png)](https://raw.githubusercontent.com/EL4CTEO/fast-anything/main/docs/assets/wordmark.png)

**Don't rewrite it in Rust. Rewrite the 5% that's slow.**

[![EL4CTEO/fast-anything | Trendshift](https://camo.githubusercontent.com/6aaeefb75f495484e043c3f76cbbc3177a1675d9e1236e50ee84f25953971bf6/68747470733a2f2f7472656e6473686966742e696f2f6170692f62616467652f7265706f7369746f726965732f333731323532)](https://trendshift.io/repositories/371252)

[![npm](https://camo.githubusercontent.com/72b66f7ee2b5c5ecf6417ab203aad85c80975231109c14ea723a4fda9d1e43a3/68747470733a2f2f696d672e736869656c64732e696f2f6e706d2f762f40656c346374656f2f666173742d616e797468696e673f636f6c6f723d663734633030266c6162656c3d6e706d)](https://www.npmjs.com/package/@el4cteo/fast-anything)
[![crates.io](https://camo.githubusercontent.com/97ef44e04ab1a0dc3599ad7ef00aeab7f223a1eb597a0cb2919803ebc4770ffd/68747470733a2f2f696d672e736869656c64732e696f2f6372617465732f762f666173742d616e797468696e673f636f6c6f723d663734633030)](https://crates.io/crates/fast-anything)
[![CI](https://github.com/EL4CTEO/fast-anything/actions/workflows/ci.yml/badge.svg)](https://github.com/EL4CTEO/fast-anything/actions/workflows/ci.yml)
[![Python, Node, TypeScript, Ruby, Java, Kotlin, Go, PHP, C, C++, C#, R](https://camo.githubusercontent.com/e742f8e7dd30cf25189dae2551a7ed220d5daef0d2e8a3a10c48d32162d2d1da/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f507974686f6e2532302543322542372532304e6f646525323025433225423725323054797065536372697074253230254332254237253230527562792532302543322542372532304a6176612532302543322542372532304b6f746c696e253230254332254237253230476f253230254332254237253230504850253230254332254237253230432532302543322542372532304325324225324225323025433225423725323043253233253230254332254237253230522d323536336562)](https://camo.githubusercontent.com/e742f8e7dd30cf25189dae2551a7ed220d5daef0d2e8a3a10c48d32162d2d1da/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f507974686f6e2532302543322542372532304e6f646525323025433225423725323054797065536372697074253230254332254237253230527562792532302543322542372532304a6176612532302543322542372532304b6f746c696e253230254332254237253230476f253230254332254237253230504850253230254332254237253230432532302543322542372532304325324225324225323025433225423725323043253233253230254332254237253230522d323536336562)
[![Claude Code plugin](https://camo.githubusercontent.com/42e58082476adae2d034fbdd10a1e2350e5fa45460b10ba648ebe11a55d5780d/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f436c61756465253230436f64652d706c7567696e2d643937373537)](https://camo.githubusercontent.com/42e58082476adae2d034fbdd10a1e2350e5fa45460b10ba648ebe11a55d5780d/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f436c61756465253230436f64652d706c7567696e2d643937373537)
[![MCP server](https://camo.githubusercontent.com/f2a7efe759f76d6154a225388f54f878c5e6addab5d4fe8137c9fff8c2c962c8/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4d43502d7365727665722d353535)](https://camo.githubusercontent.com/f2a7efe759f76d6154a225388f54f878c5e6addab5d4fe8137c9fff8c2c962c8/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4d43502d7365727665722d353535)
[![MIT](https://camo.githubusercontent.com/7fd6362a0f4a26782fad0bd5127f67d0cde2a7f29c359ee25e5452b95a636f49/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e73652d4d49542d353535)](/EL4CTEO/fast-anything/blob/main/LICENSE)

Rewriting a whole app in Rust costs months, minute-long compiles and gigabytes of `target/`. Most of the runtime sits in a few functions anyway.

**fast-anything** finds those functions, has your coding agent port *only them* to Rust, proves the port gives the same results on real recorded calls, and swaps it in. One command, fully reversible.

[![fast-anything go --agent claude -- python app.py](https://raw.githubusercontent.com/EL4CTEO/fast-anything/main/docs/assets/demo.gif)](https://raw.githubusercontent.com/EL4CTEO/fast-anything/main/docs/assets/demo.gif)

Install
-------

```
npm i -g @el4cteo/fast-anything      # or: cargo install fast-anything
```

Ports are compiled with your Rust toolchain ([rustup](https://rustup.rs)).

Use
---

```
fast-anything go --agent claude -- python app.py     # or: -- node app.ts / bun app.ts / deno run -A app.ts / ruby app.rb / java App.java / mvn exec:java / gradle run / go run . / php app.php / clang -O2 main.c / Rscript app.R
```

Or step by step:

| command | what it does |
| --- | --- |
| `scan -- <cmd>` | profiles the app, ranks functions by time × how portable they are |
| `port [id]` | records up to 500 real calls, creates a one-function Rust crate + `TASK.md` |
| `verify` | release-builds the port and replays every recorded call |
| `enable` / `disable` | swaps the Rust in or out (one marked block, removed byte for byte) |
| `bench` | times the whole app, original vs Rust, interleaved runs |
| `report` | markdown + SVG card for your PR |
| `doctor` | checks Rust, your runtimes and your agents |

`--agent` takes `claude`, `codex`, or any command that reads a prompt on stdin. Without it, hand `TASK.md` to whatever you use.

Proof, not vibes
----------------

[![verify catches a wrong port](https://raw.githubusercontent.com/EL4CTEO/fast-anything/main/docs/assets/verify.gif)](https://raw.githubusercontent.com/EL4CTEO/fast-anything/main/docs/assets/verify.gif)

That port looked right but compared bytes instead of characters. 148 of 500 real calls caught it. On top of the recorded calls, fast-anything derives extra cases and lets the original answer them: edge cases (NaN, ±infinity, -0.0, zero and ±1, non-ASCII text, empty and up to 16× bigger inputs) and shrunk inputs (tiny and random slices). Nothing is enabled until every case matches: same values (floats within 1e-9), errors where the original errors. A port that is right but slower per call than the original (calling into Rust costs more than the work saved) isn't enabled either. `FAST_ANYTHING_DISABLE=1` runs the original any time.

Results
-------

Real runs on an i5-10500, Windows 11 (C and C++: a 4-core GitHub Actions Linux runner). Reproduce them from [`examples/`](/EL4CTEO/fast-anything/blob/main/examples).

| app | before | after |
| --- | --- | --- |
| Python fuzzy dedupe (700 names) | 4.91s | **42ms, 116×** |
| TypeScript fuzzy dedupe (2,000 names) | 3.11s | **155ms, 20×** |
| PHP fuzzy dedupe (600 names) | 2.94s | **53ms, 55×** |
| Go fuzzy dedupe (3,000 names) | 3.02s | **144ms, 21×** |
| Ruby fuzzy dedupe (400 names) | 3.13s | **228ms, 14×** |
| C# fuzzy dedupe (4,000 names) | 4.03s | **312ms, 13×** |
| Java fuzzy dedupe (4,000 names) | 3.50s | **1.18s, 3×** (11× on the function; the rest is JVM startup) |
| C mandelbrot (8 zoom levels) | 431ms | **127ms, 3.4×** |
| C++ fuzzy dedupe (6,000 names) | 3.02s | **1.09s, 2.7×** |

fast-anything ports the outermost loop it can, not the tiny function called inside it, so the app crosses into Rust once instead of millions of times. Porting only the inner `levenshtein` gave 35× and 1.9×.

Why not rewrite it all?
-----------------------

* **Compile time**: each port is a one-function crate. Seconds, not minutes.
* **Cache**: every port shares one `.fast/target`. Delete it whenever you like.
* **Risk**: your code stays as it is. Rust is opt-in per function, checked against real behavior.

Agents
------

* **Claude Code plugin**: `/plugin marketplace add EL4CTEO/fast-anything`, then `/plugin install fast-anything@fast-anything` and `/fast-anything:fast python app.py`
* **MCP server** (Claude Code, Codex, Cursor…), built into the binary: `claude mcp add fast-anything -- fast-anything mcp`. 8 tools: `fast_scan`, `fast_port`, `fast_verify`, `fast_enable`, `fast_disable`, `fast_bench`, `fast_report`, `fast_status`.
* **Skill**: [`skills/fast-anything`](/EL4CTEO/fast-anything/blob/main/skills/fast-anything/SKILL.md) teaches any agent the loop.

Languages
---------

| language | binding | status |
| --- | --- | --- |
| Python 3.10+ | PyO3 | ✅ |
| JavaScript / TypeScript (Node 22+, Bun, Deno 2+: `bun app.ts`, `deno run -A app.ts`) | napi-rs | ✅ |
| Ruby 3.3+ | C ABI + JSON, through Ruby's built-in Fiddle | ✅ |
| Java 22+ (`java App.java`, Maven, Gradle) | the same C bridge, through the FFM API | ✅ |
| Kotlin/JVM (Gradle, `src/main/kotlin`, JDK 22+) | the Java bridge; top-level functions, `object` and companion members, extension functions | ✅ |
| Go 1.22+ (`go run .`) | the same C bridge, through the Windows loader or dlopen (cgo) | ✅ |
| PHP 8.1+ (`php app.php`) | the same C bridge, through PHP's FFI extension (`extension=ffi`) | ✅ |
| C and C++ (gcc, clang or Intel oneAPI icx/icpx: `clang -O2 main.c lib.c`) | the same C bridge, through LoadLibrary or dlopen | ✅ |
| C# / .NET 8+ (`dotnet run -c Release`) | the same C bridge, through NativeLibrary; profiled with EventPipe, nothing to install | ✅ |
| R 4.0+ (`Rscript app.R`) | the same C bridge, through base R's `.C()`; profiled with Rprof, no packages or R headers needed | ✅ |

It ports top-level, deterministic functions that take plain data (numbers, strings, lists, dicts, typed arrays…), including ones in your entry script when its main code sits under `if __name__ == "__main__":` (or `if __FILE__ == $0`, or `if (import.meta.main)` / `if (require.main === module)`). In Python that means module-level functions and `@staticmethod`s (dataclasses, NamedTuples and numeric NumPy arrays count as plain data), in Java, C# and PHP static methods (and PHP functions), in Go plain functions, in C and C++ free functions and static methods. `scan` says why anything else can't move yet.

With Intel oneAPI on Windows, run fast-anything from a shell where `setvars.bat` ran (it sets up the linker). SYCL kernels run on the device and aren't ported; with `-fsycl`, only host functions are profiled and ported.

Ruby, Java, Go, PHP, C, C++, C# and R need no headers, bindings or extra tools: the port is a plain Rust library with one C entry point taking and returning JSON, and fast-anything replays the recorded calls against it directly. Any language that can call C can use that bridge.

License
-------

MIT
