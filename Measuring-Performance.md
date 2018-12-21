OK, so you have your program running on a quantum computer. How do you know it is any good?

Here are some of the key metrics to compare - take a look at the [results](http://cknowledge.org/dashboard/hackathon.20181006) from one of our hackathons to see how these look - you can play with the parameters in the dashboard tab.

### Number of repeats, _R_
Let's assume that to find the ground state of a molecule (e.g. Helium) you've repeated the entire computation _R_
times.

### Precision δ and success probability, _s_
For each repeat, we consider a run successful if the lowest energy found is equal to the known ground state for that molecule to given precision δ (e.g. δ=0.1). We call the success probability _s_.

### Total number of shots, _t_
We count the average number of calls to the quantum computer over the _R_ runs. (Quantum computers are expensive so we want to use them as little as possible!) 

### Time-To-Solution
The Time-To-Solution(TTS) metric quantifies the reliability of the result against the number of times you used the quantum computer. For TTS, lower is better as this means you got a better result with fewer calls to the quantum computer.

If the probability of success is _s_, then the probability of failing to find the ground state after _R_ runs is (1−s)^R. Therefore, the probability of finding the ground state at least once after _R_ runs is p=1−(1−s)^R, and the expected number of calls to the quantum computer is

**TTS = t x log(1-p)/log(1-s)**

**NB:** You may find it easier to read the above formulae in the [Jupyter Notebook](https://nbviewer.jupyter.org/urls/dl.dropbox.com/s/d9iysrawnprjy2w/ck-quantum-hackathon-20180615.ipynb#Time-to-solution-metric) from the 1st QCK Hackathon.
