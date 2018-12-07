# The Ansatz circuit in VQE

## Introduction

In VQE, each time you run a circuit on the quantum computer you are finding out the energy for a particular quantum _state_. The state you discover information about is created by the ansatz circuit.

When a quantum computer first starts up it is in the all zeros state. This is written as either |00...00> or simply |0>, and means if you measure any qubit you will get the result 0. This is like the start of your laptops RAM when you start up, all memory locations are set to off.

The job of the ansataz circuit is to transform this state to the state that represents the ground state of the molecule. In order to do this, most ansatz circuits are parametrised and you will run the circuit many times with different parameters looking for the lowest energy. Details on this part of VQE are available [here](https://github.com/ctuning/ck-quantum/wiki/Classical-Optimisation).

The hardware efficient ansatz is common and illustrates some of the main features that you may want to include in your circuit. Of course, you can simply use hardware efficient or many other ansatz circuits provided by the CK framework if you are more interested in investigating new optimisation methods!

## The hardware efficient ansatz

The hardware efficient ansatz, used by Kandala et al for VQE in a recent [paper](https://arxiv.org/pdf/1704.05018.pdf) and introduced by [Farhi](https://arxiv.org/abs/1411.4028), is a minimal general ansatz for Noisy Intermediate Scale Quantum (NISQ) computers. It alternates rotations and entangling gates as shown here for a 2-qubit problem:

![A depth 2, 2 qubit hw efficient ansatz circuit with all parameters described as theta of i, acting on the zero state.](https://i.imgur.com/5o2Ogus.png)

This circuit takes |0> to |P(thetas)> where thetas is the list of parameters on the gates in square boxes. |P(thetas)> will be our best guess for the lowest energy state of the molecule.

The square boxes are rotation gates, and the circled plus with a dot above is a Controlled-NOT gate. The circuit consists of a repeating section of 3 rotations on each qubit followed by a entangling gate, the CNOT. Given sufficient levels of depth this circuit can construct arbitrary states, but the number of parameters it takes grows quickly.

This circuit is hardware efficient as both the rotations and the entangling gate can be efficiently run on NISQ computers. Single qubit rotations are either easy or truly vital for constructing states, and so can be ignored. 2 qubit or higher gates like the CNOT's in this example are hard in general, but the entangling gate can be replaced with any other many qubit gate. For the IBM experiments on real hardware the "drift Hamiltonian", the ambient interactions of qubits when no gate was actively applied, was used as a entangler. This is easy to achieve as you just turn on the qubit interactions and wait.

## Rotation gates

The first part of the HW ansatz are the rotation gates on each qubit. The state of a single qubit, unentangled with any other, correspond to points on the Bloch sphere:

![Bloch sphere for a qubit: drawn by Glosser.ca under CC BY-SA 3.0](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f4/Bloch_Sphere.svg/200px-Bloch_Sphere.svg.png)

For a physical system like a electron in a magnetic field the directions on the Bloch sphere are physically meaningful: they correspond to the direction of the spin. For qubits in general we do not know the physical architecture of the computer and so we assign |0> and |1> and the Z direction to the basis we measure in. The Rx, Ry, and Rz gates acting on a qubit will rotate the qubit's state by the given angles around the Bloch sphere.

The system starts in |0>, so a rotation about Rz will have no effect. This is why the first set of Rz gates is absent from the HW ansatz shown above.

Rotation gates are required for moving in state space, but cannot generate superposition of states by themselves as each qubit is separate. For this, we need a entangling gate.

## The entangling gate

A simple state that is not separable in the computational basis is the bell state <img alt="$\ket{00}  + \ket{11}$" src="https://i.ibb.co/zSSYDHx/39b7b2ff6ad7c013ef9ef98000a1c0db.png" align="middle" width="74.88591000000001pt" height="24.65759999999998pt"/><sup>[1](#norm_foot)</sup>.


In order to generate this state from <img alt="$\ket{00}$" src="https://i.ibb.co/DwPpz65/ddd378d80484724931c9b718c5ec8bd1.png" align="middle" width="27.397425000000002pt" height="24.65759999999998pt"/> we first apply a Hadamard gate on the first to get the state <img alt="$\ket{00}  + \ket{01}$" src="https://i.ibb.co/Wk0jgwX/0b3971d6524efeec1b76db7c033c8b01.png" align="middle" width="74.88591000000001pt" height="24.65759999999998pt"/>. Then applying a CNOT gate controlled by the first qubit on the second will generate <img alt="$\ket{00} + \ket{11}$" src="https://i.ibb.co/zSSYDHx/39b7b2ff6ad7c013ef9ef98000a1c0db.png" align="middle" width="74.88591000000001pt" height="24.65759999999998pt"/> as desired. But without the 2 qubit gate there is no way to produce states that have this mutual information - the state of the second qubit has become linked to the state of the first.

In a molecular context this often appears as electron correlation. When one electron is in a particular location other electrons will tend to be repelled and so the positions of the electrons become correlated just like the bell state. The ability to create correlated states means that VQE solutions are equivalent in quality to full configuration interaction (FCI) solutions from existing quantum chemistry packages but with far lower resource requirements.

# Avenues for improvements

The hardware efficient ansatz, as written, uses CNOT gates rather than the true optimal entanglers for each architecture. By investigating the native 2 qubit gate for your chosen hardware provider the resource use of the circuit could be reduced.

Other groups have suggested that rather than using the hardware entangler it might bes best to provide parametrized entangling gates, or to directly prepare states from your knowledge of the chemistry problem. A recent [review](https://arxiv.org/pdf/1808.10402.pdf#section*.37) gives detail on the space of ansatz circuits people have tried so far.

### footnotes

<a name="norm_foot">1</a>:
A quick note on normalisation: for any physical state, the squares of the absolute values of the factors before the kets (i.e. the <img alt="$1.0$" src="https://i.ibb.co/qC3tqMN/f58ed17486d1735419372f2b7d091779.png" align="middle" width="21.004665000000006pt" height="21.18732pt"/> in <img alt="$1.0 \ket{0}$" src="https://i.ibb.co/dmZRfBz/4b663752d35bbdcbbb2410ed78114c2e.png" align="middle" width="42.92244pt" height="24.65759999999998pt"/>) must add to one. This is because the probability of seeing a state when you measure a state must be 1. The factors in the bell state <img alt="$\ket{00} + \ket{11}$" src="https://i.ibb.co/zSSYDHx/39b7b2ff6ad7c013ef9ef98000a1c0db.png" align="middle" width="74.88591000000001pt" height="24.65759999999998pt"/> add to <img alt="$\sqrt{1.0*1.0 + 1.0*1.0} = \sqrt{2}$" src="https://i.ibb.co/bHpzWkx/f19b6977fb16ee1f906c78943d469e32.png" align="middle" width="192.693105pt" height="28.511669999999988pt"/>, and so to be properly correct a factor of <img alt="$\frac{1}{\sqrt{2}}$" src="https://i.ibb.co/WxsypTG/3229ead1c7afe860d0500b3cbd5e94d2.png" align="middle" width="17.35173pt" height="27.775769999999994pt"/> should be present. This clutters the notation and so we omit this as you can work out the normalisation factors from the state.
