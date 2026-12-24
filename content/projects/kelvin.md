---
title: "Kelvin"
headline: "Kelvin: a faster way to design circuit boards, by hand or with an agent"
summary: "A free, open-source PCB editor written in Rust. Opens and saves KiCad 10 projects, puts six editors in one window, and lets Claude Code, Codex or Cursor work on the open board."
kind: "PCB design app"
platform: "macOS, Windows and Linux"
status: "Beta, open source"
category: "DesignApplication"
license: "GPL-3.0-or-later"
publishedAt: "2026-12-03"
updatedAt: "2026-12-24"
site: "https://trykelvin.app"
repo: "https://github.com/hridaya423/kelvin"
image: "/projects/kelvin.jpg"
---

KiCad can design almost any circuit board, but it splits the work across separate windows, and checking a big board means sitting and waiting. Kelvin is my port of KiCad 10.0.8 to Rust. It reads and writes the same project files, so you can open a board in Kelvin, work on it, and go back to KiCad whenever you like.

The board, schematic, 3D, Gerber, footprint and symbol editors share one window. Select a voltage regulator in the schematic, switch to the board, and you land on the same part. You can also split the window and watch the assembled board while you route.

![Kelvin's 3D view of KiCad's PIC programmer demo board, with its sockets, capacitors and LEDs in place.](/projects/kelvin/app.jpg)

## Less waiting

I timed Kelvin against KiCad 10.0.8 on the Jetson AGX Thor baseboard, using a Windows PC with an i9-13900K. Each figure is the median of three runs after a warm-up:

| Job | KiCad | Kelvin |
|---|---|---|
| Design rule check | 29.00 s | 1.39 s |
| Gerber export | 11.58 s | 0.91 s |
| Design rule check with zone refill | 53.20 s | 4.80 s |

Both programs found the same 578 violations. Across 106 command-line jobs on KiCad's demo projects, Kelvin took a median of 10.7% of KiCad's time and 19% of its peak memory. KiCad ran first in every pair, so file caching may have helped Kelvin a little.

## Giving an agent the board

Kelvin includes an MCP server. An agent can work on the project files, or attach to the board you have open and propose changes there. In Review mode, nothing is applied until you accept it.

I gave Claude Sonnet 5.5 the same eight PCB tasks with each tool. It passed all eight with both, and used 56.3% fewer tokens in total with Kelvin. Most of that came from two board designs, which made up 75% of the savings. KiCad used fewer tokens on two of the other tasks. Each task ran once per tool, so treat it as a small sample.

## What's still rough

Kelvin is an early beta and can still crash. Work on a copy of your project, and run KiCad's own checks before you send a board to a fab. The autorouter handles small and medium two-layer boards; dense layouts still need routing by hand. The Windows and Linux downloads aren't signed, so Windows may warn you the first time you open it.

## Try it

[Download Kelvin](https://trykelvin.app) for Apple silicon Macs, Windows or Linux, then open the `pic_programmer` demo project. To connect Claude Code on a Mac:

```sh
/Applications/Kelvin.app/Contents/MacOS/kelvin ax setup --install claude-code
```

Site: [trykelvin.app](https://trykelvin.app). Benchmarks: [trykelvin.app/speed](https://trykelvin.app/speed/). Source: [github.com/hridaya423/kelvin](https://github.com/hridaya423/kelvin) (GPL-3.0-or-later).

The board pictured is [KiCad's PIC programmer demo](https://gitlab.com/kicad/code/kicad/-/tree/10.0.8/demos/pic_programmer), used under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Kelvin is an independent project and isn't endorsed by KiCad.
