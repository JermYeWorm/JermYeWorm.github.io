---
title: "VASPatch"
permalink: /portfolio/vaspatch/
redirect_from:
  - /portfolio/1_wearable_hemo_device/
excerpt: "A wearable for continuous at-home monitoring of hemodialysis vascular access. 2023 to present.<br/><br/><img src='/images/vaspatch/v2-exploded.jpg' alt='Exploded render of the VASPatch V2 hub and electrode patch'>"
collection: portfolio
---

<img class="logo-inline" src="/images/vaspatch/vaspatch-logo.png" alt="VASPatch logo">

**Continuous vascular access surveillance for hemodialysis patients.**
Shah Lab, University of Maryland, Feb 2023 to present. Advisor: Prof. Sahil Shah. Clinical co-PI: Dr. Matthew Weir, Division of Nephrology, University of Maryland School of Medicine.

<p class="quick-links"><a href="https://youtu.be/ZMXzoks5MnI">Demo video</a> · <a href="https://doi.org/10.1109/MWSCAS60917.2024.10658959">Paper (MWSCAS 2024)</a> · <a href="/files/VASPatch_Overview_Deck.pdf">Slide deck</a> · <a href="https://eng.umd.edu/news/story/umd-team-secures-200000-to-commercialize-wearable-vascular-monitor">UMD news story</a></p>

<figure class="fig">
  <img src="/images/vaspatch/v2-exploded.jpg" alt="Exploded render of VASPatch V2: a clear domed enclosure, stacked circuit boards and battery, and a ring-shaped mount on a flexible electrode patch">
  <figcaption>VASPatch V2 (2026): a reusable electronic hub on a replaceable printed electrode patch.</figcaption>
</figure>

## The problem

Hemodialysis runs through a vascular access, usually an arteriovenous fistula or graft in the arm. Accesses narrow and clot, and most of that happens at home between clinic visits, where nobody is looking. Today it's caught by symptoms and physical exams, or after the access has already failed, which means emergency surgery and a catheter. About two in three patients go through an access failure every year.

## The approach

VASPatch is a self-applied patch that tracks access health continuously at home. A rechargeable hub snaps onto a replaceable printed electrode patch and combines bioimpedance, ECG, optical, motion, and thermal sensing. Processing happens on the device, and results go to a dashboard for the care team.

The biggest lesson was not technical. We first built VASPatch as a cheaper, wearable Doppler ultrasound. Then I interviewed nephrologists, surgeons, nurses, and patients through NSF I-Corps and learned that dialysis clinics rarely use Doppler for surveillance, because a flow number alone doesn't tell them how to intervene. We had built it in an engineering lab, for an engineer. So VASPatch now tracks baseline-relative trends for each patient instead of absolute flow, which fits how clinicians actually make decisions.

## Iterations

**ECG board (2023).** My first lab project: a discrete-component ECG board, built while I was still learning circuit design and PCBs.

<div class="gallery">
  <figure>
    <img src="/images/vaspatch/ecg-board-2023.jpg" alt="Green PCB labeled ECG Board V1 with discrete components, a wireless module, and a connector" loading="lazy">
    <figcaption>ECG Board V1 (2023).</figcaption>
  </figure>
  <figure>
    <video controls muted playsinline preload="none" poster="/images/vaspatch/ecg-board-test-2023-poster.jpg">
      <source src="/images/vaspatch/ecg-board-test-2023.mp4" type="video/mp4">
    </video>
    <figcaption>First test with gel electrodes. It's an ECG if you squint (2023).</figcaption>
  </figure>
</div>

**V0 (early 2024).** Exploratory bioimpedance with gel electrodes and eval boards wired to an Arduino Nano BLE, to test the processing pipeline end to end. The cables and big electrodes made noise and SNR a constant fight, which pushed everything onto one board.

<div class="gallery">
  <figure>
    <img src="/images/vaspatch/v0-discrete-electrodes.jpg" alt="Four gel electrodes on a forearm, wired to an evaluation board on a desk" loading="lazy">
    <figcaption>V0: discrete electrodes on the forearm, cabled to an eval board.</figcaption>
  </figure>
  <figure>
    <img src="/images/vaspatch/v0-pipeline-test.jpg" alt="Arduino Nano BLE on a breadboard, jumper-wired to an evaluation board" loading="lazy">
    <figcaption>V0: testing embedded algorithms on an Arduino Nano BLE.</figcaption>
  </figure>
</div>

