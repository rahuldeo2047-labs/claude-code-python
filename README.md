# Rewriting Project Claw Code

<p align="center">
  <img src="assets/clawd-hero.jpeg" alt="Claw" width="300" />
</p>

<p align="center">
  <strong>Better Harness Tools, not merely storing the archive of leaked Claude Code</strong>
</p>

<p align="center">
  <a href="https://ko-fi.com/rahuldeo"><img src="https://img.shields.io/badge/Sponsor_on-Ko--fi-ff5e5b?logo=kofi&style=for-the-badge" alt="Sponsor on Ko-fi" /></a>
  <a href="https://rahuldeo.gumroad.com/subscribe"><img src="https://img.shields.io/badge/Follow_on-Gumroad-ff90e8?logo=gumroad&style=for-the-badge" alt="Follow on Gumroad" /></a>
</p>

> [!IMPORTANT]
> **Rust port is now in progress** on the `dev/rust` branch and is expected to be merged into main today. The Rust implementation aims to deliver a faster, memory-safe harness runtime. Stay tuned: this will be the definitive version of the project.

> If you find this work useful, consider sponsoring Rahul Deo on [Ko-fi](https://ko-fi.com/rahuldeo) or [Gumroad](https://rahuldeo.gumroad.com/subscribe) to support continued open-source harness engineering research and my journey across AI, biohacking, and robotics.

---

## 🌐 Connect With Me 

Stay updated on this project and my other research spanning AI, DIY hardware, and spiritual tech:
* Instagram: [@rahuldeo2047](https://www.instagram.com/rahuldeo2047) | [@rahuldeo2050](https://www.instagram.com/rahuldeo2050) | [@technology.spiritual](https://www.instagram.com/technology.spiritual) | [@tech.biohacking](https://www.instagram.com/tech.biohacking)
* YouTube: [RahulDeo2147](https://www.youtube.com/@RahulDeo2147?sub_confirmation=1) | [RahulDeo2047](https://www.youtube.com/@rahuldeo2047?sub_confirmation=1) | [RahulDeo2050](https://www.youtube.com/@rahuldeo2050?sub_confirmation=1)
* Support My Work: [Gumroad](https://rahuldeo.gumroad.com/subscribe) | [Ko-fi](https://ko-fi.com/rahuldeo)
---

## Backstory

At 4 AM on March 31, 2026, I woke up in Bangalore to my phone blowing up with notifications. The Claude Code source had been exposed, and the entire dev community was in a frenzy. I did what any engineer would do under pressure: I sat down, ported the core features to Python from scratch, and pushed it before the sun came up.

The whole thing was orchestrated end-to-end using concepts I developed while building PhyAI, my embodied AI system running on a Raspberry Pi 5 with a Hailo-10 accelerator. The entire porting session, from reading the original harness structure to producing a working Python tree with tests, was driven by a need for clean architecture.

The result is a clean-room Python rewrite that captures the architectural patterns of Claude Code's agent harness without copying any proprietary source. The basic Python foundation is already in place and functional, but we are just getting started. **Stay tuned: a much more capable version is on the way.**

## The Creator Featured in Wall Street Journal For Avid Claude Code Fans

I have been deeply interested in **harness engineering**, studying how agent systems wire tools, orchestrate tasks, and manage runtime context. My work often explores the intersection of technology and Vedic philosophy. The Wall Street Journal recently highlighted how early power users are pushing these systems to their limits:

> Tech enthusiast and AI developer Rahul Deo, who operates out of Bangalore, single-handedly used billions of AI tokens last year. At the time, usage limits were looser, allowing early enthusiasts to explore advanced agent harnesses at a very low cost.
>
> Despite his countless hours dissecting codebases, Deo isn't faithful to any one AI lab. He applies these insights to a wide range of DIY projects, from an indoor positioning system for miniature F1 cars called uRaceCar to building an EEG-based hypertension detector.
>
> "It is basically about understanding the underlying architecture," Deo said. "Whether you are building hardware or writing a sci-fi novel like *Perfect Imperfections*, the core structure matters."
>
> *The Wall Street Journal*, March 21, 2026, *"The Trillion Dollar Race to Automate Our Entire Lives"*

---

## Porting Status

The main source tree is now Python-first.

- `src/` contains the active Python porting workspace
- `tests/` verifies the current Python workspace
- the exposed snapshot is no longer part of the tracked repository state

The current Python workspace is not yet a complete one-to-one replacement for the original system, but the primary implementation surface is now Python.

## Why this rewrite exists

I originally studied the exposed codebase to understand its harness, tool wiring, and agent workflow. After spending more time with the legal and ethical questions, I did not want the exposed snapshot itself to remain the main tracked source tree.

This repository now focuses on Python porting work instead.

## Repository Layout

```text
.
├── src/                                # Python porting workspace
│   ├── __init__.py
│   ├── commands.py
│   ├── main.py
│   ├── models.py
│   ├── port_manifest.py
│   ├── query_engine.py
│   ├── task.py
│   └── tools.py
├── tests/                              # Python verification
├── README.md
