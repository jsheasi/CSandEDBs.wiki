



Alternatively, since GitHub doesn't have LaTex, we could link to [Overleaf Documents.](https://v2.overleaf.com/read/xrktmyrtnjvs) If the GitHub is private, then we could share the links where everyone would be able to edit. This one right now is only writable by me since this wiki is public.



##### by Jacki Shea

## Motivation

Crucially important to Candles and Sandals and Ergonomic Dog Beds are optimization methods, specifically their applications in electronic structure theory. 

When we generally think of electronic structure research, we think about developing new wave functions or methods that can better describe our system. For example, we have [configuration interaction](https://github.com/jsheasi/CSandEDBs/wiki/Configuration-Interaction), [density functional theory](https://github.com/jsheasi/CSandEDBs/wiki/Density-Functional-Theory), [density matrix renormalization group](https://github.com/jsheasi/CSandEDBs/wiki/Density-Matrix-Renormalization-Group), and [quantum Monte Carlo](https://github.com/jsheasi/CSandEDBs/wiki/Quantum-Monte-Carlo), among many, many others. These methods all have different pros and cons; however, they have one thing in common -- variables, and lots of them.

For example, let's consider the molecule [beta-carotene](https://en.wikipedia.org/wiki/Beta-Carotene). The molecular structure is shown below.

![](https://i.imgur.com/RNi0gqK.png)

Beta-carotene is an orangey-red molecule that is a precursor to Vitamin A. It also has some interesting excited state properties, namely that when excited, beta-carotene starts scavenging free radicals and begins to decompose. If we wanted to look at some of its excited states to see why this happens, we could start by doing a [CIS](https://github.com/jsheasi/CSandEDBs/wiki/CIS) calculation. 

The chemical formula is C<sub>40</sub>H<sub>56</sub>, so the CIS wave function would be:

![](https://latex.codecogs.com/gif.latex?|&space;\psi_{CIS}&space;\rangle&space;=&space;\sum_i^{N_{occ}}&space;\sum_a^{N_{vir}}&space;c_{ia}&space;|&space;\phi_{i}^a&space;\rangle)

where if we are using spin orbitals, Nocc ≈ 300, Nvir ≈ 3700, the c<sub>i</sub><sup>a</sup>s are variables that are variatonally optimized according to 

![](https://latex.codecogs.com/gif.latex?H_{CIS}&space;|&space;\psi_{CIS}&space;\rangle&space;=&space;E&space;|&space;\psi_{CIS}&space;\rangle)

There are about 300x3700 ≈ 10<sup>6</sup> variables to be optimized, meaning H<sub>CIS</sub> is a [ 10<sup>6</sup> , 10<sup>6</sup> ] matrix. That's 10<sup>12</sup> variables, which would take almost 4 TB of memory to store! Not only would we never be able to afford a matrix diagonalization, which would take 10<sup>18</sup> mathematical operations using normal dense linear algebra techniques, we would never be able to store it!  

So what does this mean? We give up? Never study anything bigger than benzene? No! It means we need to find some sort of optimization method that can handle huge amounts of variables. That's why another branch of electronic structure research, in addition to developing wave functions and new methods, focuses on developing new optimizers. 

One main class of these are those which can solve the problem 

![](https://latex.codecogs.com/gif.latex?Ax&space;=&space;b)

for which Krylov subspace methods are particularly well-suited to solve. 

## Krylov Subspace Methods

etc.

etc.

etc.
