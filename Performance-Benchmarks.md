## Design of the benchmarks

Example of execution of the scripts 
* how to configure the benchmarks cases and options (which file needs to be edited, please show an example)
* how to run script to submit the jobs (location of the script and parameters, please show an example)
* how to run script to extract the results (location of the script and parameters, please show an example)

## Results
Summary of the results (e.g. table with rows for cases and columns for different solvers, one table for time and one for iterations)

### Formulation 1

| Iterations | IPOPT (mumps) | IPOPT (Pardiso) |     KNITRO     | ... |
|:----------:|:-------------:|:---------------:|:--------------:|:---:|
|     case 1 |             1 |               4 |              7 |   . |
|     case 2 |             2 |               5 |              8 |   . |
|     case 3 |             3 |               6 |              9 |   . |


| Time (s)   | IPOPT (mumps) | IPOPT (Pardiso) |     KNITRO     | ... |
|:----------:|:-------------:|:---------------:|:--------------:|:---:|
|     case 1 |          1.11 |            4.44 |           7.77 |   . |
|     case 2 |          2.22 |            5.55 |           8.88 |   . |
|     case 3 |          3.33 |            6.66 |           9.99 |   . |

### Formulation 2