---
title: "Cache particle data efficiently"
author: keiran_rowell 
---


**Scipion**: unified under the `SCIPION_SCRATCH` variable

**Relion**: `--preload_images` directly into RAM, `--scratch-dir` for local fast-scratch (this is `$TMPIDR` which is the temporary `/tmp` directory accessed while the job is running.

**CryoSPARC**: CryoSPARC exposes, for each project, a path to cache particle images (equivalent to `--ssdpath` on the command line). CryoSPARC provides a dedicated guide to [SSD Particle Caching in CryoSPARC](https://guide.cryosparc.com/setup-configuration-and-management/software-system-guides/tutorial-ssd-particle-caching-in-cryosparc)
