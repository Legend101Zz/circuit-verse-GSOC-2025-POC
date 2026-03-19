# Open Hardware Component Library: CircuitVerse Extension Project

## Project Overview

This repository contains my proposal and initial prototypes for extending **CircuitVerse** by introducing a broader set of advanced hardware components—especially shift registers and sequential circuits. The main goal is to strengthen the bridge between simulation and real-world hardware concepts, making CircuitVerse even more effective as a tool for learning digital electronics.

## Why This Matters

CircuitVerse is an incredible platform for visualizing and experimenting with digital circuits. That said, its component library currently misses some crucial elements—like shift registers and counters—that are core to understanding real-world hardware systems. This project aims to fill that gap by:

1. Adding widely-used components like SISO, SIPO, PIPO, and universal shift registers.
2. Laying the groundwork for future support for hardware-level behavior and integration.

## What You’ll Find in This Repository

The repo is organized to give a clear picture of both the research and the implementation process:

- **`docs/`**: Technical deep dives

  - [`simulator-overview.md`](./docs/simulator-overview.md): Overview of how the simulator works under the hood
  - [`adding-elements.md`](./docs/implementation-details.md): Step-by-step guide to building new components

- [**`images/`**](./images/): Diagrams and screenshots used in documentation

- [**`implementations/`**](./implementations/README.md): Working prototypes

  - Includes SISO, SIPO, PISO, PIPO, bidirectional and universal shift registers
  - Ring Counter and LFSR also implemented as advanced use cases

- [**`suggestions/`**](./suggestions/README.md): Future features and ideas
  - A “Component Explorer” for students to peek inside how components work
  - A drag-and-drop Visual Component Creator—no coding required!

## How I Approached This

The project was broken down into three key phases:

### 1. Understanding CircuitVerse Internals

I started with a deep dive into CircuitVerse’s simulator to understand:

- How components are structured and added
- How the simulation engine processes signals
- How visual rendering and interactivity are handled
- Where and how to plug in new elements

This gave me a solid understanding of how modular and extensible the platform already is, with components building off a shared `CircuitElement` base and defining their behavior, visuals, and serialization logic.

### 2. Building the Core Components

With that knowledge, I implemented several proof-of-concept components:

#### Shift Registers:

- **SISO (Serial In, Serial Out)**
- **SIPO (Serial In, Parallel Out)**
- **PISO (Parallel In, Serial Out)**
- **PIPO (Parallel In, Parallel Out)**
- **Bidirectional Shift Register**
- **Universal Shift Register** — handles all modes of operation

#### Advanced Counters:

- **Ring Counter**
- **Linear Feedback Shift Register (LFSR)** — generates pseudo-random sequences

Each one is functional within CircuitVerse’s simulation environment and adheres to its rendering and interaction standards.

### 3. Looking Ahead — Enhancement Ideas

Once the components were up and running, I explored ways to make CircuitVerse even more interactive and beginner-friendly:

#### Component Explorer

An educational tool that lets users “open up” existing components to see how they’re built and understand their logic—like an IDE for circuit elements.

#### Visual Component Creator

A no-code tool that lets anyone create custom components by connecting blocks and defining behavior without writing a single line of JavaScript.

## What’s Next?

If selected, my plan is to:

1. Finalize, test, and polish all components
2. Write in-depth documentation and tutorials for students and educators
3. Design intuitive icons and UI for each component
4. Begin development on the enhancement tools

These additions will make CircuitVerse a richer and more powerful platform—especially for students transitioning from simulation to real-world digital systems.

---

_This submission is part of my application for the Open Hardware Component Library project under GSoC. Everything here represents my initial research and development effort to show that these ideas are both technically feasible and educationally valuable._

## Development log

### 2025-12-12
- Document the circuit builder so the ordering holds across runs.
- Simplify the component palette so a failure names the thing that actually failed.
- Extract the netlist export so the same input no longer produces two different results.

### 2025-12-14
- Document the netlist export so the cost is paid once instead of once per page.
- Tighten the component palette so the message is written once and read by everyone.

### 2025-12-16
- Validate the circuit builder so the ordering holds across runs.

### 2025-12-23
- Instrument the netlist export so the message is written once and read by everyone.

### 2026-01-26
- Extend the circuit builder so the reported count matches the count actually performed.
- Pin the component palette so a truncated input is rejected rather than silently accepted.

### 2026-01-28
- Pin the component palette so the error survives the round trip instead of being flattened.

### 2026-01-29
- Instrument the component palette so a truncated input is rejected rather than silently accepted.
- Refactor the netlist export so the ordering holds across runs.

### 2026-02-06
- Split the circuit builder so the retry stops at the first success.
- Simplify the netlist export so the retry stops at the first success.
- Unify the component palette so the message is written once and read by everyone.

### 2026-02-07
- Fix the circuit builder so the ordering holds across runs.
- Rework the component palette so the two paths can no longer disagree.
- Validate the netlist export so the old behaviour stays reachable behind the same flag.

### 2026-02-15
- Unify the component palette so the cost is paid once instead of once per page.
- Extract the netlist export so the slow path is only taken when it is needed.

### 2026-02-17
- Document the netlist export so a failure names the thing that actually failed.

### 2026-03-17
- Pin the netlist export so the cost is paid once instead of once per page.
- Pin the component palette so a stale cache cannot outlive its source.

### 2026-03-18
- Guard the netlist export so the two paths can no longer disagree.
- Fix the component palette so the slow path is only taken when it is needed.
- Refactor the circuit builder so the same input no longer produces two different results.

### 2026-03-19
- Harden the circuit builder so the cost is paid once instead of once per page.
- Validate the component palette so the slow path is only taken when it is needed.
