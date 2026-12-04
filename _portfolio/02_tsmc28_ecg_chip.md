---
title: "28 nm ECG Front-End Chip"
permalink: /portfolio/tsmc28-ecg-chip/
excerpt: "Integrated an industry partner's low-EMI digital logic into an ECG front-end chip in TSMC 28 nm. Taped out November 2026.<br/><br/><img src='/images/ic/tsmc28-ecg-afe-chip.jpg' alt='Full-chip layout of the 28 nm ECG front-end chip'>"
collection: portfolio
---

Shah Lab, UMD ECE, with Slip Signal Technologies (an MIT Lincoln Laboratory spinout), through a Maryland Industrial Partnerships (MIPS) project. June 2026 to present.

Every time a digital gate switches, it radiates a little noise. On a chip that also has to listen to a microvolt-level ECG, that noise lands right where you don't want it. Our industry partner developed a digital logic family that switches with much less electromagnetic interference. The project puts it next to an ECG front end in TSMC 28 nm to see how much quieter the chip gets.

**What I did**

- Brought the partner's breadboard-validated logic into TSMC 28 nm: schematic design, layout, and verification in Cadence.
- Wrote a Python tool that converts LTspice netlists into Cadence CDL and Spectre netlists, maps devices to the PDK, flags anything that needs a redesign, and checks every ported cell's ports and connectivity against the original. Porting by hand is how you end up with a chip that's wrong in 40 places.
- Wrote SKILL scripts for Virtuoso import, parameter restoration, and testbench generation, and set up a golden-model Spectre reference to check the migration block by block.
- Now defining the EMI metrics (emission spectra and coupling into the ECG band) we'll use to measure the improvement.

<figure class="fig" style="max-width:420px">
  <img src="/images/ic/tsmc28-ecg-afe-chip.jpg" alt="Full-chip layout of the 28 nm ECG front-end chip, showing the pad ring and two main blocks">
  <figcaption>Full-chip layout as submitted, November 2026. Low resolution on purpose.</figcaption>
</figure>

The chip is at the fab. I'll characterize it when it comes back.
