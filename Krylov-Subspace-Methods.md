
##### by Jacki Shea

Crucially important to Candles and Sandals and Ergonomic Dog Beds are optimization methods, specifically their applications in electronic structure theory. 

When we generally think of electronic structure research, we think about developing new wave functions or methods that can better describe our system. For example, we have [configuration interaction](https://github.com/jsheasi/CSandEDBs/wiki/configuration_interaction), [density functional theory](https://github.com/jsheasi/CSandEDBs/wiki/DFT), [density matrix renormalization group](https://github.com/jsheasi/CSandEDBs/wiki/DMRG), and [quantum Monte Carlo](https://github.com/jsheasi/CSandEDBs/wiki/QMC), among many, many others. These methods all have different pros and cons; however, they have one thing in common -- variables, and lots of them.

For example, let's consider the molecule [beta-carotene](https://en.wikipedia.org/wiki/Beta-Carotene). The molecular structure is shown below.

![](https://i.imgur.com/RNi0gqK.png)

Beta-carotene is an orangey-red molecule that is a precursor to Vitamin A. It also has some interesting excited state properties, namely that when excited, beta-carotene starts scavenging free radicals and begins to decompose. If we wanted to look at some of its excited states to see why this happens, we could start by doing a [CIS](https://github.com/jsheasi/CSandEDBs/wiki/CIS) calculation. 

The chemical formula is C<sub>40</sub>H<sub>56</sub>, so the CIS wave function would be:

![](https://latex.codecogs.com/gif.latex?|&space;\psi_{CIS}&space;\rangle&space;=&space;\sum_i^{N_{occ}}&space;\sum_a^{N_{vir}}&space;c_{ia}&space;|&space;\phi_{i}^a&space;\rangle)
where if we are using spin orbitals, Nocc ≈ 300, and Nvir ≈ 3700. Therefore, there are about 300x3700 variables in the vector {c}. 