**V1 (late 2024 to early 2026).** The first integrated board: front ends, microcontroller, and BLE on one coin-cell-powered PCB, described in our [MWSCAS 2024 paper](https://doi.org/10.1109/MWSCAS60917.2024.10658959). V1 stayed in use through early 2026.

<div class="gallery">
  <figure>
    <img src="/images/vaspatch/v1-pcb.jpg" alt="Bare VASPatch V1 circuit board with a wireless module and coin-cell holder" loading="lazy">
    <figcaption>V1 board.</figcaption>
  </figure>
  <figure>
    <img src="/images/vaspatch/v1-debug.jpg" alt="V1 board with jumper wires soldered to test points and a ribbon cable to a debug probe" loading="lazy">
    <figcaption>Bring-up: jumper wires on test points, programmed and debugged through a J-Link.</figcaption>
  </figure>
  <figure>
    <img src="/images/vaspatch/v1-worn.jpg" alt="V1 board taped to a forearm with a flexible electrode strip" loading="lazy">
    <figcaption>V1 on the forearm with a flexible electrode strip.</figcaption>
  </figure>
  <figure>
    <img src="/images/vaspatch/v1-lab.jpg" alt="Me in a lab coat with my forearm raised, wearing the V1 device" loading="lazy">
    <figcaption>Wearing V1 at the Fischell Institute.</figcaption>
  </figure>
</div>

**V2 (2026).** The clinical version, redesigned for the patient study. The hub shrank from 130 mm to about 30 mm and now sits in its own enclosure on a replaceable patch. The docking station for charging, programming, and calibration was designed alongside it.

<div class="gallery">
  <figure class="contain">
    <img src="/images/vaspatch/v2-arm.jpg" alt="Render of the VASPatch V2 hub on a forearm" loading="lazy">
    <figcaption>V2 on the arm.</figcaption>
  </figure>
  <figure class="contain">
    <img src="/images/vaspatch/v1-v2-comparison.jpg" alt="Side-by-side renders of V1 and V2 on a forearm, with V1 spanning 130 mm and V2 about 30 mm" loading="lazy">
    <figcaption>V1 (MVP, 130 mm) vs. V2 (clinical, 30 mm).</figcaption>
  </figure>
  <figure class="contain">
    <img src="/images/vaspatch/v2-dock.jpg" alt="Render of the docking station PCB with a V2 hub seated in it" loading="lazy">
    <figcaption>V2 docking station for charging, programming, and calibration.</figcaption>
  </figure>
</div>

<figure class="fig">
  <video autoplay muted loop playsinline preload="metadata" poster="/images/vaspatch/v2-animation-poster.jpg" aria-label="Animation of the VASPatch V2 hub assembling onto its electrode patch">
    <source src="/images/vaspatch/v2-animation.mp4" type="video/mp4">
  </video>
  <figcaption>V2 mechanical integration.</figcaption>
</figure>

## Validation

In healthy volunteers under graded occlusion, VASPatch's flow index tracked clinical Doppler ultrasound closely: Spearman ρ = 0.98 against Doppler volumetric flow (n = 8). The hardware architecture is in our [MWSCAS 2024 paper](https://doi.org/10.1109/MWSCAS60917.2024.10658959).

## Clinical translation

- **Patient study (ongoing).** A $180K TEDCO Maryland Innovation Initiative award funds our first longitudinal study in hemodialysis patients with the University of Maryland Medical System. I was the lead writer. PIs: Prof. Shah and Dr. Weir.
- **Patent.** U.S. patent application 19/569,422, filed March 2026 through UM Ventures.
- **Customer discovery.** 32 NSF I-Corps interviews with nephrologists, vascular surgeons, dialysis staff, and patients.
- **Regulatory.** Planning the FDA pathway with the Fischell Institute.

## Recognition

First place and the Steven H. Krosnick Prize ($20K) in the [2026 NIH/NIBIB DEBUT Challenge](https://venturewell.org/debut-2026-winners/), out of 119 teams from 64 universities. We presented at the BMES Annual Meeting in Orlando in October 2026. Earlier, the MWSCAS paper was named a Top Contribution at the conference.

<div class="gallery">
  <figure>
    <img src="/images/vaspatch/bmes-2026-talk.jpg" alt="The VASPatch team presenting at a podium beside a slide announcing the DEBUT Challenge prize" loading="lazy">
    <figcaption>DEBUT first-prize presentation, BMES 2026.</figcaption>
  </figure>
  <figure>
    <img src="/images/vaspatch/bmes-2026-team.jpg" alt="Five team members in business attire with conference badges at BMES 2026" loading="lazy">
    <figcaption>The team at BMES 2026.</figcaption>
  </figure>
</div>

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/ZMXzoks5MnI" title="VASPatch demo video" loading="lazy" allow="encrypted-media; picture-in-picture" allowfullscreen></iframe>
</div>

### Slide deck

<object class="pdf-embed" data="/files/VASPatch_Overview_Deck.pdf" type="application/pdf">
  <p><a href="/files/VASPatch_Overview_Deck.pdf">Download the VASPatch slide deck (PDF)</a></p>
</object>

## Team

There were no grad students on the project, so it runs on undergrads. I've mentored five: one co-authored the MWSCAS paper, and three ran the healthy-volunteer study and co-presented the DEBUT-winning work. Faculty and advisors: Prof. Sahil Shah (PI), Dr. Matthew Weir (clinical co-PI), and Dr. Martha Wang (regulatory advisor, Fischell Institute).
