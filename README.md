# qaoa-first-principle
Implements QAOA for max-cut problem for bipartite graph of 5 nodes from first principles (constructing Hamiltonian using gates and calculating max-cut energy without using available qiskit packages for max-cut or qaoa)

## Tech Stack
* Python
* Qiskit
* NetworkX
* Scipy
* Matplotlib
* Numpy

#### Classical optimizer method used: COBYLA

## Problem bipartite graph:
<p align="center">
  <img src="./images_for_qaoa_first_principle/bipartite_graph.png" width="300">
</p>

## Full QAOA circuit:
$$
|\psi{(\mathbb{\beta},\mathbb{\gamma})}\rangle =  e^{-i\beta_p B}e^{-i\gamma_p C}\cdots e^{-i\beta_1 B}e^{-i\gamma_1 C} H^{\otimes n} |0\rangle
$$

where
(p): Number of QAOA layers

(\boldsymbol{\beta}): Mixer parameters

(\boldsymbol{\gamma}): Cost Hamiltonian parameters

(B): Mixer Hamiltonian = $\sum_{i}(X_i)$

(C): Cost Hamiltonian = $\sum_{ij\in E}(-Z_iZ_j)$

### Example circuit for $\beta=2\pi/3$ and $\gamma=\pi$ :

![qc](./images_for_qaoa_first_principle/qc_exp.png)

#### Initial point: \[0.81069872, 2.2067517 , 0.83830696, 2.15579759, 0.37060699, 2.42068091, 6.1575306 , 2.2453419 , 3.85060091, 6.137845\]

## Results:

#### Classical Optimizer Result:

![optimizer_result](./images_for_qaoa_first_principle/optimizer_result.PNG)

Optimal theta found: \[1.9700281  2.16222602 1.93119573 2.13315024 0.28178875 2.34779886, 6.12830724 2.2812563  3.58811017 6.10261521\]

Max-cut energy corresponding to optimal theta: -5.3544921875

#### Energies corresponding to counts for QAOA circuit for optimal theta:

![energies](./images_for_qaoa_first_principle/energies_for_optimal_theta.png)

Most of the results we get correspond to good solutions (ideal answer is -6).

#### Final colored bipartite graph:

<p align="center">
  <img src="./images_for_qaoa_first_principle/colored_bipartite_graph.png" width="300">
</p>
