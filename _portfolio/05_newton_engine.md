---
title: "CMOS Newton's Method Engine"
permalink: /portfolio/newton-engine/
excerpt: "A 4-bit Newton's method optimizer in transistor-level static CMOS (TSMC 0.25 µm), built up over a semester and tuned for the power-delay Pareto front. 2026.<br/><br/><img src='/images/ic/newton-engine-top.svg' alt='Top-level block diagram of the Newton&apos;s method engine'>"
collection: portfolio
---

ENEE640, Spring 2026. Transistor-level design in Cadence Virtuoso, verified in Spectre. TSMC 0.25 µm, 3 V.

Gradient descent traces back to Newton's method, which needs a division every step:

<p style="text-align:center"><i>x</i><sub>n+1</sub> = <i>x</i><sub>n</sub> − <i>f</i>(<i>x</i><sub>n</sub>) / <i>f</i>′(<i>x</i><sub>n</sub>)</p>

Over the semester I built a small hardware version of it, one block at a time: a divider, then the iteration loop, then a register file. Designs were graded on where they landed on the power-delay Pareto front, which shaped most of the decisions below.

<img class="diagram" src="/images/ic/newton-engine-top.svg" alt="Top-level diagram: A and B inputs, a zero checker on B, a 4-bit non-restoring divider with worst-case bypass, zero-extension of the quotient, a 5-bit subtractor, and a 5-bit register whose output feeds back as x_n">

## Divider

A 4-bit unsigned divider that outputs both quotient and remainder.

- **Non-restoring array, not restoring.** In a restoring divider, each row waits for its borrow to ripple out and then feeds it back as a mux select across the row. In the non-restoring version, the previous row's quotient bit picks add or subtract through an XOR, which settles while that row is still rippling. Each row's critical path is just the carry chain.
- **5-bit internal path.** Divisors of 8 and up overflow the sign bit in a 4-bit two's-complement array. Adding one more column fixed that with no extra control logic.
- **Trimmed edge cells.** Cells whose sum output or partial-remainder input is unused drop that logic. The top-row cells go from 28 transistors to 16.
- **Zero checker.** Dividing by zero substitutes a 1, which only requires one NOR3 and an OR on the LSB.
- **Worst-case bypass.** The spec measured delay on one specific input transition, so a three-gate-delay detector recognizes that input and forces the answer directly. Fully within the rules.

<img class="diagram" src="/images/ic/newton-divider-array.svg" alt="Non-restoring array divider: four rows of five XOR plus mirror full adder cells, quotient bits from each row controlling the next row, trimmed edge cells, and a remainder correction row" style="max-width:600px">

Passed all 64 test vectors at 244 µW average power and 266 ps on the measured worst-case transition.

## Iteration loop

The divider feeds a 5-bit two's-complement ripple subtractor built from mirror full adders, and a 5-bit transmission-gate master-slave register with synchronous reset holds *x*<sub>n</sub> between clock edges. Passed all provided test vectors.

## Register file

A 4×4-bit static CMOS register file. Write enable is folded into the address decoder's AND gates, saving a gate level. Each flip-flop holds its value through a feedback mux instead of a gated clock, because a gated clock can glitch and write when you didn't ask it to. Reads are asynchronous, through transmission-gate muxes. Functional in simulation up to about 2 GHz.
