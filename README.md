# Caravel User Project

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0) [![UPRJ_CI](https://github.com/chipfoundry/caravel_user_project/actions/workflows/user_project_ci.yml/badge.svg)](https://github.com/chipfoundry/caravel_user_project/actions/workflows/user_project_ci.yml)

| :exclamation: Important Note            |
|-----------------------------------------|

# Cache-Aware Performance Counters for Microwatt

## ?? Project Description
This project focuses on extending the **Microwatt OpenPOWER core** by incorporating additional **hardware performance counters** that are specifically designed to monitor cache behavior. In its current state, Microwatt provides a simple and minimal implementation of the OpenPOWER ISA but lacks detailed performance monitoring features. The enhancement proposed in this work introduces counters that will keep track of **data cache hits and misses**, and optionally **instruction cache misses**. These counters will be accessible through newly defined **Control and Status Registers (CSRs)**, enabling software running on Microwatt to read and reset them.  

By making these counters available at the software level, users will be able to directly observe how different memory access patterns affect cache efficiency. This visibility is valuable for debugging, optimization, and educational purposes. For instance, developers can easily distinguish between workloads that reuse cached data effectively and those that cause frequent cache misses, leading to performance degradation.  

---

## ?? Motivation
Modern processors universally include **Performance Monitoring Units (PMUs)**, which are specialized subsystems that allow developers to profile and optimize programs by tracking low-level hardware events. Among these events, cache performance is one of the most critical, as the latency of memory accesses is a key factor in determining overall execution speed. Programs that suffer from frequent cache misses spend a significant amount of time waiting on slower memory accesses, which negatively affects both performance and energy efficiency.  

Since Microwatt is intended as a lightweight, educational, and experimental CPU design, the absence of such monitoring support limits its usefulness for performance exploration. By integrating cache-aware counters, Microwatt will gain an important feature that brings it closer to real-world CPUs. At the same time, the simplicity of the implementation makes it suitable for a mini-project that can be completed within a short timeframe and verified using standard open-source toolflows such as the **Skywater 130nm (SKY130)** process.  

---

## ?? Objectives
The primary objective of this project is to design, implement, and integrate **cache-aware performance counters** into the Microwatt core. These counters will increment whenever a cache hit or miss occurs, allowing users to measure cache activity accurately. In addition to simply tracking events, the counters will be exposed via **CSRs**, which ensures that they are easily accessible to software running on the processor.  

Another objective is to make the counters **resettable** through CSR writes, enabling repeated experiments and controlled benchmarking without requiring a full system reset. To demonstrate the usefulness of these extensions, sample **C programs** will be developed that intentionally generate workloads with predictable cache behaviors, such as array traversals that either fit within the cache (high hit rate) or exceed cache size (high miss rate). The results will then be validated through simulation and waveform analysis to confirm correct functionality.  

---

## ??? Methodology
The implementation process will begin with a detailed study of Microwatt’s **cache RTL design** to identify where hit and miss signals are generated. Once these points are located, a set of small counter modules will be added to increment on these events. Care will be taken to ensure that the counters are **synchronous with the processor clock** and can be reset or cleared reliably.  

The next step will be to extend Microwatt’s **CSR subsystem** so that the counters can be read by software. A simple **read-only mapping** will allow programs to query the current counter values, while a **write-to-clear mechanism** will reset them. After integrating this functionality, **testbenches** will be written to simulate workloads and verify that the counters behave as expected. Finally, **demonstration programs** in C will be used to validate the implementation at the software level and provide evidence of correct operation.  

---

## ?? Project Timeline (4 Weeks)
- **Week 1:** Study Microwatt’s cache modules, finalize the design of counters, and prepare integration points.  
- **Week 2:** Implement cache hit/miss counters in RTL and integrate them into the cache pipeline.  
- **Week 3:** Expose the counters via CSRs, implement reset logic, and verify functionality with testbenches.  
- **Week 4:** Develop demonstration programs in C, run experiments to validate counters, and document results in the final report.  

---

## ?? Expected Deliverables
The outcomes of this project will include:  
1. RTL code implementing cache-aware counters.  
2. CSR integration within the Microwatt core for software access.  
3. Simulation testbenches and waveform results confirming counter accuracy.  
4. Demonstration programs in C showcasing different cache behaviors.  
5. A final **project report** (approximately 15 pages) summarizing the motivation, design, implementation, verification, and conclusions.  

---

## ? Conclusion
In summary, this project proposes the design and integration of **cache-aware performance counters** into the Microwatt core. The enhancement addresses an important gap in the existing implementation by enabling performance monitoring at the hardware level. The proposed work is well-scoped for a mini-project, with a clear set of deliverables that can be achieved within one month under a limited weekly time commitment. The end result will not only enrich Microwatt as an educational CPU core but also provide a meaningful demonstration of extending processor functionality through simple yet impactful hardware design.