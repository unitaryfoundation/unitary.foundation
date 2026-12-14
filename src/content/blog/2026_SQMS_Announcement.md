---
title: "Open-Source Qudit Benchmarking: Inside Unitary Foundation’s Collaboration with SQMS"
author: Changhao Li, Ben Castanon, Veena Vijayakumar
day: 14
month: 12
year: 2026
tags: 
 - metriq
 - research
 - community
 - partnership
---

### The SQMS collaboration
Since April 2026, Unitary Foundation has been working with [Superconducting Quantum Materials and Systems Center (SQMS)](https://sqmscenter.fnal.gov/) at Fermilab to extend the Metriq open benchmarking effort to qudit systems. The collaboration focuses on general qudit systems including superconducting cavity platforms, where quantum information can be encoded in multiple photon-number states of a single mode. Benchmarking helps establish whether a qudit’s additional levels translate into reliable computational capability as control complexity increases. We built on Metriq’s existing benchmark interfaces and result-reporting conventions, adapting them to qudit workflows. SQMS’s existing single-mode Quantum Volume protocol provided a practical starting point for assessing circuit-level performance.


## The `metriq-qudits` Package
A major outcome of this collaboration is [metriq-qudits](https://github.com/unitaryfoundation/metriq-qudits), an open-source project released under the Unitary Foundation umbrella in August 2026. Working with SQMS, we prepared its single-mode qudit Quantum Volume benchmark for public release under the Apache 2.0 license. The project provides a shared implementation that researchers in the community can inspect, run, and extend, bringing cavity-qudit benchmarking into the broader Metriq effort. Since the release, we have continued maintaining the repository and contributing to discussions on qudit Quantum Volume benchmark design.  

The released implementation uses an echoed conditional displacement (ECD) gate set and connects gate-parameter optimization, physical control-pulse construction, and displaced-frame simulation. It supports simulated benchmark experiments under ideal conditions and across a range of noise strengths, allowing researchers to examine how compilation and control noise affect performance. A calibration step selects the number of additional Fock levels included above the computational subspace to stabilize compilation. The current workflow runs on CPUs through JAX and provides a foundation for further development toward hardware execution and additional qudit benchmarks. We plan to extend this repository by adding multi-mode qudit quantum volume and more general qudit benchmarks. We hope it can enable researchers to reproduce simulations, adapt the benchmark to their own studies, and contribute improvements to an evolving community resource for qudit benchmarking.


## Ongoing ELPG research
Alongside this open-source work, we are developing a cavity-adapted generalization of error per layered gate (EPLG). The usual qubit protocol counts two-qubit gates, which does not directly capture the control cost of single-cavity qudit operations. Our work examines normalization by native control-operation counts and studies the resulting benchmark as a function of encoding dimension, cEPLG(d). We have developed an initial theoretical framework and carried out exploratory single-cavity randomized benchmarking simulations. The goal is to understand how these error mechanisms shape performance as the qudit dimension increases.


## Get involved
A special thank you to our colleagues at SQMS for bringing us onto this project to perform this valuable research for our open source community.
Check out the metriq-qudits repo and contribute new qudit benchmarks [through this link](https://github.com/unitaryfoundation/metriq-qudits). We’ll see you on GitHub! 
