# Caravel User Project

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0) [![UPRJ_CI](https://github.com/chipfoundry/caravel_user_project/actions/workflows/user_project_ci.yml/badge.svg)](https://github.com/chipfoundry/caravel_user_project/actions/workflows/user_project_ci.yml)

| :exclamation: Important Note            |
|-----------------------------------------|

# Cache-Aware Performance Counters for Microwatt
# Cache-Aware Performance Counters for Microwatt

## Project Description
This project extends the Microwatt OpenPOWER core by introducing hardware performance counters designed to monitor cache behavior. In its current form, Microwatt provides a minimal implementation of the OpenPOWER ISA and does not include detailed performance monitoring features. The proposed enhancement adds counters that will record data cache hits and misses, and optionally instruction cache misses. These counters will be made accessible through newly defined Control and Status Registers (CSRs), allowing software running on Microwatt to read and reset them as required.

By making these counters available at the software level, users will be able to analyze how different memory access patterns impact cache efficiency. This functionality is valuable for debugging, optimization, and educational exploration. It will also enable clear differentiation between workloads that reuse cached data effectively and those that result in frequent cache misses, leading to reduced performance.

## Motivation
Modern processors commonly include Performance Monitoring Units (PMUs), which enable developers and researchers to profile and optimize software by tracking hardware-level events. Among these events, cache hits and misses are particularly important, as memory access latency significantly influences overall system performance. Programs that experience frequent cache misses spend considerable time waiting for slower memory operations, which negatively affects both performance and energy efficiency.

Microwatt was created as a lightweight, educational, and experimental CPU design. However, the absence of performance monitoring features limits its utility for deeper exploration and performance analysis. By incorporating cache-aware counters, Microwatt will gain an important enhancement that brings it closer to real-world CPUs. At the same time, the implementation remains simple enough to be designed and verified using open-source flows such as the Skywater 130nm (SKY130) process.

## Objectives
The primary objective of this project is to design, implement, and integrate cache-aware performance counters into the Microwatt core. These counters will increment on each cache hit or miss, enabling accurate measurement of cache activity. The counters will be exposed through CSRs to ensure straightforward access from software.

An additional objective is to allow counters to be reset through CSR writes, supporting repeated experiments and controlled benchmarking without requiring a full system reset. To demonstrate the functionality, C programs will be developed to generate workloads with predictable cache behaviors. For example, one workload will consist of array accesses that fit entirely within the cache, producing a high hit rate, while another will exceed the cache size, resulting in a high miss rate. The counters will be validated through simulation and waveform analysis to ensure accuracy.

## Methodology
The implementation will begin with a detailed study of Microwatt’s cache RTL design to identify where hit and miss signals are generated. Based on this analysis, dedicated counter modules will be added to increment on these events. The counters will be designed to remain synchronous with the processor clock and to support reset functionality.

Subsequently, Microwatt’s CSR subsystem will be extended to provide access to the counters. A read-only mapping will allow software to query counter values, while a write-to-clear mechanism will reset them. Verification will be performed through testbenches that simulate different workloads, and C programs will be used to validate behavior at the software level.

## Project Timeline (4 Weeks)
- Week 1: Study Microwatt’s cache modules, finalize counter design, and prepare integration points.  
- Week 2: Implement cache hit/miss counters in RTL and integrate them into the cache pipeline.  
- Week 3: Extend the CSR subsystem, implement reset logic, and verify functionality through simulation.  
- Week 4: Develop demonstration programs in C, validate results with experiments, and prepare documentation.  

## Expected Deliverables
The outcomes of this project will include:  
1. RTL code implementing cache-aware counters.  
2. CSR integration within the Microwatt core for software access.  
3. Simulation testbenches and waveform results confirming counter accuracy.  
4. Demonstration programs in C showcasing different cache behaviors.  

## Conclusion
This project proposes the design and integration of cache-aware performance counters into the Microwatt core. The enhancement addresses a significant gap in the existing implementation by enabling performance monitoring at the hardware level. The work is well scoped, with clear deliverables that can be achieved in a defined timeframe. The final outcome will enrich Microwatt as an educational and experimental CPU core, while providing a practical example of extending processor functionality through a focused and meaningful hardware design.
mitment. The end result will not only enrich Microwatt as an educational CPU core but also provide a meaningful demonstration of extending processor functionality through simple yet impactful hardware design.
