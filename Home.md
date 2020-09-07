Welcome to the PowerModels-benchmarks wiki!

# General description of the repository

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