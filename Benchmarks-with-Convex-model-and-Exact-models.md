


**Create a csv file with the OBJ results of each case using wrapperObjective_IPOT.py**

ex. python wrapperObjective_IPOT.py logs_pglib-opf_ipopt_ACP

**Evaluate the objective function value gap of the convex modedel with the exact models using the python evalObj_Gap.py script**

ex. python evalObj_Gap.py pglib-opf

**Procedure:**

1) logs folder --> wrapperObjective_IPOT.py ->  
2) csv_results/objectives *.csv  --> evalObj_Gap.py --> csv_results/objectives/GAPs/ *.csv with Gap results


 