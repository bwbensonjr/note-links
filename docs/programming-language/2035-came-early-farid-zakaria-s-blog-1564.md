---
id: 1564
url: https://fzakaria.com/2026/11/23/2035-came-early
title: 2035 came early | Farid Zakaria’s Blog
domain: fzakaria.com
source_date: '2026-11-24'
tags:
- nix
- emulator
- web-dev
summary: Farid Zakaria describes how trynix.dev, a browser-based Nix environment,
  now boots GUI programs thanks to unkernel, a Linux kernel compiled to WebAssembly
  that runs the kernel and system components at wasm speed. This makes Wayland desktops,
  GL graphics, audio, networking, and even Firefox running inside a Firefox tab possible
  directly in the browser, with reported speedups of 2x to 32x over qemu-wasm. He
  frames this as an early arrival of the future Gary Bernhardt satirized in "The Birth
  & Death of JavaScript," where the browser effectively becomes the operating system.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# 2035 came early | Farid Zakaria’s Blog

> **tl;dr** [trynix.dev](https://trynix.dev/) boots GUI programs now. Try [solitaire](https://trynix.dev/?pkg=aisleriot&engine=unkernel&run=sol+%26&boot=1), [GL gears](https://trynix.dev/?pkg=mesa-demos&engine=unkernel&run=es2gears_wayland+%26&boot=1), [xeyes](https://trynix.dev/?pkg=xeyes&engine=unkernel&run=xeyes+%26&boot=1), [a voice](https://trynix.dev/?pkg=espeak-ng&engine=unkernel&run=espeak-ng+%27Hello+from+the+Nix+multiverse%27&boot=1), [the weather over curl](https://trynix.dev/?pkg=curl&engine=unkernel&run=curl+-s+wttr.in%2FSan%2BFrancisco%3F0&boot=1), or [Firefox](https://trynix.dev/?pkg=firefox&engine=unkernel&mem=2048&run=firefox+%26&boot=1).

I remember watching the talk [The Birth & Death of JavaScript](https://www.destroyallsoftware.com/talks/the-birth-and-death-of-javascript) by [Gary Bernhardt](https://x.com/garybernhardt) and falling in love with the whimsical yet dreadfully serious unfolding of the story of how JavaScript will come to dominate all software.

Others have noted the inevitability of JavaScript’s dominance, so perhaps it was not surprising that Atwood’s Law holds true.

> **Atwood’s Law**Any application that can be written in JavaScript, will eventually be written in JavaScript.
> — [Jeff Atwood, 2009](https://blog.codinghorror.com/all-programming-is-web-programming/)

I highly recommend watching the talk if you have not already seen it, but the short and skinny is a lookback from 2035 and how JavaScript came to be the defacto language for all software.

In Bernhardt’s retelling of events, the date is worked back from 2035, however unsurprisingly, large language models have rapidly sped up the timeline. What was once perceived to be the end-state at 2035 has arrived years earlier and you can witness it unfolding at [trynix.dev](https://trynix.dev/).

[image/svg+xml


Matplotlib v3.10.5, https://matplotlib.org/








































































JavaScript


the war


JavaScript dies


trynix, Nov 2026


asm.js


GIMP in a tab


METAL


written in ten days;

every browser runs it


2020 to 2025:

five years of nothing


nobody writes it;

everything runs on it


Firefox on Linux,

in a browser tab


C and C++ compile to it

at near-native speed


desktop programs

compiled for the web


the browser's VM

becomes the OS


1995


2005


2015


2025


2035](/assets/figures/1eb97ed6b05abb19.svg "Open this figure on its own")

One of the most impressive creations I’ve managed to build leveraging [nixpkgs-multiverse](/2026/08/09/nixpkgs-multiverse-every-version-that-ever-existed) is [https://trynix.dev](https://trynix.dev/).

It still baffles my mind that I can run **any Nix package**, over 300,000 distinct package versions, straight from my browser. Truly insane capability.
I was however a little dismayed at the speed of the QEMU emulation in the browser. It was slow enough that the creation tipped more towards novelty than practicality.

I woke on November 20th and saw [Domen Kožar](https://x.com/domen_koz) sharing a single message in our [TacoSprint](https://tacosprint.org) Discord channel: [unkernel.dev](https://unkernel.dev)

[![A message from Domen sharing the website unkernel.dev on a Discord channel](/assets/images/derived/domen_discord_unkernel-1404w.png)](/assets/images/domen_discord_unkernel.png)

It was the fast browser Linux experience I had sought to achieve, *but with Nix*.

> **Aside**
> What is [unkernel](https://unkernel.dev)?
> It is Linux compiled *to* WebAssembly, allowing the kernel and system components to run at wasm speed while only user programs are emulated. It was published by [Pooya Parsa](https://x.com/_pi0_) on November 19th, 2026.

In an AI induced manic frenzy, I adopted the new engine along with a slough of long-wished features almost immediately.

[image/svg+xml


Matplotlib v3.10.5, https://matplotlib.org/




























Thu











Fri











Sat











Sun











Mon
















a strip that says what is loading











X11 programs











network











sound











downloads on first use











GUI windows on the page











unkernel ships a Wayland desktop











trynix boots on unkernel by default











unkernel on npm




















trynix
















unkernel](/assets/figures/5681e5960a45d5b4.svg "Open this figure on its own")

The proof is in the pudding: unkernel delivers remarkable speed improvements over [qemu-wasm](https://github.com/ktock/qemu-wasm),[1](#fn:patches) especially on first runs where kernel work dominates. The new engine is able to deliver 2x to 32x faster performance depending on the workload.[2](#fn:benchmark)

[image/svg+xml


Matplotlib v3.10.5, https://matplotlib.org/




























0.01











0.1











1











10











100
















opencode --version











python, 3M-iteration sum()











python3 -c 'print(1)'











jj --version











rg --version











hello


































2x faster


3x faster


5x faster


10x faster


10x faster


32x faster


seconds, first run (log scale)
















qemu-wasm













unkernel](/assets/figures/fac33be8073e6c8f.svg "Open this figure on its own")

JavaScript & WebAssembly nirvana.

Amazingly not only does the kernel boot quickly, it also enables networking, full-fledged graphical and audio experiences directly in the browser.

**Windows.** A program’s Wayland surfaces are composited in the page by [wland](https://github.com/pithings/wland), and they float over the terminal you started them from.

[![trynix.dev in a browser, with xeyes, an X11 program, in a window over the console](/assets/images/trynix-xeyes.webp)](/assets/images/trynix-xeyes.webp)

**GL.** The VM includes a minimal Mesa build with only the virgl driver, compiled to WebAssembly, rendering through your browser’s WebGL2.

[![trynix.dev in a browser, with es2gears drawing through WebGL2 in a window over the console, and the terminal reporting about 60 frames a second](/assets/images/trynix-gears.webp)](/assets/images/trynix-gears.webp)

**Sound.** The VM has an ALSA sound card, and can play audio through your browser.

[![trynix.dev in a browser, with espeak-ng typed at the prompt and the console bar saying "sound: click to play"](/assets/images/trynix-voice.webp)](/assets/images/trynix-voice.webp)

**Network.** `curl`, `git clone` and `pip install` work. Each TCP connection goes over one WebSocket to a [Wisp](https://github.com/MercuryWorkshop/wisp-protocol) relay.[3](#fn:wisp)

[![trynix.dev in a browser, with curl in the guest printing a live San Francisco weather report from wttr.in](/assets/images/trynix-weather.webp)](/assets/images/trynix-weather.webp)

The best joke in Bernhardt’s talk is a browser running inside another browser: the Windows GIMP under Wine, in Chrome, in Firefox. Of course, I had to try it with trynix. 😈

[image/svg+xml


Matplotlib v3.10.5, https://matplotlib.org/





















































GIMP


Wine


X Windows


CC


asm.js


Chrome


Cacao


CC


asm.js


Firefox


trynix.dev


Firefox


Wayland


Linux


WebAssembly


trynix


Firefox


Wayland


Linux


WebAssembly


trynix


Firefox


Bernhardt's 2035, drawn in 2014


trynix, November 2026](/assets/figures/9c559fe641a99a3c.svg "Open this figure on its own")

Here is [Firefox in trynix](https://trynix.dev/?pkg=firefox&engine=unkernel&mem=2048&run=firefox+https%3A%2F%2Ftrynix.dev+%26&boot=1), and it loading [trynix.dev](https://trynix.dev), and then loading Firefox again inside itself.[4](#fn:inception)

[![trynix.dev in a browser, booted with Firefox; that Firefox shows trynix.dev booting Firefox again, and the inner Firefox shows trynix.dev](/assets/images/trynix-inception.webp)](/assets/images/trynix-inception.webp)

Sit and bask in that insanity. That is Firefox, on Linux compiled to WebAssembly, in a Firefox tab, loading the site and then loading Firefox again inside itself. 🤯

2035 came early.
