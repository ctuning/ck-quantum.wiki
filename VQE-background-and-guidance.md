# VQE and You: past the cutting edge of materials science

Molecules and materials involving highly correlated electrons are hard to simulate classically, but pose no additional difficulty for a quantum computer. The Variational Quantum Eigensolver (VQE) process is the probable basis for future pharmaceutical and materials research on a quantum computer.

VQE uses a classical machine learning process to discover ground state energies of a chemical molecule, accelerated by using a quantum computer to simulate the molecule. The classical design space has barely been investigated but has a huge impact on the performance of the VQE process. A good description by IBM is available at the [IBM devblog](https://developer.ibm.com/dwblog/2017/quantum-computing-qubit-vqe-variational-quantum-eigensolver/).

We hope that with CK, by providing an easy and reproducible environment to try new ideas, will enable you to build the VQE methods that will power future chemistry.

# Getting started with CK-quantum

CK-quantum offers a quick start to working on VQE systems. Within CK-quantum, you can modify and benchmark new classical optimisers and quantum state preparation circuits (also known as ansatze) and compare your results to others all over the world.

In order to get started, follow the steps on both these pages:

1. Follow the [instructions to install CK-Qiskit](https://github.com/ctuning/ck-qiskit). This provides the environment for running programs on the IBM quantum computer.
2. Read through the instructions for the [CK VQE experiment](https://github.com/ctuning/ck-quantum). You should try and open the code for the optimiser and ansatze, run an experiment, and look at the time to solution (TTS) metric.

After doing this you should be able to develop new optimisers and evaluate how good your solutions are in terms of time to solution.

# Key metrics

As quantum computers grow to 100's of qubits, finding the true minimum in the high-dimensional search space of electron configurations becomes far harder. The best known anstaze today give high-dimensional non-convex spaces to optimise. This can trap an insufficiently robust optimiser in a local minimum, giving an incorrect answer. We hope by demanding very robust optimisers for the small systems we can solve today, we can trust the results for the larger systems we will be optimising tomorrow.

The [Time-To-Solution(TTS) metric](https://nbviewer.jupyter.org/urls/dl.dropbox.com/s/d9iysrawnprjy2w/ck-quantum-hackathon-20180615.ipynb#Time-to-solution-metric) quantifies the reliability of the result against the number of (expensive) quantum calls used to calculate it. For TTS, lower is better.

The exact formula is given in the link, but TTS is proportional to the number of quantum calls. TTS also penalises failures to converge to the true minimum, or for repeating your experiment too few times to determine reliability. Methods that achieve very low TTS scores may be suitable for use on molecules that it is not possible to simulate on today's classical computers, but a high TTS score indicates a clear need for improvement.

# Investigating the quantum properties

From the perspective of the classical optimiser, VQE is a high dimensional optimisation problem. The physical problem is captured in the Hamiltonian and the ansatz defines a mapping from the classical parameters that the optimiser manipulates to quantum states.

The Hamiltonian's provided describe a small set of 1 to 3 atom molecules. By discretising the problem limiting it to a small chemical basis, the number of qubits needed is approximately proportional to the number of electrons involved in bonding.

This process of transforming a molecule into a set of quantum measurements can be used to apply some knowledge of the molecule to reduce the complexity of the problem. Conservation laws (like particle number and spin) can be used to reduce the qubit count by 2. By applying further symmetries and conservation laws here, the size of the quantum computer needed can be reduced. It appears that the required insight into molecular simulation is difficult to scale, but there are many ideas on classical simulation that have not been explored yet for VQE.

However many symmetries will need to be exploited as part of the ansatz. The hardware-efficient ansatz seen above needs 8 parameters for a good description of H2, but by observing the highly symmetrical nature of the problem a single parameter ansatz is known (tiny1 in CK). This clearly converges very quickly, but finding minimal ansatze for larger molecules is an unsolved problem. 