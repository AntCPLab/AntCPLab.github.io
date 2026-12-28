---
layout: default
title: Grover Is Not as Scary as You Think
parent: Blogs
nav_order: 1001
---

# Grover Is Not as Scary as You Think: Quantum Computing Poses No Practical Threat to Symmetric Encryption

This article is adapted from the [original Chinese article](https://tongsuo.net/watch/grover-aes-128/) published by the same author on the Tongsuo blog.

In theory, Grover's quantum algorithm can reduce the number of searches needed for exhaustive key search from $N$ to $\sqrt{N}$. That is often taken to mean that 128-bit symmetric encryption offers only 64-bit security in the post-quantum era, so one should switch to 256-bit keys to keep 128-bit security. Is that actually true? Let's run the numbers carefully, using AES-128 as an example.

## In a nutshell

- The “128 → 64” claim describes an **ideal mathematical model**. It is not 64-bit security in the conventional sense. Grover's algorithm does not parallelize well. Even under the most optimistic assumptions—that general-purpose quantum computers are already practical and widely available—the resources required to break AES-128 with Grover far exceed everything the world could marshal. NIST reaches the same conclusion in its post-quantum cryptography FAQ [3]: AES-128 will remain safe to use for decades to come.

## 1. The ideal case: why Grover turns $N$ into $\sqrt{N}$

AES-128 has a 128-bit key, so there are $N=2^{128}$ candidates. Classical exhaustive search is straightforward: try candidate keys one by one until the correct one is found. That takes $N$ attempts.

Grover's algorithm uses the quantum mechanism of **amplitude amplification**. The probability of measuring the correct result grows with each iteration, so only about $\sqrt{N}$ rounds are needed for a high success probability. For AES-128, that is on the order of $2^{64}$ search rounds, which is where the “security is halved” claim comes from. [5]

## 2. The parallelization penalty: Grover's Achilles' heel

$2^{64}$ searches is already astronomical: even if each search took only 1 nanosecond ($10^{-9}$ seconds), $2^{64}$ nanoseconds would still take more than 580 years. Why, then, is 64-bit security considered insufficient in the conventional sense? Exhaustive search parallelizes easily: $100\times$ the hardware yields $100\times$ the speedup. A single high-end GPU already has thousands of threads, so with enough hardware, $2^{64}$ computations can be brought down to an acceptable wall-clock time.

Grover's algorithm is a different story. With $100\times$ as many machines, each machine's workload drops to $1/100$ of the original, but because Grover's complexity scales with the square root of the workload, the wall-clock time only drops to $1/10$. In other words, to go $N$ times faster, you need $N^2$ times as many machines. This is Grover's “parallelization penalty” [5]. Grover's $2^{64}$ complexity therefore cannot be solved by simply throwing more hardware at it the way classical exhaustive search can. Let's work through the numbers.

## 3. Even ignoring all engineering difficulties of quantum computers, Grover is already infeasible because of the parallelization penalty

Suppose humanity has solved error correction, cooling, control, and every other engineering challenge of general-purpose quantum computers, and quantum computing is ubiquitous. The goal is to finish breaking AES-128 within one year ($2^{55}$ nanoseconds). That requires splitting the attack into subtasks that each finish within a year. An AES circuit has depth around $2^{10}$ [2]. Assume, very ideally, that a quantum computer takes only 1 nanosecond per circuit layer. Then one year allows $2^{45}$ AES searches, so Grover can search a subspace of size $2^{90}$. The full AES-128 search space of size $2^{128}$ must therefore be split into $2^{38}$ subtasks—hundreds of billions of quantum computers. Even if each machine drew only 1 kilowatt, their annual electricity consumption would be tens of times the world's annual electricity generation [4]! A faster break would, because of Grover's parallelization penalty, require a quadratic increase in resources.

## 4. Engineering constraints on quantum computers drive the cost even higher

The machine assumed above—running stably for a full year, nanosecond-scale circuit layers, only 1 kW of power—is already far beyond today's technology. Reaching that level still requires solving many open problems. Here is where current quantum computers actually stand:

### Stable computation lasts only seconds

The calculation above assumed that a quantum computer could run a task stably for a full year. Grover, however, depends on maintaining quantum state throughout the computation. If that state is lost (cosmic rays, decoherence, or any other fault), the affected task must start over. Quantum state cannot be checkpointed: unlike a classical computer, you cannot save a snapshot and resume after an error. Quantum computations therefore have a hard limit on runtime. One of today's leading machines, Quantinuum's [Helios](https://journals.aps.org/prx/pdf/10.1103/gnq3-c2df), can keep 12 logical qubits running for 2.6 seconds [6]. That is at least seven orders of magnitude short of the one-year target.

AES circuits also need thousands of logical qubits [2]. More qubits mean a lower chance of remaining error-free and a harder job keeping the computation alive, which makes a one-year run even more difficult.

### Each layer of logical computation takes tens of microseconds

The previous section assumed 1 nanosecond per logic-circuit layer. Real machines are nowhere near that. Google's [Willow quantum computer](https://www.nature.com/articles/s41586-024-08449-y), for example, reports an error-correction cycle of 1.1 microseconds, i.e. 1100 nanoseconds [7]. A single logical operation takes tens of error-correction cycles, at least four orders of magnitude away from 1 nanosecond. Grover's parallelization penalty amplifies this gap: with the attack deadline held fixed, a 4-order-of-magnitude increase in time per operation requires an 8-order-of-magnitude increase in resources.

### These two metrics cannot be achieved together

There are several hardware approaches to building quantum computers, each with different strengths and constraints. Trapped-ion systems, for example, can hold a computation for relatively long times, on the order of seconds, but they compute slowly: error-correction cycles are only at the sub-millisecond scale. Superconducting systems compute faster, with microsecond-scale error-correction cycles, but they currently hold a computation for only hundreds of microseconds. Closing this gap between approaches still requires technical breakthroughs.

## 5. Conclusion

Taken together, these arguments show that quantum computers do not pose a practical threat to AES-128. There is no need to switch to 256-bit keys because of Grover.

## References

1. M. Grassl, B. Langenberg, M. Roetteler, R. Steinwandt. [Applying Grover’s Algorithm to AES: Quantum Resource Estimates](https://arxiv.org/abs/1512.04965). PQCrypto 2016.

2. Sarah D., Peter C. [On the Practical Cost of Grover for AES Key Recovery](https://csrc.nist.gov/csrc/media/Events/2024/fifth-pqc-standardization-conference/documents/papers/on-practical-cost-of-grover.pdf). 5th NIST PQC Standardization Conference, 2024.

3. NIST. [Post-Quantum Cryptography FAQs](https://csrc.nist.gov/projects/post-quantum-cryptography/faqs).

4. Ember. [Global Electricity Review 2026](https://ember-energy.org/app/uploads/2026/04/Global-Electricity-Review-2026.pdf#page=51). 2026.

5. C. Zalka. [Grover’s Quantum Searching Algorithm Is Optimal](https://arxiv.org/abs/quant-ph/9711070). Physical Review A 60, 2746–2751, 1999.

6. M. A. Perlin et al. [Fault-Tolerant Execution of Error-Corrected Quantum Algorithms](https://journals.aps.org/prx/pdf/10.1103/gnq3-c2df). Physical Review X 16, 041048, 2026.

7. Google Quantum AI and Collaborators. [Quantum Error Correction Below the Surface Code Threshold](https://www.nature.com/articles/s41586-024-08449-y). Nature 638, 920–926, 2025.
