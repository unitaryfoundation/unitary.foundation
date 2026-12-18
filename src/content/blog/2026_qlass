---
title: "QLASS: from open-source software to a quantum chemistry experiment on a photonic chip"
author: Nathan Shammah, Farrokh Labib, Mariam Gassama
day: 18
month: 12
year: 2026
tags:
  - research
  - open source
  - qlass
---

Two years ago, we [announced](https://unitary.foundation/posts/2024_qlass/) that Unitary Foundation, through its EU entity Unitary Fund France, had joined the [QLASS](https://www.qlass-project.eu/) consortium to lead its software efforts. Today the project has an open-source package, [`qlass`](https://qlass.readthedocs.io/), and a first experiment that uses it: a [new preprint](https://arxiv.org/abs/2611.04694) from the consortium reports a quantum density functional theory calculation of the lithium hydride molecule run on a programmable glass photonic chip.

![The QLASS logo.](/images/qlass-logo.png)

## The collaboration

QLASS (Quantum Glass-based Photonic Integrated Circuits) is a [Horizon Europe project](https://cordis.europa.eu/project/id/101135876) that brings together academic and industrial partners from Italy, France, and Germany to develop glass-based photonic integrated circuits and the software to run them as quantum computing platforms. Unitary Foundation leads Work Package 5, which coordinates the theory and software work across the consortium. The partners last met in Montpellier on March 10, 2026, for the consortium meeting.

<figure style="display: flex; flex-direction: column; align-items: center;">
  <img src="/images/2026_qlass/qlass_montpellier.jpg" width="700" alt="Six people sitting around a round table with laptops, in a room with floor-to-ceiling windows overlooking trees, during a working session."/>
  <figcaption style="text-align: center; font-style: italic; color: gray; max-width: 700px;">
    A working session on theory and software during the QLASS consortium meeting in Montpellier, March 2026.
  </figcaption>
</figure>

<figure style="display: flex; flex-direction: column; align-items: center;">
  <img src="/images/2026_qlass/qlass_montpellier_uf.jpg" width="500" alt="The Unitary Foundation's QLASS team in Montpellier."/>
  <figcaption style="text-align: center; font-style: italic; color: gray; max-width: 500px;">
    The Unitary Foundation's QLASS team in Montpellier.
  </figcaption>
</figure>

The target application of the project is the simulation of materials for next-generation lithium-ion batteries, which is why variational quantum algorithms for chemistry have been the focus of the software work.

## The software: qlass

[`qlass`](https://github.com/unitaryfoundation/qlass) is a Python package for running variational quantum algorithms on photonic devices. It takes a problem defined at the quantum chemistry level and compiles it down to a linear optical circuit. Rather than reinventing existing tools, it builds on them: SciPy for optimization, PySCF and OpenFermion for quantum chemistry, Qiskit for circuits, and Perceval for photonics, with optional support for [Piquasso](https://piquasso.readthedocs.io/) as a simulation backend.

Compiling a Qiskit circuit to a Perceval processor takes one function call:

```python
from qiskit import QuantumCircuit
from qlass import compile

qc = QuantumCircuit(2)
qc.h(0)
qc.cx(0, 1)

processor = compile(qc)
```

A full variational quantum eigensolver (VQE) run fits in a few lines. The example below, adapted from the [documentation](https://qlass.readthedocs.io/en/latest/#running-a-vqe-algorithm), builds a 2-qubit Hamiltonian for LiH, samples a linear entangled ansatz on a simulated photonic processor, and optimizes its four parameters with SciPy:

```python
import numpy as np
from perceval.algorithm import Sampler
from scipy.optimize import minimize

from qlass.quantum_chemistry import LiH_hamiltonian
from qlass.utils import loss_function
from qlass.vqe import le_ansatz

# Generate a Hamiltonian for the LiH molecule
hamiltonian = LiH_hamiltonian(num_electrons=2, num_orbitals=1)

# Define an executor function that uses the linear entangled ansatz
def executor(params, pauli_string):
    processor = le_ansatz(params, pauli_string)
    sampler = Sampler(processor)
    samples = sampler.samples(10_000)
    return samples

# Run the VQE optimization
initial_params = np.random.rand(4)

result = minimize(
    loss_function,
    initial_params,
    args=(hamiltonian, executor),
    method="COBYLA",
    options={"maxiter": 30},
)
print(result.fun)  # estimated ground-state energy, in Hartree
```

Beyond compilation, the package includes VQE and ensemble-VQE solvers, photonic ansätze, Hamiltonian utilities, and error mitigation techniques. The [documentation](https://qlass.readthedocs.io/) contains a user guide, the API reference, and examples, and the package is described in a [paper](https://doi.org/10.21105/joss.09316) published in the Journal of Open Source Software earlier this year.

`qlass` has been developed in the open from the start. It took part in [unitaryHACK 2025](https://2025.unitaryhack.dev/), where it was the first project to be completed, and the QLASS project hosted one of the in-person HACKdays in Italy. We also presented the work at an ESA Phi-Lab seminar and at the Deep Tech La Fabrique event.

## The experiment: Q-DFT on a photonic chip

The new preprint, [*Quantum Simulation of Electronic Structure using Quantum Density Functional Theory on a Programmable Integrated Photonic Circuit*](https://arxiv.org/abs/2611.04694), is a joint work of Sapienza University of Rome, the University of Montpellier and CNRS, IFN-CNR, Ephos, and Unitary Fund France.

A central obstacle for molecular simulation on quantum computers is that the number of qubits grows linearly with the size of the system. Quantum density functional theory (Q-DFT) addresses this by mapping the interacting problem onto a non-interacting Kohn–Sham system, which can be encoded in only **O(log₂ N) qubits for N orbitals**. For lithium hydride (LiH), this means **2 qubits instead of the 12** needed for the wavefunction problem in a minimal basis.

<figure style="display: flex; flex-direction: column; align-items: center;">
  <img src="/images/2026_qlass/lih_density.png" width="600" alt="Left: a two-dimensional contour map of the electron density of the LiH molecule, with the Li and H atoms labelled. Right: a three-dimensional ball-and-stick model of LiH with a density isosurface around the lithium atom."/>
  <figcaption style="text-align: center; font-style: italic; color: gray; max-width: 600px;">
    The lithium hydride (LiH) molecule studied in the experiment: electron density map (left) and isosurface representation (right). Adapted from <a href="https://arxiv.org/abs/2611.04694">arXiv:2611.04694</a>.
  </figcaption>
</figure>

The Kohn–Sham problem is solved with an ensemble version of the variational quantum eigensolver, which minimizes the energy over the subspace spanned by the ground and first excited states. In the experiment, single photons from a quantum dot source are injected into an 8-mode universal programmable processor, fabricated in glass by femtosecond laser writing. Two photons encode two path qubits, and a post-selected CNOT gate provides the entanglement for a hardware-efficient ansatz with four variational parameters.

<figure style="display: flex; flex-direction: column; align-items: center;">
  <img src="/images/2026_qlass/setup.png" width="800" alt="Schematic of the experimental setup. A laser excites a quantum dot emitter producing single photons, which a demultiplexer routes into two inputs of an integrated photonic chip. The chip has three sections: single-qubit preparation, a variational section with four tunable phases and a post-selected CNOT gate, and single-qubit projectors, followed by four detectors connected to a time-to-digital converter and a classical computer that updates the parameters. Insets show the ensemble VQE logical circuit and a Mach-Zehnder interferometer."/>
  <figcaption style="text-align: center; font-style: italic; color: gray; max-width: 800px;">
    The experimental setup. Single photons from a quantum dot (QD) emitter are routed by a demultiplexer (DMX) into the photonic chip, which implements the ensemble VQE logical circuit (top left): single-qubit preparation, the variational section with parameters θ<sub>1</sub>–θ<sub>4</sub> and a post-selected CNOT using the ancillary modes a<sub>0</sub> and a<sub>1</sub>, and single-qubit projectors. Detection events are recorded by a time-to-digital converter (TDC) and fed to the classical optimizer. From <a href="https://arxiv.org/abs/2611.04694">arXiv:2611.04694</a>.
  </figcaption>
</figure>

`qlass` was used to translate the quantum chemistry program into one compatible with the photonic setup and to run the ensemble-VQE simulations, with Perceval providing the optical circuit and noise models.

In noiseless simulation, the self-consistent loop converges in six iterations, with an energy error below 10⁻⁶ Ha with respect to the PySCF reference. On hardware, the measured density matrix has a **90.5% fidelity** with the theoretical one. The experiment does not yet reach chemical accuracy, and the paper is explicit that the current precision is not sufficient to describe the ionic bond in LiH; simulations with the noise model reproduce the molecular properties qualitatively.

## What's next

The experiment used one specific configuration: two path-encoded qubits on a mesh of beam splitters and phase shifters. Integrated photonics offers considerably more freedom than that, and exploring it is where we see the next steps for both the hardware and the software.

A first direction is the encoding. A photon distributed over d modes is naturally a qudit, and the same reconfigurable chip can be operated with different qubit encodings or directly with higher-dimensional systems, without changing the device. Since the cost of an algorithm on linear optics depends strongly on how the problem is mapped onto photons and modes, this is a degree of freedom that the compilation stack can exploit.

A second direction is the architecture of the chip itself. Beyond cascades of discrete beam splitters and phase shifters, femtosecond laser writing in glass allows the fabrication of continuously-coupled waveguide arrays, in planar or three-dimensional layouts. These devices are compact, but they cannot be programmed with the standard decomposition recipes. Recent work from our partners at Sapienza University of Rome shows, in numerical simulations, that such chips can be [trained with a machine-learning approach](https://arxiv.org/abs/2605.10577) that treats the device as a black box and relies on a limited number of single- and two-photon measurements.

On the software side, `qlass` is designed as a modular piece of the open-source stack, to be combined with other tools rather than to replace them. Error mitigation is a natural example. `qlass` already includes readout mitigation and zero-noise extrapolation routines, and it can be used together with [Mitiq](https://mitiq.readthedocs.io/en/stable/), Unitary Foundation's toolkit for quantum error mitigation. Mitiq is cross-platform by design and has so far been applied mostly to superconducting and trapped-ion devices; pairing it with `qlass` opens the way to applying its techniques to photonic systems, where noise sources such as photon loss and partial distinguishability call for dedicated strategies.

If you work on photonic quantum computing, variational algorithms, or error mitigation, try out `qlass` (`pip install qlass`), start from the [documentation](https://qlass.readthedocs.io/), open an issue on [GitHub](https://github.com/unitaryfoundation/qlass), or join us on [Discord](http://discord.unitary.foundation). You can follow the consortium on the [QLASS website](https://www.qlass-project.eu/) and on [LinkedIn](https://www.linkedin.com/company/qlass-project/).

*The QLASS project is funded by the European Union under the Horizon Europe programme, [grant agreement No. 101135876](https://cordis.europa.eu/project/id/101135876). Views and opinions expressed are however those of the authors only and do not necessarily reflect those of the European Union or the granting authority. Neither the European Union nor the granting authority can be held responsible for them.*
