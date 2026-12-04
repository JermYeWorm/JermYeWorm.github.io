---
title: "28 nm ECG Front-End Chip"
permalink: /portfolio/tsmc28-ecg-chip/
excerpt: "Integrated an industry partner's low-EMI digital logic into an ECG front-end chip in TSMC 28 nm. Taped out November 2026.<br/><br/><img src='/images/ic/tsmc28-ecg-afe-chip.jpg' alt='Full-chip layout of the 28 nm ECG front-end chip'>"
collection: portfolio
---

Shah Lab, UMD ECE, with Slip Signal Technologies (an MIT Lincoln Laboratory spinout), through a Maryland Industrial Partnerships (MIPS) project. June 2026 to present.

Switching digital logic generates electromagnetic interference, which can couple into sensitive analog circuits such as a biopotential front end. Our industry partner developed a digital logic family designed to switch with much lower EMI. This project integrates that logic alongside an ECG front end in TSMC 28 nm to measure the improvement on silicon. The chip was taped out in November 2026.

I translated the partner's breadboard-validated logic into TSMC 28 nm, covering schematic design, layout, and verification in Cadence. To make the port reliable, I wrote a Python tool that converts LTspice netlists into Cadence CDL and Spectre netlists, maps devices to the PDK, flags devices that need redesign, and verifies each ported cell's ports and connectivity against the source. I also wrote SKILL scripts for Virtuoso import, parameter restoration, and testbench generation, and set up a golden-model Spectre reference to verify the migration block by block. I am now defining the EMI metrics, including emission spectra and coupling into the ECG band, that we will use to evaluate the chip.

<figure class="fig" style="max-width:420px">
  <img src="/images/ic/tsmc28-ecg-afe-chip.jpg" alt="Full-chip layout of the 28 nm ECG front-end chip, showing the pad ring and two main blocks">
  <figcaption>Full-chip layout as submitted, November 2026.</figcaption>
</figure>
