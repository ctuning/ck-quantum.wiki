OK so you have a your program running on a quantum computer, how do you know it is any good? 

Here are some of the key metrics to compare - take a look at the [results](http://cknowledge.org/dashboard/hackathon.20181006) from one of our hackathons to see how these look - you can play with the parameters in the dashboard tab.

### Number of repeats, R
Let's assume that to find the ground state of a molecule (e.g. Helium). You've repeated the entire computation R
times. 

### Precision, delta, and success probability
For each repeat, we consider a run successful if the lowest energy found is equal to the known ground state for that molecule to given precision δ (e.g. δ=0.1). 

### Total number of shots, t
We count the number of calls to the quantum computer (quantum computers are expensive so we want to use them as little as possible!)

### Time-To-Solution
The Time-To-Solution(TTS) metric quantifies the reliability of the result against the number of times you used the quantum computer. For TTS, lower is better as this means you got a better result with fewer calls to the quantum computer.

If the probability of success is s, then the probability of failing to find the ground state after R runs is (1−s)^R. Therefore, the probability of finding the ground state at least once after R runs is p=1−(1−s)^R. Therefore, the number of runs R required to find the ground state at least once with probability p can be found by solving p=1−(1−s)^R

**TTS = t x log(1-p)/log(1-s)**

