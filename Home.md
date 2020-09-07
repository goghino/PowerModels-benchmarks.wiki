Since the formulation of AC optimal power flow (OPF) by Carpentier in 1962 as a continuous nonlinear programming (NLP) problem, OPF has become one of the most important and widely studied constrained nonlinear optimal control problems. It is concerned with the optimization of the operation of an electric power network subject to physical constraints imposed by electrical laws and engineering limits of the various network elements.

Several high-performance general purpose nonlinear programming solvers, such as IPOPT, KNITRO, or MATLAB based packages FMINCON MIPS, are available nowadays for the power grid researchers. Recently, a suite of IP methods targeting the multi-periodic variant of OPF problems, BELTISTOS, was introduced. These are integrated into general purpose power system software, such as MATLAB-based MATPOWER, or Julia-based PowerModels, providing researchers and educators a platform for  solving power flow and extensible collection of OPF problems written in several different formulations including polar and rectangular representations of complex voltage variables and current and power versions of the nodal mismatch equations.


# General description of the repository
The goal of this project is to investigate capabilities and performance of Julia-based OPF package PowerModels.

* **data/**                   :  Benchmarks case files folder
* **doc/**                   :  Documentation folder
* **libraries/**              :  Power Flow Optimization Libraries (IPOPT, custom-build IPOPT+Pardiso)

* **src/**                    :  python scripts to execute the benchmarks and wrap the outputs and the julia script that solves the convex model
* **src/csv_formulations/**   :  table that compares iteration and solution time of exact and convex model
* **src/csv_formulations/compare_warmStart/**     :  table that compares iteration and solution time of the warmstarted exact algorithm (initialized with the solution of the convex model) with the iteration and solution time of exact algorithm executed without being initialized
* **src/csv_results/**                       :  iteration and solution time for each benchmarks case
* **src/csv_results/objectives**             :  objective value results for each benchmarks case
* **src/csv_results/objectives/GPAs**        :  table which contains the objective function value gap of the convex modedel with the exact models

## Content
* [Introduction](https://github.com/goghino/PowerModels-benchmarks/wiki/Introduction)
* [Julia Programming](https://github.com/goghino/PowerModels-benchmarks/wiki/Julia-Programming)
* [PowerModels](https://github.com/goghino/PowerModels-benchmarks/wiki/PowerModels)
* [Performance Benchmarks](https://github.com/goghino/PowerModels-benchmarks/wiki/Performance-Benchmarks)
* [Warmstarting the exact algorithm with the solution of the convex model](https://github.com/goghino/PowerModels-benchmarks/wiki/Warmstarting-the-exact-algorithm-with-the-solution-of-the-convex-model)
* [Optimality gap between the convexified and exact model](https://github.com/goghino/PowerModels-benchmarks/wiki/Optimality-gap-between-the-convexified-and-exact-model)