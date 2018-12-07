# VQE and You: past the cutting edge of materials science

Molecules and materials involving highly correlated electrons are hard to simulate classically but pose no additional difficulty for a quantum computer. The Variational Quantum Eigensolver (VQE) process is the probable basis for future pharmaceutical and materials research on a quantum computer.

VQE uses a classical machine learning process to discover ground state energies of a chemical molecule, accelerated by using a quantum computer to simulate the molecule. The classical design space has barely been investigated but has a huge impact on the performance of the VQE process. A good description is available at the [IBM devblog](https://developer.ibm.com/dwblog/2017/quantum-computing-qubit-vqe-variational-quantum-eigensolver/).

We hope that [Quantum Collective Knowledge](http://cknowledge.org/quantum) (QCK), by providing an easy and reproducible environment to try new ideas, will enable you to build the VQE methods that will power future chemistry.

# Getting started with QCK

QCK offers a quick start to working on VQE systems. With QCK, you can modify and benchmark new classical optimisers and quantum state preparation circuits (also known as ansatze) and compare your results to those contributed by others from all over the world.

In order to get started, follow the steps on both these pages:

1. Follow the instructions to install  [CK-Qiskit](https://github.com/ctuning/ck-qiskit). This provides the environment for running programs on IBM Quantum Experience devices (simulators and real hardware).
2. Read through the instructions for the [CK VQE experiment](https://github.com/ctuning/ck-quantum). You should try and open the code for the optimiser and ansatze, run an experiment, and look at the time to solution (TTS) metric.

After doing this you should be able to develop new optimisers and evaluate how good your solutions are in terms of time to solution.

# Key metrics
The [Time-To-Solution (TTS) metric](https://github.com/ctuning/ck-quantum/wiki/Comparing-performance) quantifies the reliability of the result against the number of (expensive) quantum calls used to calculate it. For TTS, lower is better.

The exact formula is given in the link, but TTS is proportional to the number of quantum calls. TTS also penalises failures to converge to the true minimum, or for repeating your experiment too few times to determine reliability. A high TTS score indicates a clear need for improvement, while methods that achieve very low TTS scores may turn out to be suitable for use even on molecules that it is not possible to simulate on today's classical computers.

Further pages that may help you are in the sidebar on the right. Background information on both the anstaze and optimisers are available.

QCK is an [InnovateUK](https://www.gov.uk/government/organisations/innovate-uk) funded collaboration between [dividiti](http://dividiti.com) and [Riverlane](http://riverlane.io) to benchmark existing quantum software and hardware to pinpoint the state-of-the-art and forecast future developments.