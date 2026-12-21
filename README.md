# Correcting Quantum Observables with Steady-State Balance Relations

Yi-Ran Xue\*, Chenan Wei\*, Yuxuan Zhang, Baigeng Wang, Rui Wang

\* These authors contributed equally.

Preprint, 21 December 2026.

## Abstract

Simulating the steady states of open quantum systems is a promising application of quantum processors, but noise and discretization bias the measured observables. Existing error-mitigation methods typically require additional circuits or an assumed noise model. However, these methods do not use an exact property of steady states: gains and losses balance for every operator. Here we introduce BRAVO (Balance Relations for Accurate Values of Observables), which uses this property to correct measured observables. Noise and discretization break the balance, and the violations reveal the error in the observable. We learn from classical simulations which combination of violations to subtract so that this error cancels. In the exact steady state the violations vanish, so the correction never changes the true value. By modifying only the readout, BRAVO corrects gate, reset, readout and Trotter errors using a single circuit without an explicit device noise model. In simulations of up to 100 qubits, BRAVO reaches a given accuracy at a quantum cost orders of magnitude below that of extrapolation. It also corrects truncation errors in tensor-network calculations. For a 22-site ladder on 50 superconducting qubits, it restores currents suppressed by up to 81% to within 4% of the reference and recovers the negative entanglement witness of the target steady state. These results establish steady-state balance relations as a resource for simulating open quantum matter.

## Files

- `Correcting_Quantum_Observables_with_Steady-State_Balance_Relations.pdf`: the manuscript (15 pages, with Methods and Supplementary Information).
