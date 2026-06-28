Project 01: Parameter Recovery in the Geometric Distribution
Bridging Forward Simulation and Bayesian Inference across Python, C, and Stan.

The Problem Statement
In mathematical statistics, we often rely on theoretical properties—like the Law of Large Numbers—to understand how sample statistics converge to true population parameters as sample sizes grow. However, in industry, we rarely know the true parameters; we only observe the data.

This exercise is designed to bridge the gap between theoretical probability and applied Bayesian inference. The goal is twofold:

Forward Simulation (The Ground Truth): Generate synthetic observations from a Geometric distribution (with a known probability of success, p) using general-purpose programming languages. We will observe the sample mean and variance to verify theoretical convergence.

Inverse Inference (Parameter Recovery): Discard our knowledge of the true p, pass the synthetic data into a domain-specific probabilistic engine (Stan), and attempt to recover the original parameter using custom log-likelihoods and Hamiltonian Monte Carlo (HMC) sampling.
